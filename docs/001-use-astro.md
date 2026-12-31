# ADR-001: Use Astro for the website

Date: 2026-12-31
Status: Accepted

## Context
The portfolio must be free, fast, easy to update and open source. Content should be editable without touching layout code.

## Decision
Use Astro to build a static site, with content in Markdown/YAML.

## Alternatives considered
- Plain HTML/CSS: no build step, but content and layout get mixed
- Hugo: very fast, but Go templates are less flexible for custom UI
- Next.js: more than a static portfolio needs

## Consequences
- Static output that works on any static host
- Little JavaScript by default, which helps speed
- Adds a Node.js build step and dependencies to keep updated
