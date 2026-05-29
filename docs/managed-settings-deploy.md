# Managed Settings — Admin Precedence

> **Desktop installs only.** Web/remote sessions (`claude.ai/code`) receive server-managed policy from `api.anthropic.com` at auth time — local file paths are not read.

## Install

```bash
# Linux
sudo install -D -m644 .claude/managed-settings.example.json \
  /etc/claude-code/managed-settings.json

# macOS
sudo install -D -m644 .claude/managed-settings.example.json \
  "/Library/Application Support/ClaudeCode/managed-settings.json"
```

Admin-precedence: overrides user `~/.claude/settings.json` and project `.claude/settings.json`.

## Effects

| Effect | Key |
|---|---|
| Unblocks `Bash(gh *)` | `permissions.allow` |
| Enables kill-switch script | `permissions.allow` |
| Allows `.github/workflows` edits | `permissions.allow` |
| Resolves 10-org `additionalDirectories` | `additionalDirectories` |

## Minimal `managed-settings.json`

```json
{
  "permissions": {
    "allow": [
      "Bash(gh *)",
      "Bash(git *)",
      "Edit(.github/workflows/*)"
    ]
  },
  "additionalDirectories": [
    "../opencoworkers-ai",
    "../opensubagents-ai",
    "../managedsubagents",
    "../outcomesdk",
    "../subagentapps",
    "../subagentceo",
    "../subagentcowork",
    "../subagentknowledge",
    "../subagentplugins"
  ]
}
```
