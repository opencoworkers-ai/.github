# Multi-Org Local Checkout

> **Remote container caveat.** `additionalDirectories` lets Claude Code read sibling paths, but `CLAUDE.md` and `.claude/settings.json` from those directories are **not** auto-discovered in remote sessions — only the primary repo's config loads.

## Clone all 10 orgs

```bash
for o in managedsubagents opencoworkers-ai opensubagents opensubagents-ai \
          outcomesdk subagentapps subagentceo subagentcowork \
          subagentknowledge subagentplugins; do
  gh repo clone "$o/$o" "../$o" 2>/dev/null || true
done
```

## Register in managed-settings

```json
{
  "additionalDirectories": [
    "../managedsubagents",
    "../opencoworkers-ai",
    "../opensubagents",
    "../opensubagents-ai",
    "../outcomesdk",
    "../subagentapps",
    "../subagentceo",
    "../subagentcowork",
    "../subagentknowledge",
    "../subagentplugins"
  ]
}
```

Claude Code will allow reads/edits inside these paths within a session.
CLAUDE.md content from sibling repos must be explicitly `--add-dir`'d or appended via `--append-system-prompt`.
