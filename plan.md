# Feasibility Analysis & Implementation Plan: Replacing tmux with Kitty

## Feasibility Analysis

Replacing `tmux` with `kitty` sessions and remote control is **technically feasible**, but introduces significant architectural and behavioral changes to `zproj`.

Here is the breakdown of the feasibility:

**1. Persistence vs. GUI lifecycle (Behavioral Change)**
*   `tmux` runs as a persistent background daemon. Sessions survive when disconnected or when the terminal is closed.
*   `kitty` is a GUI application. If the OS window is closed, the processes inside die. `zproj` will shift from a persistent background-session model to a standard GUI application lifecycle.
*   **Feasibility**: High, as long as the change in persistence semantics is an acceptable shift for the tool's users.

**2. Kitty Sessions vs. Dynamic Management**
*   The prompt asks about using [Kitty Sessions](https://sw.kovidgoyal.net/kitty/sessions/). Kitty sessions are static text files parsed *at startup* to define windows, tabs, and layouts.
*   Because `zproj` allows users to dynamically create, join, and delete worktrees on the fly (`zproj feature-auth`), we cannot rely *solely* on static session files.
*   **Feasibility**: High. We can use dynamically generated Kitty Session files for the initial batch launch (`zproj open`), but we **must** pair this with Kitty's **Remote Control Protocol** (`kitty @`) to handle dynamic mutations to the running workspace (adding/deleting tabs).

**3. Remote Control and State Querying**
*   Kitty requires being launched with a socket (`--listen-on unix:<socket>`) to accept commands. `zproj` will define a socket per project (e.g., `/tmp/zproj-<session>`).
*   Instead of `tmux list-windows`, we would use `kitty @ ls`, which outputs JSON.
*   **Feasibility**: High. Because Kitty comes bundled with Python, we can reliably parse the JSON output in bash using `kitty +runpy "import json, sys..."`, completely avoiding external dependencies like `jq`.

**4. Interactivity & Keybindings**
*   `tmux command-prompt` -> Kitty does not have a native interactive prompt for external scripts. We can perfectly emulate it by mapping keys to launch overlay windows: `map <key> launch --type=overlay sh -c 'read -p "..." name; zproj "$name"'`.
*   Keybindings will be injected into `kitty.conf` instead of `tmux.conf`.
*   **Feasibility**: High.

**5. Test Suite Portability**
*   `zproj` has 336 tests, many relying on running headless `tmux`.
*   **Feasibility**: Medium-to-Hard. Running headless GUI tests for `kitty` in CI requires either an X11 virtual framebuffer (`xvfb`) or mocking `kitty @` calls.

---

## Agent Session Assessment

**Can this be done by a single agent in one session?**
**No.** This is a fundamental rewrite of the tool's core engine affecting nearly every subcommand, tool resolution logic, window layout generation, test harness, and integrations. Attempting this in a single session carries a massive risk of cascading failures, especially within the 336-test suite.

**Recommendation:** The implementation should be split into **4 distinct agent sessions**, each bounded by its own success criteria and test verifications.

---

## Implementation Plan

### Session 1: Core Foundation & Diagnostics
**Objective:** Replace all dependency checks, tool detection, socket resolution, and add JSON querying logic.
*   **Step 1:** Update constants (`MIN_KITTY_VERSION`). Update `check_session_deps` to ensure Kitty is installed and `allow_remote_control` is supported.
*   **Step 2:** Replace `_tmux_session_name` and `_tmux_config_path` with `_kitty_socket_path` and `_kitty_config_path`.
*   **Step 3:** Implement `_kitty_ls_query` — a helper that shells out to `kitty +runpy` to parse `kitty @ ls --to unix:<socket>` JSON and extract tab/window hierarchies.
*   **Step 4:** Update `cmd_diagnostics` to check for Kitty's environment instead of Tmux's.
*   **Verification:**
    *   `./zproj --diagnostics` successfully outputs system health regarding Kitty.
    *   Unit tests in the `X` section (diagnostics) are adapted and passing.

### Session 2: Launch, Layout, and Session Generation
**Objective:** Rewrite the pane generation logic to use Kitty session files and Remote Control.
*   **Step 1:** Modify `cmd_open` to dynamically generate a `.kitty-session` file defining the tabs and the 3-pane layouts (agent, editor, shell) for all current worktrees. Start Kitty via `kitty --session <file> --listen-on unix:<socket>`.
*   **Step 2:** Modify `cmd_launch` (which adds a worktree dynamically) to use `kitty @ launch --to unix:<socket> --type=tab --tab-title "$WINDOW_NAME"` followed by sequential `kitty @ launch --type=window --location=...` to construct the panes.
*   **Step 3:** Ensure the coding agent and editor panes receive their titles properly so they can be targeted later.
*   **Verification:**
    *   Running `./zproj` on a project opens Kitty with the proper tabs and 3-pane layout per tab.
    *   Running `./zproj <new-feature>` dynamically appends a correctly-laid-out tab to the existing Kitty window.
    *   Launch-related tests (T1-T12 equivalents) pass (mocking kitty sockets if required for headless execution).

### Session 3: Workflow Operations (Delete, List, Join, Review)
**Objective:** Port the state-manipulation and dispatch logic over to Kitty's Remote Control.
*   **Step 1:** `cmd_delete`: Use `kitty @ close-tab --match "title:$WINDOW_NAME"`.
*   **Step 2:** `cmd_list`: Refactor to use `_kitty_ls_query` to identify open tabs and correlate them with worktrees.
*   **Step 3:** `cmd_review` & `cmd_join`: Replace `tmux send-keys` with `kitty @ send-text --match "title:$AGENT_PANE_TITLE"`. Ensure handoff files are correctly dispatched.
*   **Verification:**
    *   `./zproj list` accurately reflects the state of Kitty tabs.
    *   `./zproj review dispatch` drops the expected text block inside the AI agent pane.
    *   All workflow-specific integration tests pass.

### Session 4: Keybindings Integration & Test Cleanup
**Objective:** Port `cmd_integrate`, finalize the configuration injection, and clean up testing.
*   **Step 1:** Rewrite `_integrate_install_tmux_bindings` as `_integrate_install_kitty_bindings`.
*   **Step 2:** Inject Kitty `map` commands into `kitty.conf`. Use `launch --type=overlay sh -c '...'` to mimic the behavior of `tmux command-prompt` for actions like "New worktree name".
*   **Step 3:** Update the user-facing text in `zproj integrate --plan` to reflect the Kitty implementation.
*   **Step 4:** Purge any lingering Tmux code, and stabilize the test suite for CI compatibility.
*   **Verification:**
    *   `./zproj integrate` updates `~/.config/kitty/kitty.conf` correctly.
    *   In-Kitty keybindings correctly prompt the user and invoke `zproj`.
    *   `./zproj --test` reports 100% success (336/336 passed) with no flakey behavior.
