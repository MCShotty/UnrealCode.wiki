# Windows computer use add-on

UnrealCode **1.0.2** already accepts Windows-hosted MCP servers. This optional
add-on lets an agent inspect and interact with Windows application windows
without a new UnrealCode installer or version tag. The server is installed
separately, then connected through the app's existing **Connections** page.

The add-on uses a pinned, MIT-licensed
[Windows MCP server](https://github.com/sbroenne/mcp-windows). Its installer
script downloads the upstream v1.3.25 x64 archive, verifies the archive and
executable SHA-256 values, and prints the settings to enter. The script does
not run the server, edit app settings, or grant a project access.

## Install

1. Open the [add-on source and instructions](https://github.com/MCShotty/UnrealCode/blob/main/integrations/windows-computer-use/README.md).
2. Download or clone the repository, review `Install.ps1`, then run it in PowerShell:

   ```powershell
   .\integrations\windows-computer-use\Install.ps1
   ```

3. Keep the executable path and JSON arguments printed by the script. The
   default location is
   `%LOCALAPPDATA%\UnrealCode\Addons\WindowsComputerUse\v1.3.25`.

The download is pinned to SHA-256
`F9BC55661593AF5CBB0BE338EF6AD0D4D2F2668319748BE1BFBD46684A080A51`.
The executable is unsigned; verify the source and hash before running it.

## Connect a project

1. Open a trusted project in UnrealCode and go to **Connections**.
2. Add a connection named **Windows computer use**. Set **Runs on** to
   **Windows · stdio**, paste the executable path, and use the arguments:

   ```json
   ["--tools","window_management,ui_snapshot,ui_find,ui_click,ui_type,ui_select,ui_read,ui_wait,screenshot_control,keyboard_control,mouse_control"]
   ```

3. Save the connection. Choose **Grant project access** and review the Windows
   host trust prompt. The server runs as your Windows account, outside Docker.
4. Connect, then select the advertised tools this project should use. Start
   with window discovery and UI inspection. Add click, type, keyboard, mouse,
   and screenshot access only when needed.

The connection definition is stored in the app profile; **each project grants
its own tools**. Every MCP call still needs approval, including observations in
Agent mode. Plan mode cannot execute MCP tools.

For reusable agent guidance, copy the add-on's
[`SKILL.md`](https://github.com/MCShotty/UnrealCode/blob/main/integrations/windows-computer-use/SKILL.md)
to `<project>/.harness/skills/computer-use/SKILL.md`. A skill does not add
permissions.

## How the agent works

The agent discovers approved tools with `FindTools`, identifies the target
window, and reads a fresh `ui_snapshot`. It should prefer named UI Automation
elements over coordinates, make one small action, and inspect the result before
continuing. A dispatched click does not prove a Save or Submit succeeded.

UnrealCode 1.0.2 forwards MCP results as text. For a visual-only control, have
`screenshot_control` target the observed window with `annotate: false`, save
a JPEG with `outputMode: "file"` and a unique relative `outputPath` in the
active task workspace, then read that path with
UnrealCode's `ViewImage`. This requires a model with image input. Captures are
ordinary project files and may be staged in Git or included in backups until
removed. Inline base64 MCP screenshots are not a useful image path in 1.0.2.

The existing in-app project browser remains the better option for web pages.

## Current limits

This add-on supplies window discovery, UI Automation, keyboard, mouse, and
screenshot tools through MCP. It does not add a native computer-use pane,
automatic installation, direct MCP image forwarding, or a different approval
policy. Those changes require a future app build. The upstream server's
`--tools` allowlist restricts advertised tools; it is not a Windows sandbox.

See the [full add-on README](https://github.com/MCShotty/UnrealCode/blob/main/integrations/windows-computer-use/README.md)
for troubleshooting, hashes, and the exact setup contract.
