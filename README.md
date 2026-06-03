# KiyomiKode Showcase

**A local-first AI coding product experience built around ownership, speed, and practical development workflows.**

KiyomiKode is a proprietary RMDW/Kiyomi product by Richard Echols. This public repository is a showcase and product brief. It does not contain the private application source code or licensed product distribution files.

## Product Summary

KiyomiKode was built to explore a simple idea: AI coding tools should help users build, inspect, and ship without forcing them into a complicated cloud-only workflow.

The product direction focuses on:

- Local coding workflows.
- AI-assisted project generation.
- Command-line and desktop-friendly usage.
- Clear product onboarding.
- Practical build tasks instead of generic chat.
- A user experience that makes AI coding feel owned, not rented.

## Public-Facing Architecture

```mermaid
flowchart TD
  A["User Request"] --> B["KiyomiKode Command Layer"]
  B --> C["Project Context"]
  C --> D["AI Planning + Code Generation"]
  D --> E["File Output / App Build"]
  E --> F["Preview, Review, Iterate"]
```

## What This Demonstrates

- Product design for AI coding workflows.
- Packaging a technical AI system into a user-facing product.
- Building a bridge between model output and actual files/apps.
- Thinking through onboarding, support, pricing, downloads, and distribution.
- Using modern AI tools as production partners, not just as chat assistants.

## Implementation Notes

The private implementation includes CLI and app-level work, product packaging, downloads, landing pages, and customer-facing assets. This public repo intentionally documents the product without exposing proprietary internals.

## Status

- Source code: private / proprietary.
- Public purpose: product brief and portfolio proof.
- Built by: Richard Echols, RMDW AI.

## Links

- Kiyomi Product Lab: https://kiyomibot.ai
- RMDW AI: https://rmdw.ai
- GitHub profile: https://github.com/RichardEchols

