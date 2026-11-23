# Agent Configuration

Give your agents instructions, skills and MCP servers, for every sandbox or for one.

```sh
boxquell agent set --instructions rules.md --mcp servers.json      # for every sandbox
boxquell agent skill-add ~/.claude/skills/my-skill
boxquell agent set --sandbox mybox --instructions project-rules.md # on top, for one sandbox
boxquell agent show                                                # what is configured, and where
boxquell agent show --sandbox mybox
boxquell agent skill-rm <skill>
```

## What goes where

A sandbox gets the global set with its own on top.

| Item | Format | Arrives in the sandbox as |
|---|---|---|
| Instructions | Markdown file | `CLAUDE.md` for Claude Code, `AGENTS.md` for Codex, opencode and pi |
| Skills | A directory with a `SKILL.md` | `~/.claude/skills` and `~/.agents/skills` |
| MCP servers | JSON file | Registered with Claude Code, and written to `~/.config/boxquell/mcp.json` for other agents |

The MCP file looks like this:

```json
{ "name": { "command": "...", "args": ["..."] } }
```

An empty file removes the instructions or MCP servers. The same settings are in the app under Settings, Agents, and in each sandbox's Agent tab.

## Environment and autostart

```sh
boxquell set mybox --env KEY=value
boxquell set mybox --autostart claude
```

See [[Sandboxes]]. For API keys use [[Secrets]], not environment variables.

## LLM gateways

For Claude Code settings such as a LiteLLM gateway, see [[Secrets]].

Next: [[Secrets]] | [[Software]] | [[Desktop App and Web UI]]
