# Luca Pro Wiki — Schema

## Purpose
Public knowledge base and documentation for Luca Pro (www.luca.pro) — the first cloud accounting software built for AI agents. This wiki serves as product documentation, developer reference, and SEO content simultaneously.

## Audience
- SMB owners evaluating accounting software
- Developers and AI engineers integrating Luca Pro with agents
- Accountants looking for automation workflows
- Content source for YouTube scripts and LinkedIn posts

## Page Categories

### Getting Started
- `getting-started/overview.md` — What Luca Pro is, free tier + paid
- `getting-started/quickstart.md` — Set up an account and first transaction

### Agent-Ready (flagship section — owns the positioning)
- `agent-ready/overview.md` — Why Luca Pro is built for AI agents
- `agent-ready/cli.md` — Luca CLI: commands, install, usage
- `agent-ready/api.md` — Luca Pro API reference
- `agent-ready/mcp.md` — MCP server: how AI agents talk to Luca Pro
- `agent-ready/workflows.md` — Example agent workflows (bill processing, reconciliation, reporting)

### Features
- `features/invoicing.md`
- `features/bills.md`
- `features/gst.md`
- `features/financial-statements.md`
- `features/multi-currency.md`

### Guides (SEO-targeted)
- `guides/accounting-software-singapore.md` ← primary SEO target
- `guides/ai-agent-accounting.md` ← agent-ready positioning
- `guides/automate-bookkeeping.md`
- `guides/gst-filing-singapore.md`

### Comparisons
- `compare/luca-vs-xero.md`
- `compare/luca-vs-quickbooks.md`

## Cross-linking rules
- Every feature page links to the relevant agent-ready page (API/CLI/MCP)
- Every comparison page links to `agent-ready/overview.md`
- Agent-ready section is the hub — all roads lead there

## Maintenance
- Ingest: when a new feature or CLI command ships, update the relevant page
- Lint: bi-weekly (aligned with marketing plan cadence) — check for stale CLI docs, missing cross-links
- Log all changes to `log.md`
