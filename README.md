# Cortex System

A read-only executive mediation layer for attention protection.

## Philosophy

> **Nothing becomes ambient until it has passed through intent.**

Two apps, one system. Cortex is calm. Prefrontal is focused.

## Components

### Cortex (Ambient Display)
- **Purpose:** Passive, read-only reflection of approved decisions
- **Devices:** 32" monitor, iPad, Apple TV (6-10 feet viewing)
- **Repo:** [github.com/druik/cortex-display](https://github.com/druik/cortex-display)

### Prefrontal (Active Planning)
- **Purpose:** Where decisions happen, inbox review, daily planning
- **Devices:** MacBook, iPhone (1-2 feet viewing)
- **Repo:** [github.com/druik/prefrontal](https://github.com/druik/prefrontal)

## Specs

- [WORKFLOW-SPEC.md](./WORKFLOW-SPEC.md) — Data flow, item model, display rules
- [DESIGN-SPEC.md](./DESIGN-SPEC.md) — Colors, typography, spacing, components
- [BACKLOG.md](./BACKLOG.md) — Current project backlog

## Stack

- Next.js + TypeScript + Tailwind
- Supabase (PostgreSQL)
- iOS Shortcuts for calendar sync

---

*Cortex reflects decisions. It does not make them.*
