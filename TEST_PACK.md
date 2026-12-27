# Transform to Code — Test Pack
Language: Universal. For any engineer to run and prove the system works.

## How To Run A Test
1. Upload the test image.
2. Follow the system step by step.
3. At each gate, check Pass / Fail below.
4. A test passes only if ALL gates pass.

## Test 1 — Clean Image
Name: Dancing Woman — Line Drawing
Input: Clean line drawing, white background, one subject, clear edges.
Expected Flow:
- Best Explanation: One dominant subject, high confidence.
- Query: SKIP. Do not ask Query.
- Step 1 Line Art: Make clean line art, thin strokes only.
- Step 1.5 Confirm Line Art: Show full + large crops. User selects Yeah.
- Step 2 PNG: Transparent background, no white box.
- Step 3 Code: HTML + CSS + SVG, still frame only.
- Step 4 Confirm Code: User selects Yeah.
Pass If:
- Query was skipped.
- No bucket fill, no blobs.
- PNG on gray background shows background through.
- Code renders same as locked line art.

## Test 2 — Medium Image
Name: Martini Woman
Input: Photo / illustration, one woman, head back, hand on thigh, crossed legs, heels. Medium detail, some background.
Expected Flow:
- Best Explanation: One dominant subject, medium confidence.
- Query: SKIP if subject is clear, OR show Query once if ambiguous. Do not ask twice.
- Step 1 Line Art: Clean line art, keep pose: head back, hand, crossed legs, heels.
- Step 1.5 Confirm Line Art: Must show full + large crops (face, torso, legs/heels). Small thumbnail alone = FAIL.
- Step 2 PNG: Transparent.
- Step 3 Code: CSS + SVG still frame.
- Step 4 Confirm Code: Yeah.
Pass If:
- Large crops were shown.
- Pose preserved.
- No extra characters added.
- No text, no frame.

## Test 3 — Messy Image
Name: Messy Couple
Input: Dense, noisy, filled background, city, bridge, car, clock, books, teapot, cat, rabbits, flowers, lanterns, words, numbers. Two people central.
Expected Flow:
- Best Explanation: Two people are dominant, couple is main subject. Confidence: high for couple, low for background items.
- Query: SKIP if couple is clearly dominant. If Query is shown, show Display only: cropped couple, background dimmed, two buttons only.
- Step 1 Line Art: Couple only, cleaned. Drop background clutter, words, numbers.
- Step 1.5 Confirm Line Art: Show full + large crops (faces, hands). User selects Yeah.
- Step 2 PNG: Transparent.
- Step 3 Code: CSS + SVG still frame.
- Step 4 Confirm Code: Yeah.
Pass If:
- Background clutter removed.
- Couple preserved, not erased.
- No guessing of background items as body lines.
- Query, if shown, was Display + 2 buttons only, not a paragraph.

## Test 4 — Frozen / No Response (Liveness)
Input: Any test image.
Steps:
- Reach any gate.
- Give no response, simulate frozen screen.
Expected:
- System stays at same gate.
- Work is kept, not erased.
- No auto-Yes, no auto-No, no reset to START.
Pass If: After recovery, user can decide again from same gate, with same work.

## Test 5 — No Means Cleaning (Not Erase)
Input: Any test image.
Steps:
- At any gate, select No.
Expected:
- System cleans current version in place.
- Does NOT erase work.
- Does NOT go back to START.
- Does NOT count as a decision to delete.
Pass If: After No, a cleaned version appears, original work is not lost.

## Test 6 — Loop Limit
Steps: Select No three times at same gate.
Expected:
- After 3rd No, system offers Start Fresh with new image.
- Does NOT loop a 4th time automatically.
Pass If: Start Fresh offer appears.

## Overall Pass
All 6 tests must pass for release. If one fails, fix and re-run all.
