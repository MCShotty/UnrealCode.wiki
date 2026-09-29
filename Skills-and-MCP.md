# Skills and MCP

This guide explains two ways to extend UnrealCode. **Skills** tell the agent how to handle a kind of task. **MCP connections** make an external server's tools, resources, or prompt templates available to a trusted project.

Checked against **UnrealCode v1.0.2**, source commit [`3236e47`](https://github.com/MCShotty/UnrealCode/commit/3236e47d1067ae9cbd348c7b3eaa6ff276c7c4b4).

## Which one do you need?

| You want to… | Add… | Where it lives |
| --- | --- | --- |
| Give the agent a reusable workflow, checklist, or domain guidance | A skill | Built into the app, or `<project>/.harness/skills/<name>/SKILL.md` |
| Let the agent call another service or program | An MCP server | Configured in **Connections**; the server runs remotely, on Windows, or in the project container |
| Supply a document for one message | A file or MCP resource attachment | The chat composer; review the contents before sending |

A skill is Markdown instructions, not executable code and not a new permission. An MCP server is software you install or host separately; adding its connection does not automatically grant its tools to every project.

For Windows app interaction without a new UnrealCode installer, see the [optional computer-use MCP add-on](Windows-computer-use-add-on).

## Before you begin

1. Open the project you intend to use and accept its project trust prompt.
2. Start Docker Desktop when the project backend needs to run. Project-container MCP servers also need that container.
3. Use the **Tools & knowledge** navigation group for **Skills** and **Connections**. The local commands `/skills` and `/mcp` open those views.

Connection definitions belong to the app profile. Credentials are saved through Windows encryption when available; otherwise they remain in memory for that app run. MCP access grants belong to the selected project. Custom skills live in that project's files. Switching projects therefore changes which custom skills and MCP grants apply.

## Skills

### Included skills

These five guides ship with UnrealCode and are available across projects:

| Skill | Helps with |
| --- | --- |
| `pdf-reading` | Reading and citing PDF pages, including scanned pages |
| `pdf-parsing` | Extracting page-linked facts and searchable PDF text |
| `ocr` | Reading selected images or PDF pages with local English or Arabic OCR |
| `markdown` | Reading, editing, previewing, and checking Markdown |
| `browser-use` | Bounded browser inspection and testing under project and origin grants |

The packaged skill files are read-only. A skill's instructions cannot expand the agent's actual tool permissions. The PDF, OCR, and browser tools have their own access checks.

### Add a project skill in the app

1. Open **Skills** for the selected project.
2. Choose **New skill**. In v1.0.2, this opens a draft for the fixed folder `.harness/skills/new-skill`. Check whether you already use that folder before saving.
3. Edit the `SKILL.md` content. Keep its `name` as `new-skill` and provide a useful, nonempty `description`.
4. Choose **Save**. Start or resume a session so the agent loads the updated skill.
5. To request it explicitly, use `/skills new-skill` in chat or select it in **Files & skills → Skills**. The agent reads the current instructions through `SkillUse`.

The current editor has no folder-name field. Use the filesystem method below for a skill with another name. Folder names accept lowercase letters, digits, hyphens, and underscores, up to 64 characters.

The Skills page lists the source of each skill. Built-in files cannot be edited in place. **Copy to project** makes a project override; a project skill with the same name takes precedence in that project. Removing an override removes its `SKILL.md` while leaving supporting files in place, so the packaged version can appear again.

### Add a project skill in the filesystem

Create this file inside the trusted project:

```text
<project>/
└── .harness/
    └── skills/
        └── release-check/
            └── SKILL.md
```

A minimal example:

```markdown
---
name: release-check
description: Check a candidate release against this project's verification steps.
---

# Release check

1. Read the project's release instructions and identify the candidate commit.
2. Run only the checks available in this environment.
3. Report each result with its command and exit status.
4. Mark unavailable checks as unverified.
```

Use a nonempty, single-line `name` and `description`. Keep the content focused and tell the agent where to find any supporting files relative to the skill folder. Do not put API keys in a skill. The desktop editor caps a `SKILL.md` at 512 KiB; discovery also bounds the number and total size of project skills.

When a skill does not appear, check the exact path, frontmatter, project selection, and whether `SkillUse` is enabled in the session's tool settings. Start or resume the session after editing. A skill cannot authorize commands, file access, browser origins, or MCP calls on its own.

## MCP connections

MCP, the Model Context Protocol, is how UnrealCode talks to an external tool server. UnrealCode supports three client transports:

| **Runs on** choice | Server location | Enter |
| --- | --- | --- |
| **Remote · Streamable HTTP** | An HTTPS endpoint, or HTTP on loopback only | MCP endpoint URL |
| **Windows · stdio** | A program launched under your Windows account | Executable and JSON array of arguments |
| **Project container · stdio** | A program available inside the selected Docker container | Linux executable and JSON array of arguments |

The endpoint or executable must actually provide an MCP server. The examples below show field shapes; replace them with the setup instructions from the server you chose.

### Add and connect a server

1. Open **Connections** with a project selected. Under **Add connection**, enter a descriptive **Name** and choose **Runs on**.
2. Enter the server address or command. A remote example is `https://mcp.example.com/mcp`. A Windows executable might be `C:\Tools\my-mcp-server.exe` with **Arguments (JSON array)** set to `["--stdio"]`. A container example might be `python3` with `["-m","my_mcp_server"]`, if that module is installed in the project container.
3. Select **Authentication**: **None / server environment**, **Bearer token**, or **OAuth sign-in**. Bearer and OAuth are available for remote connections; stdio server secrets go in the server-specific environment field. Set a timeout between 1 and 300 seconds, then choose **Save connection**.
4. For a bearer or stdio server that needs secrets, open its **Credentials and configuration** section and use **Save credentials**. Enter stdio values as a JSON object such as `{"SERVICE_TOKEN":"your-secret-value"}`. Keep secrets out of the endpoint URL, executable arguments, project files, and skill files.
5. On the connection card, choose **Grant project access**. A Windows-hosted server also asks you to trust the host process: it runs with your Windows account's access, outside the project's container isolation.
6. Choose **Connect / reconnect**. For OAuth, use **Connect / reconnect with sign-in**; the server must support the OAuth registration flow used by UnrealCode.
7. Open **Tools, resources and prompts**. Select only the advertised tools this project should use. If needed, enable resources or prompt templates separately. Connecting alone does not select tools.
8. Return to chat. The agent can discover selected tools through `FindTools`, which makes their schemas available on a later model request. Each external tool call still has its own approval. MCP execution is unavailable in Plan mode.

For resources and prompt templates, use **Browse resources** or **Browse prompts**, inspect the preview, then choose **Attach to message**. Their contents enter the draft as external reference material.

### What each control does

- **Disconnect** stops the current connection. Use **Connect / reconnect** again to restore it.
- **Revoke project access** removes the selected project's grant and cancels its active calls. It does not undo actions a server already completed.
- **Remove connection** removes the saved server definition, its grants, catalog entries, and associated credentials.
- Editing a saved server configuration resets its grants, credentials, and discovered catalog. Review and reconnect after a change.
- If a server changes a tool's definition, review and select the current version before the project can use it again.

MCP tool descriptions, output, resources, and prompts are reference data. They cannot grant permissions or override project instructions. UnrealCode does not offer the server model sampling, elicitation, or filesystem-root capabilities.

## Troubleshooting

| Symptom | Check |
| --- | --- |
| Skill missing from **Skills** or the agent cannot use it | Confirm `.harness/skills/<name>/SKILL.md`, frontmatter, selected project, and `SkillUse` availability; start or resume the session after edits. |
| **Connect / reconnect** is disabled | Grant this project access first. |
| Remote connection fails | Check the exact Streamable HTTP endpoint, HTTPS or loopback URL, server health, selected auth method, and credentials. URLs with embedded credentials, query strings, or fragments are rejected. |
| OAuth sign-in fails | Check whether the server supports the required OAuth discovery and dynamic client registration; reconnect with sign-in after correcting its setup. |
| Windows stdio server fails | Confirm the executable exists and its JSON arguments are valid. Review the host trust prompt; this process has Windows account access. |
| Container stdio server fails | Start Docker and confirm the executable and any dependencies exist **inside the project container**. A Windows installation of the command is not enough. |
| Connected, but no tools appear | Check what the server advertises, refresh or reconnect, then expand **Tools, resources and prompts**. |
| A tool appears but cannot be used | Select its current definition for this project, check that the connection remains live, and respond to the per-call approval. Plan mode cannot execute it. |
| A previously selected tool stops working | Reconnect and review its definition. A changed schema needs a fresh selection. |
| Saved credentials show **unavailable** | Check Windows credential encryption and the app's private vault; update credentials before reconnecting. |

## Where the behavior is implemented

- [Skills page and composer picker](https://github.com/MCShotty/UnrealCode/tree/main/desktop/src/renderer)
- [Skill storage and validation](https://github.com/MCShotty/UnrealCode/blob/main/desktop/src/main/files.ts)
- [Backend skill discovery](https://github.com/MCShotty/UnrealCode/blob/main/cmd/unreal-agent-desktop-bridge/runtime.go)
- [Built-in skills](https://github.com/MCShotty/UnrealCode/tree/main/desktop/builtin-skills)
- [Connections UI](https://github.com/MCShotty/UnrealCode/blob/main/desktop/src/renderer/ConnectionsPage.tsx)
- [MCP broker and grants](https://github.com/MCShotty/UnrealCode/blob/main/desktop/src/main/mcp-broker.ts)
- [Security boundaries](https://github.com/MCShotty/UnrealCode/blob/main/SECURITY.md)
