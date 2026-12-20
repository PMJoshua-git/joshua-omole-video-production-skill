---
name: joshua-remotion-production
description: Implement or modify a Remotion video for Joshua Omole, including compositions, scenes, reusable motion components, audio, and render setup. Use when working in a Remotion project for this brand.
---

# Joshua Omole Remotion production

Follow the brand direction and technical standards in the repository. Read `SKILL.md`, `00-foundation/visual-identity.md`, `00-foundation/motion-language.md`, `02-production/technical-stack.md`, `02-production/project-architecture.md`, and `02-production/production-workflow.md`. Use the approved scene plan and `03-templates/scene-specification-template.md` as the implementation brief.

For current Remotion APIs and patterns, use the official Remotion Agent Skills and documentation rather than relying on copied, potentially stale API instructions. In a Remotion project, install/update them with `npx remotion skills add` / `npx remotion skills update`; otherwise, `npx skills add remotion-dev/skills`. The official `remotion-best-practices` skill covers the specialized Remotion skills. See `02-production/agent-skills.md` for repo setup and links.

## Implementation rules

- Default to Remotion, React, TypeScript, and SVG/CSS, following the existing project architecture where one exists.
- Keep scene content, timing, brand tokens, components, and media assets distinct. Use frame-based deterministic timing and named reusable components.
- Make movement explain a relationship, direct attention, show cause and effect, or establish rhythm. Do not impose a generic motion recipe when it weakens clarity or the brand.
- Reuse approved brand tokens and assets. Do not guess fonts, logos, or brand colors; surface missing inputs and use only documented fallbacks.
- Check current package APIs and platform export specifications before relying on them.
- Keep sources and rights for external media in an asset register.

## Render loop

1. Start Studio and render a short or low-resolution preview early.
2. Render the intended composition with the requested dimensions, frame rate, and duration.
3. Inspect the actual output, including representative frames and audio. Use frame extraction or Studio preview where available.
4. Fix visible issues such as clipping, unreadable copy, broken timing, missing assets, or inconsistent scene transitions; render and inspect again.
5. Report what was rendered and any unresolved limitation. Never claim a render was visually verified if it was not inspected.

Use `02-production/quality-control.md` for the full delivery checklist. Do not start a render until the story and scene plan are coherent.
