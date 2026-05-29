# GitHub Connection Scope — claude.ai

> **Status: partially documented.** Multi-org scoping for `github.com` connections is not fully specified in public docs. Contact Anthropic support to confirm per-org vs per-user enforcement.

## Where the setting lives

`claude.ai` → **Admin Settings** → **Claude Code** → GitHub connection

Or direct: `claude.ai/admin-settings/claude-code`

Requires org-admin role on claude.ai.

## Current behaviour (documented)

- Default connection is scoped to a **single selected repository**.
- Broadening to "all repos" in an org is available in the UI but the blast radius across multiple orgs is unclear from public docs.

## Recommended approach (until confirmed)

Add each org explicitly via the GitHub App installation:

1. Go to `github.com/settings/installations` (or org settings → GitHub Apps).
2. Find the **Claude** GitHub App.
3. Under **Repository access** → switch from "Selected repositories" to **All repositories** for each org individually.

This gives Claude Code sessions MCP access to all repos within each installed org.

## GHES

GitHub connection at `claude.ai/admin-settings/claude-code` only targets `github.com`. For GHES, see `ghes-setup.md`.
