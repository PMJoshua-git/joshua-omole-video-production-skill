# Reusable Project Architecture

## Recommended project layout

```text
joshua-video-project/
├── README.md
├── package.json
├── package-lock.json
├── remotion.config.ts
├── public/
│   ├── audio/
│   │   ├── voice/
│   │   ├── music/
│   │   └── sfx/
│   ├── images/
│   ├── fonts/                 # only licensed/approved font files
│   └── reference/             # source/reference material, not automatically used
├── src/
│   ├── index.ts
│   ├── Root.tsx
│   ├── brand/
│   │   ├── tokens.ts
│   │   ├── typography.ts
│   │   └── layout.ts
│   ├── components/
│   │   ├── text/
│   │   ├── diagrams/
│   │   ├── shapes/
│   │   ├── characters/
│   │   ├── transitions/
│   │   ├── audio/
│   │   └── branding/
│   ├── scenes/
│   │   ├── Scene01_Hook.tsx
│   │   ├── Scene02_Context.tsx
│   │   └── ...
│   ├── compositions/
│   │   ├── MainVideo.tsx
│   │   ├── VerticalCutdown.tsx
│   │   └── SquareCutdown.tsx
│   ├── data/
│   │   ├── script.ts
│   │   └── scene-data.ts
│   └── utils/
├── scripts/
│   ├── validate-assets.*
│   └── post-render-ffmpeg.*
├── docs/
│   ├── brief.md
│   ├── storyboard.md
│   ├── sources.md
│   └── qc-report.md
└── output/
    ├── previews/
    ├── masters/
    ├── cutdowns/
    ├── captions/
    └── thumbnails/
```

## Separation of concerns

- **Brand tokens:** palette, type roles, spacing, radii, shadows and safe-area rules.
- **Content data:** narration, labels, scene durations, source notes and CTA text.
- **Components:** reusable visual behaviours such as workflow nodes, connectors, title cards, callouts, process steps and lower thirds.
- **Scenes:** one meaningful narrative beat each.
- **Compositions:** the complete video and platform-specific variants.
- **Assets:** licensed media, audio, fonts and references.
- **Output:** rendered previews, masters and delivery files.

## Naming conventions

Use descriptive, searchable names. Examples:
- `WorkflowNode.tsx`
- `ProcessConnector.tsx`
- `BeforeAfterSplit.tsx`
- `Scene03_Bottleneck.tsx`
- `JoshuaExplainer_16x9`

Avoid `Card2`, `FinalFinal.tsx`, `newScene.tsx` and other names that conceal purpose.

## Scene component contract

Each scene should make the following easy to identify:
- its purpose in the story;
- its start and end frame or duration;
- required props/data;
- assets it uses;
- voiceover segment (if any);
- visual state at the start and finish;
- any accessibility notes.

## Asset register

For every external asset, record:
- filename;
- asset type;
- creator/source URL;
- licence/permission;
- date accessed;
- attribution requirement;
- scene(s) where used.

Do not treat a search result or an AI-generated output as automatically cleared for commercial use. Verify the applicable terms and provenance.
