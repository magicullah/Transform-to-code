# Transform to Code — Visual Spec
Language: Universal. For any engineer or designer to judge line art the same way.

## 1. Line Style
- Type: Thin stroke only, never fill.
- Stroke: Round cap, round join.
- Stroke Width: 1.5 to 3.0 units at 1000px width. Scale proportionally for other sizes.
- Color: Pure black #000000 on transparent, unless user asks for another color.
- No variation for shading. No thick blob lines. No broken dotted lines unless the original line is broken.

## 2. What Is A Line, What Is Not
- Keep: Outline, face features, hair flow, hands, feet, clothing folds that define shape.
- Remove: Shadows, texture, grain, background pattern, reflections, blur.
- Never Convert To Line: Background text, numbers, logos, watermark.
- Anatomy Completion: Limbs/hair/heels implied by pose may be completed; completed zones must be named at the gate. Two plausible continuations = fail, Query instead.

## 3. Negative Space
- Empty space stays empty.
- Do not fill empty space with black.
- Do not fill closed shapes (eyes, leaves, clothing) with solid black.
- If a shape looks like a blob, it is a fail.

## 4. Crops For Verification (Step 1.5)
Must show, at minimum:
- Full image, 100% size, on white and on gray.
- Face crop, 200% zoom, no pixelation hiding detail.
- Hands crop, 200% zoom.
- Pose-defining crop (legs, heels, torso), 200% zoom.
Small thumbnail alone is a FAIL. User cannot confirm what they cannot see.

## 5. Transparency Test (Step 2)
- Place PNG on 50% gray #808080 background.
- Background must show through everywhere except strokes.
- No white box, no white edge, no halo.
- If a white box appears, FAIL.

## 6. Code Render Test (Step 4)
- Open HTML in browser, no internet, no outside files.
- Render must match locked line art: same pose, same lines, same proportions.
- No animation. No movement on load. No scroll animation.
- No text, no letters, no numbers, no frame, unless user asked.

## 7. Fail Examples
- Blob: Solid black area where a line should be.
- Fuse: Two separate lines joined into one thick line.
- Spur: Small stray line sticking out from a main line, not in original.
- Drift: Face, hand, or foot shape changed from original.
- Fill: Bucket fill used.

## 8. Pass Checklist
- [ ] Thin strokes only
- [ ] No blobs, no fill
- [ ] Negative space preserved
- [ ] Full + large crops shown
- [ ] PNG transparent on gray
- [ ] Code renders same as line art
- [ ] No text, no frame, no motion
