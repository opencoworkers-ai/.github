# GHES — Claude Code Integration

> **GitHub MCP does not support GHES.** The GitHub MCP server only targets `github.com`. For GHES, `gh` CLI is the only path.

## Authenticate

```bash
gh auth login --hostname <ghes-host>
# follow prompts as enterprise owner
gh auth status --hostname <ghes-host>
```

## Wire into Claude Code sessions

Add to `.claude/settings.json` or managed-settings:

```json
{
  "env": {
    "GH_HOST": "<ghes-host>"
  },
  "permissions": {
    "allow": ["Bash(gh *)"]
  }
}
```

`GH_HOST` makes `gh` default to the GHES instance without requiring `--hostname` on every call.

## Verify

```bash
claude -p "run: gh repo list <org> --limit 5" --allowedTools "Bash(gh *)"
```
