# Monoplan MCP server

Connect your AI assistant to your [Monoplan](https://monoplan.io) workspace. Monoplan is shift planning and workforce management for teams with shift work: restaurants, cafés, retail and more.

With the Monoplan MCP server, Claude, ChatGPT, Cursor and other MCP clients can read the schedule, find gaps in staffing, check hours, manage employees and change shifts, using your own Monoplan sign-in and permissions.

This repository only holds documentation. The server is hosted by Monoplan, so there is nothing to install or run.

| | |
| --- | --- |
| **Server URL** | `https://app.monoplan.io/mcp` |
| **Transport** | Streamable HTTP (remote) |
| **Authentication** | OAuth 2.1 with your Monoplan account. No API key or client secret. |
| **Documentation** | [monoplan.io/developers](https://monoplan.io/developers) |

## Before you start

- You need a Monoplan account.
- An administrator turns on **AI agents (MCP)** in Monoplan under **Settings → Integrations → AI agents (MCP)**. Your workspace needs an active, paid [Pro subscription](https://monoplan.io/pricing). A free trial or the Viggo add-on alone does not give access to this connection.

## Signing in

You sign in with OAuth. When you add the server, your client opens the Monoplan sign-in page. Sign in with your own Monoplan account and approve the consent screen.

- Clients discover sign-in from the server's metadata and register themselves (dynamic client registration or client ID metadata documents), so you never paste a key or a client secret.
- The agent gets exactly the permissions your Monoplan role has, and only sees the organizations and departments you can see.
- Requested scopes: `profile`, `email` and `offline_access` (so the client stays connected). They identify you; they do not widen access.
- Administrators can see connected agents in Monoplan settings and revoke them.

OAuth metadata:

- Protected resource (RFC 9728): `https://app.monoplan.io/.well-known/oauth-protected-resource/mcp`
- Authorization server (RFC 8414): `https://app.monoplan.io/.well-known/oauth-authorization-server`

## Tools

The tool list only shows the tools your permissions allow. Read tools never change data. Write tools change data at once and are marked as destructive, so your client can ask for approval before running them.

| Area | Tool | What it does |
| --- | --- | --- |
| Workspaces | `list_organizations` | List the organizations you can access. Call this first; every other tool needs an `organizationId`. |
| Schedule | `list_shifts` | Shifts for a period, with employee and department |
| | `get_coverage` | Staffing compared with the planned need, to find understaffed days |
| | `get_planning_rules` | The planning rules that apply to the schedule |
| | `get_schedule_warnings` | Rule warnings for the current schedule |
| | `preview_shift_changes` | Test planned shift changes without saving them or notifying staff |
| | `list_reference_data` | Departments, positions, time zone and other IDs |
| | `list_employees` | Employees available for planning |
| | `create_shifts` | Create and publish shifts *(write)* |
| | `update_shifts` | Move or change shifts *(write)* |
| | `delete_shifts` | Delete shifts *(write)* |
| Employees | `get_employees` | Employee details |
| | `create_employees`, `update_employees` | Add or update employees *(write)* |
| | `deactivate_employees`, `reactivate_employees` | Deactivate or reactivate employees *(write)* |
| | `invite_members` | Invite employees to Monoplan *(write)* |
| Hours | `get_hours` | Hours worked per employee for a period (requires payroll access) |
| Agent changes | `list_recent_agent_changes` | Your recent changes made through an agent |
| | `undo_agent_change` | Undo a recent change, if the schedule hasn't changed since *(write)* |
| Other operations | `list_app_operations` | The administrative operations your role can run |
| | `read_app_operation` | Run a read operation |
| | `write_app_operation` | Run a write operation *(write)* |

## Connect your client

### Claude (claude.ai, Desktop and mobile)

1. Open **Customize → Connectors**, choose **Add**, then **Add custom connector**.
2. Enter `https://app.monoplan.io/mcp` as the URL.
3. Choose **Connect** and sign in with your Monoplan account.

On Claude Team and Enterprise, an owner adds the connector for the organization, and members then connect and sign in.

Step by step: [Connect Claude to Monoplan](https://monoplan.io/mcp-connection/claude)

### Claude Code

```bash
claude mcp add --transport http monoplan https://app.monoplan.io/mcp
```

Then run `/mcp` in Claude Code and authenticate the `monoplan` server.

### ChatGPT

1. Open [chatgpt.com](https://chatgpt.com) in a browser and go to **Plugins**. Select the plus button, then **Add custom MCP server**.
2. Name it `Monoplan` and enter `https://app.monoplan.io/mcp` under **Connection**.
3. Select **OAuth** under **Authentication**. Leave the client credential fields empty.
4. Confirm the warning about custom servers and create the plugin.
5. Install the plugin and sign in with your Monoplan account.
6. In a new chat, type `@` and select Monoplan.

OpenAI decides which ChatGPT plans can use custom MCP servers. In ChatGPT Business, owners and administrators add the server for the workspace.

Step by step: [Connect ChatGPT to Monoplan](https://monoplan.io/mcp-connection/chatgpt)

### Codex CLI

```bash
codex mcp add monoplan --url https://app.monoplan.io/mcp
codex mcp login monoplan
```

### Cursor

Add the server to `~/.cursor/mcp.json` (or `.cursor/mcp.json` in a project):

```json
{
  "mcpServers": {
    "monoplan": {
      "url": "https://app.monoplan.io/mcp"
    }
  }
}
```

Open **Settings → MCP** in Cursor and select **Connect** (or **Needs login**) next to `monoplan` to sign in.

### VS Code (GitHub Copilot)

Add the server to `.vscode/mcp.json`:

```json
{
  "servers": {
    "monoplan": {
      "type": "http",
      "url": "https://app.monoplan.io/mcp"
    }
  }
}
```

Start the server from the file or the MCP view, and sign in when VS Code asks.

### Other clients

Any MCP client that supports remote Streamable HTTP servers with OAuth can connect to `https://app.monoplan.io/mcp`. For clients that only support local (stdio) servers, use a bridge such as [`mcp-remote`](https://www.npmjs.com/package/mcp-remote):

```json
{
  "mcpServers": {
    "monoplan": {
      "command": "npx",
      "args": ["-y", "mcp-remote", "https://app.monoplan.io/mcp"]
    }
  }
}
```

## Example prompts

- "Which days next week don't have enough staff?"
- "Show this week's schedule by department."
- "Add a 09:00–17:00 shift on Friday for Ida in the kitchen."
- "How many hours has each employee worked this month?"
- "Undo the latest change."

## Good to know

- Ask the agent to list your organizations first. Belonging to more than one company never selects one automatically.
- `create_shifts` and `update_shifts` publish at once and notify staff. Use `preview_shift_changes` to try changes first, and ask the agent to explain changes before it makes them if you want to review them.
- Changes are recorded with the agent's name. Undo snapshots are kept for 90 days.
- Keep batches at or below 50 shifts and read periods at or below 62 days.
- Data the agent reads is sent to the AI provider you connect. Check your company's policy and that provider's terms.

## Public product server

Monoplan also runs a separate, read-only MCP server with public product information (plans, integrations and guides) at `https://monoplan.io/mcp`. It needs no sign-in and never returns workspace data. See [monoplan.io/developers](https://monoplan.io/developers).

## Links

- Developer documentation: [monoplan.io/developers](https://monoplan.io/developers)
- What an AI agent can do in Monoplan: [monoplan.io/mcp-connection](https://monoplan.io/mcp-connection)
- Privacy policy: [monoplan.io/privacy-policy](https://monoplan.io/privacy-policy)
- Terms: [monoplan.io/terms](https://monoplan.io/terms)
- Support: [support@monoplan.dk](mailto:support@monoplan.dk)
