# Recommended Technical Stack

## Recommended default: Remotion + React + TypeScript + SVG/CSS + FFmpeg

This is the primary recommendation for Joshua's reusable code-based video system.

### Why this stack

- Remotion defines a video as a React composition with explicit width, height, frame rate and duration, making it suitable for repeatable scene-based production.
- React and TypeScript encourage reusable, testable components and match the web-development environment already used for Joshua's site projects.
- SVG gives crisp, scalable diagrams, lines, nodes, icons and geometric illustrations.
- CSS and React are well suited to editorial typography, interface-like elements, layout and state-driven transitions.
- FFmpeg is a mature finishing tool for encoding, audio handling, scaling, stream mapping and media conversion.

### Responsibilities by tool

| Tool | Primary role | Use it when | Do not use it for |
|---|---|---|---|
| Remotion | Timeline, composition, scene timing, frame rendering | Most branded motion-graphics and explainer videos | A reason to add unnecessary complexity to a static video |
| React + TypeScript | Reusable components and scene logic | Building repeatable graphic systems and typed scene data | Storing all content in one giant component |
| SVG | Vector assets and diagrams | Process maps, connectors, icons, illustrations, shapes | Photographic texture or complex natural imagery |
| CSS | Typography, layout, simple transforms | Editorial layouts and UI-like motion | A complete substitute for deliberate animation design |
| FFmpeg | Final encoding and media operations | Export, mux, mix, scale, concatenate, inspect media | Rebuilding a complex scene timeline by hand when Remotion already owns it |
| Python + Pillow | Asset preparation, image manipulation, data utilities | Raster assets, image batches, generated textures, data preparation | The default scene/timeline renderer when Remotion is already the chosen system |
| Manim Community | Specialist mathematical and technical animation | Equations, graphs, coordinate systems, mathematical explanations | General business motion graphics with no mathematical need |
| MoviePy | Optional Python clip-level editing | Small scripts, quick prototypes or an existing MoviePy pipeline | The default foundation for a new reusable motion-design system |

## Technical cautions

- Remotion's current licensing is not OSI open-source licensing. Its December 2026 terms describe free use for individuals and teams of up to three people, including commercial video creation, subject to the terms. Re-check eligibility and license terms when circumstances change. Do not assume the same terms apply if the workflow becomes an agency, team or automated rendering service.
- Remotion itself does not grant rights to third-party codecs or media assets. Check the licenses for fonts, music, sound effects, images, clips and software dependencies.
- MoviePy 2 introduced breaking changes relative to 1.x. Use current documentation and do not copy old v1 examples into a v2 project without checking compatibility.
- FFmpeg's exact codec availability depends on the installed build. Verify the local build before relying on a particular encoder.

## Recommended production settings

Starting defaults for most social and educational videos:
- 30 fps;
- 1920×1080 (16:9) master for landscape explainers;
- 1080×1920 (9:16) for vertical-first pieces;
- 1080×1350 (4:5) or 1080×1080 (1:1) only when the distribution plan benefits from it;
- progressive video;
- MP4 container, H.264 video and AAC audio as a broadly compatible delivery target;
- 48 kHz audio where possible.

These are production defaults, not universal requirements. YouTube's upload guidance recommends MP4/H.264/AAC and preserving the frame rate used for the content. Platform limits and safe zones should be checked before each campaign.

## Rendering strategy

- Develop at target dimensions but preview at lower resolution or render a short frame range during iteration.
- Render scenes or sequences independently when that improves iteration, then assemble them in the main composition or finishing stage.
- Use Remotion's concurrency benchmark or measured local tests before increasing parallelism; rendering is CPU/GPU and memory intensive.
- Cache static assets and avoid recalculating expensive paths or data on every frame.
- Do not render the full video after every small design change.
- Keep a clean final render separate from previews and temporary frame sequences.

## When to choose another tool

- Choose Manim if mathematical correctness and graph/equation animation are central to the video.
- Choose Python/Pillow + FFmpeg for simple frame-based animations or highly controlled image sequences when React composition adds no value.
- Use a browser/canvas/WebGL renderer only when the visual concept genuinely depends on it and performance has been tested.
- Use MoviePy if there is an established Python-only workflow and the clip operations are straightforward; otherwise keep composition in Remotion and finishing in FFmpeg.

## Useful official documentation

See `04-research/source-library.md` for direct links to Remotion, FFmpeg, Manim, MoviePy, YouTube encoding guidance and the current license reference.
