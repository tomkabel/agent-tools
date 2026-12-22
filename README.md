# agent-tools

One install point for my agent tooling. This repo holds only the marketplace catalog. Every tool lives in, is tested in and is released from its own repository.

```
claude plugin marketplace add tomkabel/agent-tools
claude plugin install tiltrank@agent-tools
```

| Plugin | What it does | Repo | License |
|---|---|---|---|
| `tiltrank` | Turns a list of options into a scored ranking with a weight-stability check, then asks you to pick | [tomkabel/tiltrank](https://github.com/tomkabel/tiltrank) | MPL-2.0 |
| `be-ambitious` | Raises a task's outcome, standard and perspectives, then checks it against an outside judge | [tomkabel/be-ambitious](https://github.com/tomkabel/be-ambitious) | MIT |

Not in the catalog (not Claude Code plugins yet):

- [claude-select](https://github.com/tomkabel/claude-select): local web picker for AI-generated options. Claude Code reserves the `claude-` name prefix for Anthropic, so it fails `claude plugin validate` until renamed.
- [claude-delegate](https://github.com/tomkabel/claude-delegate): headless delegation to Claude Code, Codex, Hermes and Kimi Code.
- [google-ai-mode-mcp](https://github.com/tomkabel/google-ai-mode-mcp): MCP server for Google AI Mode, `npx @tomkabel/google-ai-mode-mcp`.

## Why a separate catalog

The tools share no code, use different stacks and licenses, and ship on different schedules. A catalog gives one `marketplace add` without merging histories, tags or CI. Plugins stay pinned to each repo's default branch; file issues in the tool's own repo.

## License

The catalog file is MIT. Each plugin keeps the license in its own repository.
