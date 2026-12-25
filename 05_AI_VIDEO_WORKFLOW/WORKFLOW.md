# AI Image-to-Video Workflow — Natural Slice of Life

## Production loop
1. **Break the script into shots.** One main action per shot.
2. **Select identity references.** Use Clara and/or Alden's original reference sheets.
3. **Create a still keyframe.** Decide shot size, camera angle, pose, gaze, emotion, lighting, and background.
4. **Approve the keyframe.** Check face, hair, costume, proportions, hands, and screen direction.
5. **Animate from the approved keyframe.** Ask for one primary action and restrained secondary motion.
6. **Review the clip frame-by-frame.** Reject identity drift, morphing, jitter, limb distortion, foot sliding, and background warping.
7. **Repair or regenerate.** Simplify the action or shorten the clip rather than adding more prompt adjectives.
8. **Edit the scene.** Use reaction shots, inserts, ambience, and pauses to create rhythm.

## Motion principles for natural anime
- **One primary action per shot:** e.g. turn head OR lift cup, not both plus walking and speaking.
- **Anticipation:** a tiny preparatory shift before a larger movement.
- **Ease-in / ease-out:** start and settle gently; avoid constant mechanical speed.
- **Follow-through:** hair and loose fabric settle slightly after the head/body stops.
- **Overlapping action:** eyes, head, shoulders, hair, and clothing should not all move at exactly the same time.
- **Weight shift:** feet and hips should support the character's balance.
- **Micro-motion:** breathing, blink, eye focus, tiny posture adjustments.
- **Hold:** let the character rest in a readable pose; not every second needs movement.

## Suggested clip durations (starting points)
- Idle / breathing: 3–5 s
- Small facial reaction: 2–3 s
- Head turn: 2–3 s
- Walking: 3–5 s
- Conversation listening shot: 3–5 s
- Environment insert: 4–6 s

These are planning ranges, not guarantees of model stability. Shorter clips are often easier to control.

## Suggested frame-rate language
Describe the intended animation cadence as restrained 2D anime timing. Do not force every motion to be fully smooth at 24 unique drawings per second. A mix of held poses and carefully spaced motion often feels more authentic to hand-drawn anime.

## Camera
- Prefer locked-off camera for subtle acting.
- Use slow push-in only when the emotional beat motivates it.
- Avoid combining camera orbit, character turn, and walking in the same shot.
- Maintain screen direction across cuts.
- Use wide / medium / close-up coverage to hide difficult transitions.

## Continuity between shots
Record for each shot:
- Character screen position.
- Facing direction and eyeline.
- Hand holding any prop.
- Prop location.
- Costume / hair state.
- Lighting direction and time of day.
- Camera height, lens feel, and framing.
