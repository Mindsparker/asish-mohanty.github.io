# ADR-002: Host on GitHub Pages

Date: 2026-12-31
Status: Accepted

## Context
Hosting must have no running cost, support HTTPS and need no server maintenance.

## Decision
Host on GitHub Pages and deploy with GitHub Actions.

## Alternatives considered
- Cloudflare Pages: has PR previews, but adds a second platform
- Self-hosted server: full control, but has cost and upkeep

## Consequences
- Code, pipeline and hosting stay in one place
- GitHub is not open source (accepted trade-off)
- No built-in PR preview environments
- Static only, so the AI agent will need a separate backend
