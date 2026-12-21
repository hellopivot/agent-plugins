# Pivot plugins for AI agents

Official plugins that connect AI coding agents to [Pivot](https://pivot.app).

| Plugin                      | What it does                                                                                                   |
| --------------------------- | -------------------------------------------------------------------------------------------------------------- |
| [`pivot`](./plugins/pivot/) | Work in Pivot from Claude Code or Codex: messages, spaces, rooms, blocks, goals, members and your Pivot inbox. |

## Claude Code

```bash
claude plugin marketplace add hellopivot/agent-plugins
claude plugin install pivot@pivot
```

Then run `/mcp` in Claude Code, select **pivot** and choose **Authenticate** to
sign in to Pivot. See the [plugin's README](./plugins/pivot/README.md) for what
it can do and what data it sends.

## Codex

```bash
codex plugin marketplace add hellopivot/agent-plugins
codex plugin add pivot@pivot
```

Then run `codex mcp login pivot` to sign in to Pivot in your browser.

## Support

- Documentation: https://pivot.app/docs/integrations/ai-agents-mcp
- Email: support@pivot.app

## License

MIT. See [LICENSE](./LICENSE).
