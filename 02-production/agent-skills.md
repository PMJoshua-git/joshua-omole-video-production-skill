# Agent skills and setup

This repository includes project-local [Agent Skills](../.agents/skills/) in the open `SKILL.md` format. They are committed with the project so collaborators and supported coding agents can discover the brand workflow:

- `joshua-video-direction` — concept, research, script, storyboard, and creative direction.
- `joshua-remotion-production` — implementation and the render/inspect/fix loop.

The main repository [SKILL.md](../SKILL.md) remains the complete production standard. These focused skills route an agent to the relevant parts of it and the supporting references.

## Install current Remotion guidance

The official Remotion skills are maintained separately so this repository does not pin a stale copy of Remotion's API guidance. In a Remotion project, run:

```sh
npx remotion skills add
```

To refresh later:

```sh
npx remotion skills update
```

Outside an existing Remotion project, the upstream skills CLI can install them:

```sh
npx skills add remotion-dev/skills
```

Review the installer prompt and choose the project-level scope if offered. Remotion documents project installation under `.agents/skills`; it also provides Claude compatibility through `.claude/skills`. Keep the Joshua-specific skills in this repository when installing/updating upstream skills, and check the working-tree diff so installer output has not replaced them.

## References and selection

- [Remotion Agent Skills](https://github.com/remotion-dev/skills) — official, maintained Remotion skills, including best practices, creation, markup, Studio, rendering, captions, and documentation lookup.
- [Remotion agent documentation](https://www.remotion.dev/docs/agents/) and [skills CLI](https://www.remotion.dev/docs/cli/skills) — setup and update instructions.
- [Awesome Claude Video Skills](https://github.com/zhuyansen/awesome-claude-video-skills) — a catalog for discovering video-related agent projects. It is not itself a focused production skill to vendor into this brand repository; evaluate individual entries for fit, license, maintenance, and output before adopting them.
- [Claude Remotion Skill](https://github.com/haidrrrry/claude-remotion-skill) — a third-party MIT-licensed Remotion motion-graphics skill. Its render/frame-inspection discipline informed the workflow above, while its opinionated visual rules were not copied because they may conflict with this brand's restrained direction.

Avoid copying an upstream skill wholesale unless there is a specific need, a compatible license, and an update plan. Prefer upstream installation for technical guidance and keep brand-specific direction here.
