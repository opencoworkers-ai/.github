# opencoworkers-ai · canonical Claude context

This file is auto-loaded into every Claude Code session in the `opencoworkers-ai` GitHub organization. Keep it short, factual, and current.

## Org identity

- **Org**: `opencoworkers-ai` under the `subagentmcp` GitHub Enterprise
- **Mission**: codify each company department as a deployable Claude coworker — version-controlled, plugin-driven, reachable via Cloudflare tunnel
- **Sibling org**: [`opensubagents-ai`](https://github.com/opensubagents-ai) — provides the substrate (`subagent-plugins` for code intelligence, `coworker-plugins` for the org-flavored knowledge-work overlay, `skills`, `agents-orchestrator`, `agents-rubrics`)
- **Domain**: `opencoworkers.com` (Cloudflare account `e6294e3ea89f8207af387d459824aaae`)
- **Default model**: `claude-opus-4-7` for orchestration/synthesis; `claude-sonnet-4-6` for routine skill execution; `claude-haiku-4-5` for librarian/index tasks

## The relationship

| Concern | Repo (org) |
|---|---|
| How we code | `opensubagents-ai/subagent-plugins` (code-intelligence Claude Code marketplace) |
| Our org-flavored knowledge-work plugin overlay | `opensubagents-ai/coworker-plugins` (sibling marketplace; bridges to this org's departments) |
| **Our deployable department coworkers** | **`opencoworkers-ai/*` (this org — one repo per department)** |
| Shared Agent Skills consumed by managed-agent sessions | `opensubagents-ai/skills` |
| Session orchestration with rubrics + outcomes | `opensubagents-ai/agents-orchestrator` |
| Reusable rubrics | `opensubagents-ai/agents-rubrics` |

Each department in `opencoworkers-ai` is a Claude coworker: a repo containing its CLAUDE.md, `.mcp.json` pointing at the `coworker_kb_toolkit` MCP profile, `.claude/settings.json` enabling the plugin set the department needs per `DEPARTMENT-MATRIX.yaml`, and the department's actual deliverables.

## Department-to-plugin matrix

See [`DEPARTMENT-MATRIX.yaml`](./DEPARTMENT-MATRIX.yaml). Sixteen departments map to N plugins each, drawn from `opensubagents-ai/coworker-plugins`. A department repo's `.claude/settings.json` enables the plugins assigned to its department.

## Conventions

### Code

- TypeScript everywhere unless a repo's README says otherwise. Strict mode on.
- Lint via the repo's own config — never globally; install with the dep tree.
- Tests live next to the code they test, named `*.test.ts`.

### Commits + PRs

- Conventional Commits: `feat:`, `fix:`, `chore:`, `docs:`, `refactor:`, `test:`, `perf:`, `ci:`
- One concern per PR. Squash-merge. Delete branch on merge.
- Every PR references an issue or a Channel thread.

### Secrets

- Never put real secrets in code or `.env.example`. Use GitHub Actions secrets at the org level.
- For local dev, use 1Password CLI: `op run -- <cmd>`.

### Cloudflare

- Account `e6294e3ea89f8207af387d459824aaae` (alex@jadecli.com) hosts both `opencoworkers.com` and `opensubagents.com`.
- Tunnels and Workers provisioning runs through the `cloudflare-*` MCP servers in the `coworker_kb_toolkit` Docker MCP profile (OAuth-authorized) — not the `cloudflared` CLI.

### Atlassian (work tracking)

- This org maps to a Jira project named `OCA` (mirrors `opencoworkers-ai`).
- Each department repo = epic. Each task = story.
- Sibling Jira project `OSA` mirrors `opensubagents-ai`.

## How to ask Claude for something

1. State the outcome, not the steps. Claude turns outcomes into plans.
2. If urgency matters, say so. Otherwise default is "high quality, no rush."
3. Reference the repo by name, not by URL.
4. Push back on Claude's plan if it seems off — don't accept it just to be polite.

## Where to go next

- The matrix: [`DEPARTMENT-MATRIX.yaml`](./DEPARTMENT-MATRIX.yaml)
- Substrate marketplaces: [`opensubagents-ai/subagent-plugins`](https://github.com/opensubagents-ai/subagent-plugins) and [`opensubagents-ai/coworker-plugins`](https://github.com/opensubagents-ai/coworker-plugins)
- First active department coworker: [`engineering-design-product`](https://github.com/opencoworkers-ai/engineering-design-product) — produces the first PRDs and proves the pattern
