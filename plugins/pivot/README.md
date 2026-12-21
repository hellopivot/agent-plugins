# Pivot for Claude Code and Codex

Work in [Pivot](https://pivot.app) from Claude Code or Codex. Ask your agent to catch you up
on a room, reply in a thread, find a goal, update a block, check who is in a
space, or clear your Pivot inbox, and it does it through Pivot's official MCP
server, as you.

## Install

### Claude Code

```bash
claude plugin marketplace add hellopivot/agent-plugins
claude plugin install pivot@pivot
```

Then, in Claude Code, run `/mcp`, select **pivot** and choose **Authenticate**.
Your browser opens Pivot's **Authorize access** screen. Choose **Personal** to
let the agent act as you, or an organization you administer to let it act as that
organization's integration user, then select **Authorize**.

### Codex

```bash
codex plugin marketplace add hellopivot/agent-plugins
codex plugin add pivot@pivot
codex mcp login pivot
```

The last command opens the same **Authorize access** screen in your browser.

## What's included

- **MCP server** `pivot`: `https://api.pivot.app/mcp` (Streamable HTTP, OAuth
  2.1 with dynamic client registration). Its tools cover spaces, rooms,
  messages and threads, blocks and block data, members, roles, labels, groups,
  invites, recordings and your notifications.
- **Skill** `pivot`: tells the agent how to use those tools well, such as how to
  page through long lists, why reactions replace the caller's whole list, which
  fields a message edit needs, and to confirm before sending or deleting.

## What it sends, and where

The plugin runs no local code and adds no hooks. It only points your agent at
`https://api.pivot.app/mcp`. Tool calls carry the arguments the agent chooses to
Pivot, and the results (messages, member names, room and block content) go
back to your agent and the model behind it, under that provider's terms.
Sign-in tokens are stored by Claude Code or Codex, not by this plugin.

A connected agent can do anything the identity you authorized can do through
Pivot's REST API, including sending messages and deleting content. There are
no narrower scopes yet. To disconnect, revoke it under **Settings › Personal API
keys › MCP authorizations** (personal) or **Org admin › Integrations**
(organization).

## Links

- Documentation: https://pivot.app/docs/integrations/ai-agents-mcp
- Privacy policy: https://pivot.app/legal/privacy-policy
- Terms of service: https://pivot.app/legal/terms-of-service
- Support: support@pivot.app

## License

MIT. See [LICENSE](./LICENSE).
