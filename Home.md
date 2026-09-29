# UnrealCode Wiki

UnrealCode is a Windows desktop coding app built with Electron and React. Its agent runtime is the Unreal Agent Go harness in a Docker project container. The desktop app handles project trust, credentials, host integrations, workspaces, and recovery. The backend runs the coding session and records its events.

This wiki is being built one topic at a time. Its first complete setup guide is **[Skills and MCP](Skills-and-MCP)**: how to add project instructions and connect external tools safely.

## Start here

- **[Skills and MCP](Skills-and-MCP)** — built-in and project skills, creating a `SKILL.md`, connecting remote, Windows, or container MCP servers, grants, approvals, and troubleshooting.
- **[Windows computer use add-on](Windows-computer-use-add-on)** — optional MCP sidecar for the existing 1.0.2 app, including installation, grants, and screenshot handling.
- [Project README](https://github.com/MCShotty/UnrealCode#readme) — product overview and installation.
- [Desktop documentation](https://github.com/MCShotty/UnrealCode/blob/main/desktop/README.md) — current desktop behavior and architecture.
- [Security boundaries](https://github.com/MCShotty/UnrealCode/blob/main/SECURITY.md) — trust and permission model.
- [Release verification](https://github.com/MCShotty/UnrealCode/blob/main/desktop/VERIFY_RELEASE.md) — checksum and provenance checks for published installers.

## The main pieces

| Part | Responsibility |
| --- | --- |
| Electron main process | Project trust, credentials, Docker, GitHub, MCP connections, browser tabs, documents, and recovery. |
| React renderer | Chat, files, Skills, Connections, review, activity, and settings. |
| Go bridge in Docker | Sessions, tools, approvals, lifecycle events, and agent coordination. |
| Project folder | The files you choose to trust, including optional `.harness/skills`. |

The guide reflects **v1.0.2** and source commit [`3236e47`](https://github.com/MCShotty/UnrealCode/commit/3236e47d1067ae9cbd348c7b3eaa6ff276c7c4b4). Later releases may change UI labels or behavior.
