# Joshua Omole — Code-Based Video Production Skill

**Edition:** 1.0 · **Research checked:** 5 December 2026  
**Purpose:** A reusable creative-direction and production system for making distinctive, code-generated videos for Joshua Omole's personal brand.

## What this is

This folder is the working creative and technical reference for producing Joshua Omole videos with code. It is written to guide an AI coding agent, creative collaborator, or the creator through research, concept development, scripting, storyboarding, scene design, animation, rendering, delivery, and learning from performance.

It is deliberately specific to **Joshua Omole**. It is not a general-purpose agency playbook, and it does not contain Frontlyne brand rules or client-brand variants.

## Start here

1. Read [`SKILL.md`](SKILL.md). It is the operating instruction set for using this folder.
2. Read [`00-foundation/creative-director-brief.md`](00-foundation/creative-director-brief.md) and [`00-foundation/brand-positioning.md`](00-foundation/brand-positioning.md) before developing any concept.
3. Choose the format in [`01-formats/video-format-library.md`](01-formats/video-format-library.md).
4. Fill in the brief and script/storyboard templates in `03-templates/`.
5. Use the production workflow and technical architecture in `02-production/` to build and render.
6. Run the checks in [`02-production/quality-control.md`](02-production/quality-control.md) before delivery.

## Folder map

- `00-foundation/` — brand strategy, audience, visual identity, storytelling, motion and sound/accessibility rules.
- `01-formats/` — video formats and when to use them.
- `02-production/` — recommended code stack, project organisation, workflow, quality checks, publishing and measurement.
- `03-templates/` — repeatable briefs, script/storyboard, scene specs and project structure.
- `04-research/` — research synthesis and a source register with links, dates and why each source matters.
- `05-examples/` — an example treatment showing how the system translates an idea into a video.
- `projects/` — rendered video projects and their editable production source.

## Important operating assumptions

- The visual identity starts from JoshuaOmole.com: calm, editorial, minimal, sage/slate, and high-trust.
- The currently established primary sage is `#55745C`. Other exact brand tokens and the current production font files should be read from the live brand/site implementation rather than guessed.
- The default production recommendation is **Remotion + React + TypeScript + SVG/CSS**, with **FFmpeg** for delivery finishing and media operations. Python is available for asset preparation, data processing and auxiliary automation. Manim is a specialist tool, not the default renderer.
- Platform specifications change. Confirm the destination's current requirements before final export. The platform guidance here is a safe starting point, not a permanent guarantee.
- The system favours original thinking and visual explanation over volume, hype, generic stock imagery, or animation for animation's sake.

## Using this as an agent skill

Keep the entire `joshua-omole-video-production-skill` folder together so the main `SKILL.md` can point to the supporting documents. In an assistant or coding-agent environment that supports folder-based skills, place the folder in that environment's skills directory. Otherwise, attach or open `SKILL.md` and the relevant reference files when starting a video project. A ZIP file sitting on your computer is not automatically loaded into an assistant's context.

A useful invocation is: **“Use the Joshua Omole Code-Based Video Production skill. Read SKILL.md, then use the relevant foundation, format, workflow and template files for this video.”**

This repository also includes focused, project-local Agent Skills under [`.agents/skills/`](.agents/skills/). See [`02-production/agent-skills.md`](02-production/agent-skills.md) for which skill to use and how to add/update the official Remotion skills alongside them.

## Updating the skill

Treat this as a living standard. When the website's brand tokens change, update `visual-identity.md`. When a production decision proves repeatable, document it in the relevant foundation or workflow file. Re-check source links and platform specs at least quarterly, and before a major distribution campaign.
