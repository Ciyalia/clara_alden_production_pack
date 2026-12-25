# Clara & Alden — Production-Ready Asset Pack
Version: 1.0 | Prepared: 25 December 2026

## Purpose
A consolidated, non-destructive asset library for an AI image-to-video workflow targeting natural 2D anime slice-of-life animation.

## What was changed
- Consolidated the two supplied ZIPs into one consistent folder structure.
- Preserved supplied source artwork in the organized character/shared folders; no source artwork was overwritten.
- Separated Clara and Alden references, expressions, eyes, hair, motion poses, and shared sheets.
- Split Clara's three-panel blink strip into individual open / half-closed / closed reference images. The original full strip remains available.
- Added an asset register, character continuity notes, production workflow, shot planning templates, QC checklist, and reusable image-to-video prompts.
- Added visual planning sheets for shot breakdown and motion direction.

## Important limitations / integrity notes
- No original character artwork was redrawn or silently altered.
- Upscaled images are larger files, not new animation frames; they do not add motion detail.
- Several source sheets are RGB images with a checkerboard pattern baked into the pixels. They are **not transparent PNGs**, even if the checkerboard looks like transparency. Do not use them as cutouts without background removal and edge inspection.
- RGBA files contain an alpha channel, but inspect the alpha before assuming every visible region is cleanly separated.
- Sprite sheets remain intact. They have not been automatically chopped into individual body parts because boundaries and intended crop regions are not reliably defined.
- Alden has useful expression/motion references, but there is no dedicated three-stage blink strip in the supplied material. A matching blink reference is listed as a new asset to create.
- New planning assets are production aids, not new character illustrations. This avoids inventing or drifting from the established character designs.

## Recommended starting points
1. Clara: `01_CHARACTER_BIBLE/Clara/Clara_Character_Reference_ORIGINAL.png`
2. Alden: `01_CHARACTER_BIBLE/Alden/Alden_Character_Reference_ORIGINAL.png`
3. Clara expressions: `02_CLARA/Expressions/`
4. Clara blink: `02_CLARA/Eyes/`
5. Clara motion: `02_CLARA/Motion/`
6. Alden motion: `03_ALDEN/Expressions_and_Motion/`
7. Prompt templates: `05_AI_VIDEO_WORKFLOW/Prompts/`

## File naming
- `ORIGINAL` = source artwork retained as supplied.
- `HD` = upscaled source version.
- `REFERENCE` = identity anchor; do not treat as a motion instruction.
- `MOTION` = pose / action reference, not guaranteed to be a continuous animation.
