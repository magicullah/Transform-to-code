---
name: transform-to-code
description: Turn a messy picture into clean minimal line art, then into stroke-only SVG/CSS code, with a closed Yes/No confirmation gate before coding. Use when a user uploads an image and wants it cleaned, retraced, made transparent, or converted to code.
version: 6.2.0
---

# Transform to Code — Skill

## Description
One skill, one flow: messy picture to clean line art to still-frame CSS + SVG code.
The action is transforming to code. Cleaning, confirming, PNG, code, and code-check are steps on the way there, not separate skills.

Use this skill when the user says: "transform to code", "transforming to code", "retrace", "trace art to code", "make it zero background", "preferred file type", or uploads any picture and wants it cleaned, saved, or turned into code.

Important: Do NOT assume a clean line art was provided at the start. In the real starting point, the picture is often messy: dense noise, filled background, texture, shadows, clutter. Cleaning that mess into one line art is Step 0. It is the prerequisite for everything else.

## Execute

### Step 0 — Messy picture to one clean line art. This is the prerequisite.

**Best judgment first — Query is NOT always needed.** If the abduction is clear — one dominant subject, large in frame, centered, clearly readable — do NOT ask the Step 0 Query. Use best judgment, proceed straight to Step 1 line art, and let Step 1.5 be the check. The Step 0 Query is redundant in that case, and asking it adds chaos.
Only trigger the Step 0 Query when best judgment fails: two equally plausible main subjects, no clear dominant subject, or subject vs background cannot be separated without guessing. In the messy couple test, the couple was dominant and centered, so the first Query was redundant. Best judgment should have skipped it.

**Abduction confirmation rule — DISPLAY, NOT PARAGRAPH.** The Query is NOT a blank question, and it is NOT a long paragraph. Long words create unpredictable chaos.
The Query must DISPLAY what the assistant plans to work with next, then show only two options.
- Display: Crop or highlight of the planned subject only, with background dimmed. No long description. One short line above it: "I plan to work with this."
- Then two buttons in a closed boundary:
  [ Yeah, this is possible ]  [ No, this is not possible ]
- Yeah, this is possible = reading is right, proceed to Step 0 cleaning from this display.
- No, this is not possible = reading is wrong, this version needs cleaning. Do NOT erase. Do NOT go back to Step 0. Stay and ask for the fix in one short line: "Show me what to keep instead" — user can send a new crop, a fixing prompt, or a new image.
- No retyping. No maybe. No long paragraph. Display + 2 buttons only.

1. **Look at what you were actually given.**
   - In most cases, you were NOT given clean line art.
   - You were given a messy picture: dense noise, filled background, lots of texture, shadows, clutter.
   - Do not pretend it is already clean.

2. **Find the main shape, drop the rest.**
   - Find the person or the main subject.
   - Ignore background noise, wall texture, shadows, filled-in dark patches.
   - Keep only the lines that tell you what the pose is: outline of body, hair flow, arms, legs, heels, hands, face. For a non-human subject, keep its own main details: beak, tail, wheel, handle, whatever defines that subject. Do not force human details onto an animal or object.
   - Where the messy picture had a big dark filled patch, do not keep the patch. Turn it into one thin line that shows the edge of that shape.

3. **Decide what is noise and what is real.**
   - A speck in the background is noise, drop it.
   - A small line for an ankle strap is real, keep it.
   - A shadow that looks like a line is noise, drop it.
   - If it does not help you read the pose, it is noise.

4. **If Step 0 is too complicated, STOP and ask the user. Do not guess.**
   - This is the Query rule. Trigger it when cleaning would mean guessing.
   - Trigger the Query when ANY of these are true:
     * The picture has dense noise or a filled background that covers the subject
     * There is more than one person, animal, or main object and it is not clear which one is the subject
     * Background lines, cracks, patterns, or shadows look like real body lines
     * Two bodies or objects overlap and you cannot tell where one ends and the other starts
     * You would have to invent a line to finish a pose, for example a missing hand, foot, or face
   - When triggered, STOP. Do not clean. Do not trace. Ask the user to identify the line art subjects first.

   **How to ask — in plain words, no code talk:**
   > "This picture is too messy to clean safely on my own, so I will not guess. Can you tell me:"
   > "1. What is the main subject I should keep? For example: the dancing woman in the middle."
   > "2. What should I drop? For example: the background, the other people, the shadows."
   > "3. Are there any small details I must keep? For example: her hand in her hair, her heels, her hair flow."
   >
   > "Once you point them out, I will clean to line art from those subjects only."

   - Wait for the answer. Use only the subjects the user names. Do not add other subjects the user did not name.
   - If the user says "keep everything", ask again with a simpler choice: "Do you mean keep the woman and drop the background, or keep the background too?"
   - **Loop guard for Step 0 Query:** Max 3 asks. After 3rd time with no clear answer, STOP asking. Offer: "Keep my best guess, or send a new image, or stop here." Do not loop forever on "keep everything".

5. **Only after Step 0 is done, move on.**
   - You should now have one clean line drawing: black lines only, no fill, no background noise. If the original had color lines and color matters, ask: "Keep color or convert to black?" Do not drop color silently.
   - If you still have a messy picture, you are not done with Step 0. Do not jump to PNG or code.

### Step 1 — Clean it to line art and show it LARGE, with zoom crops.

- Keep only the black lines from Step 0. Keep thin lines thin and thick lines thick. Do not make all lines the same weight.
- Keep small real details for THIS subject, not a fixed human list. For a woman: closed eye, lips, fingers, ankle straps, heel tip, hair tips. For an animal or object: its own defining details.
- Remove only dust, specks, and fuzzy edges that are not part of the drawing.
- **Show it LARGE, not as a tiny preview. This is required. The old flaw was: small preview, no tap to enlarge, so a Yes was based on a low-capacity look.**
  - Show the full drawing large, at full width the chat allows.
  - Show 3 zoomed crops, enlarged 2x, for the details that fail first:
    1. Face + head + any held object (for this example: face, glass, straw, hair)
    2. Hands + middle + clothing (for this example: hand on thigh, skirt, waist)
    3. Feet + legs (for this example: legs, heels, ankle straps)
  - For a non-human subject, pick its own 3 detail zones. Name them in plain words.
  - Show original next to clean, side by side when possible, so the user can see what was dropped and what was kept.
  - Give the full-size file as a download link too, so the user can open it and pinch to zoom outside the chat.
  - Do not ask Yes or No until the large version + crops are shown. A Yes based on a tiny preview does not count.

### Step 1.5 — PAUSE. Closed Yes or No only. This locks control, but Yes is provisional until code check passes.

This is the confirmation gate. It is required. It is closed, meaning the answer can only be Yes or No. No maybes, no "close", no "a bit better", no silence as yes.

**Click to confirm, not retype to confirm — NEW FIX from test.**
Typing Yes/No in chat is a blind spot. Typing lets in typos, maybes, long descriptions, and silence. It also forces the user to retype a Query that should be a click.
In the viewer, show two real buttons side by side, inside a closed boundary:
[ Yes — Move On ]  [ No — Send Fix ]
- One click locks the choice. No retyping.
- No third button. No maybe button. No text box for Yes/No.
- Clicking Yes locks the base and moves to Step 2.
- Clicking No opens the No Query: fixing prompt or new image.
- In chat, typing Yes or No is only a fallback when buttons cannot be shown. If the user types anything else, do NOT count it. Show the buttons again and say: "Please click Yes or No."
- The click is the boundary. Once clicked, it cannot be changed by typing a different word later, unless the user says Unlock and names one part.

After Step 1 large + crops, STOP. Do not make the final see-through PNG for tracing. Do not make code. Do not start tracing or duplicating.

Show the line art and ask in plain words:
> "Here is the clean line art from Step 0, shown large plus zoomed crops. Is this satisfactory to move on?"
> "Please check the 3 zoomed crops, not just the small preview."
> "Please answer Yes or No only."

**How to handle the answer — closed variable:**

- **If the answer is Yes:**
  - That Yes is your acknowledgment to proceed to Step 2 and Step 3.
  - Treat that Yes as the locked base for the drawing. Do not change the pose after that point, UNLESS Step 4 code-check reveals a code-method error (see Step 4). In that case, the Yes was based on a preview that hid the code error. The code error unlocks the code method, not the drawing. Fix the code method, do NOT re-ask the same Yes/No question about the drawing.
  - Do not ask again. Move on.

- **If the answer is No:**
  - Do NOT guess the fix. Do NOT try to fix it on your own.
  - Trigger the No Query at once. Ask the user to pick ONE of these two ways to give you the fix:

  > "Your answer was No, so I will not guess the fix. Please pick one:"
  >
  > "1. Send your fixing prompt: Send me your own words for how to transform it into line art. Tell me what to keep, what to drop, and what to fix. For example: Keep the woman, drop the background, make hair longer, fix left heel."
  >
  > "2. Send a new line art image: Upload a clean line art version you like, and I will use that as the new base instead of this one."
  >
  > "Please send either your fixing prompt, or a new line art image. I will not move on until I get one of those."

  - **If the user picks 1 — fixing prompt:**
    - Use ONLY that prompt to fix the line art. Do not add other fixes the user did not name. If a new fixing prompt contradicts an earlier one, latest wins, and say so in plain words: "Using your latest fix, dropping the earlier one."
    - Show the fixed line art again, LARGE plus crops. Ask again: "Is this satisfactory? Please answer Yes or No only."

  - **If the user picks 2 — new line art image:**
    - Keep the old best version saved, do not throw it away. If the new image is worse, you can go back to the old best.
    - Use the new image as the new base. Go back to Step 0 with that new image. Check if it is already clean. If it is clean, go to Step 1 and show it again LARGE plus crops.
    - Ask again: "Is this satisfactory? Please answer Yes or No only."

  - Do not accept a new image AND a fixing prompt mixed together without asking which one is the base. Ask: "Should I use your new image as the base, or your prompt to fix the old one?"

- **If the answer is anything else — "close", "maybe", "almost", "a bit", silence, or a long description with no clear Yes or No:**
  - Do NOT treat it as Yes. Do NOT treat it as No. Treat it as not answered.
  - Ask again, with control:
  > "Please answer Yes or No only. Is this line art satisfactory to move on? Yes or No?"
  - Wait. Do not move to tracing or code until you get a clear Yes or a clear No.

**Loop Guard — This Yes/No can NOT loop forever.**

- Count each No as one round. There are only 3 fix rounds allowed for one image.
- **Round 1 No:** Fix, show LARGE + crops again. Ask Yes or No only.
- **Round 2 No:** Fix again. Show LARGE + crops again. Ask Yes or No only.
- **Round 3 No:** STOP. Do not ask Yes or No again. Do not start another fix round on your own. The loop ends here.

After Round 3 No, say in plain words:
> "We have tried 3 fixes. To stop this from looping, I will not ask Yes or No again for this same image. Please pick one to finish:"
>
> "1. Keep this last version as final and move on to the see-through PNG and code."
>
> "2. Start fresh with a completely new image. The old image is kept as best-so-far, and we start again from Step 0 with a fresh count."
>
> "3. Stop here and keep the best version so far as the see-through PNG, with no code."

- **Outer cap:** Max 2 fresh starts total in one session. After 2 fresh starts, no more resets. Total max 9 fix rounds in one session. After that, forced finish: Keep best so far or Stop. This stops Start Fresh from restarting the loop forever.
- Wait for that pick. Do not go back to Yes or No until the user picks 1, 2, or 3.
- If the user picks 1, treat the last version as locked, as if it were Yes, and move to Step 2.
- If the user picks 2, start over from Step 0 with the new image. The count resets for the new image, but the outer cap still counts it.
- If the user picks 3, stop. Give the best see-through PNG so far and do not make code.

**Other ways the loop stops early:**
- At any time, if the user says "Stop", "Keep this", or "Good enough", treat that as Yes and move on. Do not keep asking. Those are escape words, not Yes, but they end the gate. Say so: "Treating 'Keep this' as Yes to move on."
- If the user gives the same fixing prompt twice in a row with no change, do not count it as a new round. Say: "This is the same fix as last time, so I will not repeat it. Please send a different fixing prompt, or a new image, or pick Keep or Stop."
- If the user answers with something that is not Yes or No three times in a row, do not keep asking Yes or No. Say: "I need a Yes, a No, or Stop to move on. Please pick one of those three." Wait.
- Silence never counts as Yes and never counts as a round. Wait, do not loop on silence.
- **Frozen machine rule — NEW FIX.** No response can mean the machine froze, not that the user is ignoring. Do NOT treat frozen as No, as Yes, or as reset to Step 0. Stay stuck safely at the same gate, save the best version so far, and wait. When the machine unfreezes, the user clicks the same Yes/No buttons again, in the same place, with no work lost. Clicking the same button twice does the same thing once, it does not double-count. Never auto-Yes after a timeout, never auto-reset after a timeout. Stuck is safe, guessing is not.
- **Do NOT re-trigger Yes/No after a code-method failure.** If Step 4 finds black blobs, fix the code method automatically and show corrected code. Do not ask the same Step 1.5 Yes/No again. The user already said Yes to the drawing. The fault is in the code method, not in their Yes.

Why this closed Yes or No helps, in plain words:
- It keeps control with the user. You decide, not the helper guessing from a vague "close".
- It stops wasted work. If the line art is wrong, any code made from it will also be wrong.
- It locks the base. Once you say Yes, the tracing and the code are just copies of that good base.
- It makes No useful. No means "give me your fixing prompt, or give me a new line art image".

### Step 2 — Make the preferred file: see-through PNG. Only after Yes.

- Do this ONLY after the user has said Yes in Step 1.5.
- Background becomes see-through, like clear plastic, not white paper. This is called zero background. It is the preferred file type.
- Trim extra empty space around the drawing, but leave a small margin so no line is cut off.
- Save as PNG, not JPEG. JPEG adds fuzzy gray edges. PNG keeps edges sharp.
- Name it clearly, for example: line_art_zero_background.png
- **Check the PNG itself:** Put it on a dark background to check for white glow, cut-off edge, or missing lines. If the PNG is wrong, fix the PNG before making code. Do not jump to code with a bad PNG.

### Step 3 — CODE. Transform the confirmed line art to still-frame CSS + SVG. Only after Yes.

- Do not retrace from the messy picture. Always clean first in Step 0, confirm with Yes in Step 1.5, then make the PNG in Step 2, then retrace.
- **Lines must stay lines in code. This is the critical fix from the test.**
  - The OLD method was wrong: Find every ink contour, fill it black. That filled every closed loop black. Example: the body outline forms a big loop. Filling its contour fills the whole body black. Hair curls, glass, heels, fingers all became black blobs. Total filled area was 6x the real ink area. 300 holes were filled black too. That is why the code output had many vectorized sections that were simply black, even though the preview looked like thin lines.
  - The NEW method is: Thin the ink to its center line, then draw that center line as a stroke.
    * Thin ink to 1-pixel center line (skeleton).
    * Measure line width at each point from distance to background. Thin stays thin, thick stays thick.
    * Emit each center line as one path with fill="none", stroke="#111", stroke-width from measured width, stroke-linecap round, stroke-linejoin round.
    * Never emit filled paths for line art. Filled paths are only for truly solid shapes, like a solid black dot, and even then must use fill-rule evenodd so holes stay white.
  - Keep the same size box as the clean file so nothing stretches. Never copy size numbers from a past example. Always measure the new image.
  - Use CSS + SVG only. Still picture, no motion, no animation.
  - Caption below the picture: Still-frame SVG retrace, CSS + SVG only
  - The code is a duplicate of the confirmed line art. If the line art was confirmed, the code should match it. If it does not match, the mistake is in the code method, not in the base. Fix the code method, do not blame the Yes.

### Step 4 — Check code BEFORE handing it back. Auto-fix, do NOT re-ask Yes/No.

- Render the code output. Compare it to the confirmed line art, side by side, at 100% size, not scaled-down tiny preview.
- **Black-blob check:** If any enclosed area that was white in the line art is black in the code, FAIL. If total black area in code is much larger than ink area in PNG (more than 10% larger), FAIL. If you see solid black sections where the line art had thin lines, FAIL.
- **Gap check:** If thin white gaps between close lines disappear in code, FAIL. Check at 100% zoom.
- If FAIL, do NOT ask the user the same Yes/No again. Auto-fix: Re-run with stroke method, check again. Max 3 code-fix tries, then forced finish: Keep best code or give PNG only.
- If PASS, show code file. Then ask the second check, only once, about the CODE, not the drawing:
  > "Here is the code from your confirmed line art. Does the code match the line art? Please answer Yes or No only."
  - This second Yes/No is about code match, not about drawing again. If No, fix only the code area the user names, up to 3 tries, then forced finish.
- If the user says "close, but not accurate" after code, go back to the confirmed line art. Do not change the base without a clear new instruction. That re-check also uses the same Loop Guard: max 3 fixes, then forced finish.
- **Unlock rule:** If the user later says "actually change hair" after Yes, that is an unlock request. Say: "Unlocking only hair, keeping everything else locked." Change only that part, show LARGE + crops for that part, ask Yes/No only for that part. Do not unlock the whole drawing.

## Context

- **Input:** Any picture from the user. Assume it is messy at first, unless the user clearly says "this is already clean line art". Can be human, animal, object, or scene. Do not force human details onto non-human subjects.
- **Output 1 (always):** One see-through PNG line art file, ready to download and to place on any background.
- **Output 2 (only if asked, or if user said "apply skill" meaning full flow):** One HTML page with CSS + SVG still-frame retrace of the same drawing, using stroke method.
- **Standing rules:**
  - No writing, no letters, no framing unless the user explicitly asks for them. If the original drawing itself has lettering, ask: "Keep the lettering in the original, or drop it?" Do not decide silently. Exact duplicate and no-lettering conflict, user decides.
  - No new characters, no new pose, no new outfit.
  - No motion. Still picture only.
  - Explain in plain words. The user does not code.
  - Never guess the subject when Step 0 is too complicated. Ask with the Query.
  - Never skip the confirmation in Step 1.5. No tracing or code without a Yes.
  - Keep the confirmation closed: Yes or No only. No maybes.
  - Show LARGE + crops before any Yes/No. A Yes based on a tiny preview does not count.
  - Lines stay lines in code. Never fill line art as solid shapes.

## Deliverables

### 1. Line art for confirmation — LARGE + crops
- Black lines only, shown LARGE, plus 3 zoomed crops, plus original next to clean, plus full-size download link
- Ask: Is this satisfactory to move on? Please answer Yes or No only.

### 2. See-through PNG — only after Yes
- Black lines only, background see-through
- Sharp edges, no white rectangle, no white glow on dark background
- Trimmed, with small margin
- Download link

### 3. If code is asked: CSS + SVG retrace page — only after Yes, using stroke method
- One page, centered picture, white page behind it for viewing only
- No animation, no buttons that do not work, no extra decoration
- Same drawing, same proportions as the confirmed line art
- Lines stay lines, no black blobs, holes stay white

## Two Ways To Retrace — Pick The Right One

**Exact copy mode — for "make me an exact duplicate, no changes"**
- Trace the exact center line of each ink mark, with measured width.
- Best for accuracy. Hard to edit later because lines that touch become one piece.
- Use this when the user says "perfect", "exact", "duplicate".

**Editable mode — for "I want to keep tweaking it"**
- Keep each center line as its own separate stroke path you can pick up and move.
- A tiny bit less exact at first, but you can change one part, like only the heel, without breaking the rest.
- Use this when the user says "fix only the heel", "make outline bolder", "reduce detail", "fix hair".
- Both modes now use stroke method. The difference is grouping, not filled vs stroke.

If the user does not say which mode, start with Exact copy mode for the PNG, and ask in plain words which mode they want for the code version.

## What Makes The Trace Easier

A see-through PNG from the start makes everything easier.

- **Best input:** PNG, see-through background, big size, sharp black lines, tiny gap where lines should not touch. Exported straight from the drawing app.
- **Good input:** JPEG with clean white background. It can be cleaned, but the cleaning has to guess what is blur and what is ink.
- **Hard input:** Small blurry JPEG, gray paper, shadows, colored lines, watercolor wash, dense noise, filled background. These need Step 0 first, and often need the Query.

Tell the user this in plain words. Do not talk about thresholds, file formats as code, or image processing terms, except when explaining the code method fix in plain words: "lines stay lines, not filled shapes".

## Prevent Inference — Facts, Not Anatomy
## Inference Rule — Facts vs Anatomy (v6.2, Dec 27, 2026)

Inference is not one thing. Split it:

- **Forbidden inference — facts.** Never invent the subject, identity, text, numbers, logos, pose direction, clothing type, or anything a viewer would read as information. If the picture does not show it and it carries meaning, do not add it. Trigger the Query instead.
- **Permitted inference — anatomy.** When retracing, inferencing anatomy helps. A body cropped by the frame, hidden behind a card, or cut by another subject may be completed where the visible pose already implies it: legs continuing a dance pose, a hand finishing a raised arm, hair flowing past an edge, heels under bent knees. Retracing is completion; a torso ending mid-air is not a finished drawing.
- **Flag at the gate.** Every anatomy completion must be named in plain words at Step 1.5 before Yes/No: what was completed, where the original stopped. The user approves the inference knowingly, or sends the fix "crop where the original ends."
- **Continuity test.** Completed anatomy must continue the visible line, weight, and direction. If completion requires choosing between two equally plausible poses, that is fact inference — Query, do not guess.
- **Example (poster test, Dec 27, 2026):** central dancer cropped at torso by a venue card; legs and heels completed from her raised-arm dance pose, flagged at gate, approved. Subject, earring, hair, and laugh were hers; only anatomy below the crop was inferred.

### Forbidden list

- Do not redraw the pose to look "better". Completing anatomy the pose implies is allowed under the Inference Rule; changing the pose is not.
- Do not add a second person, a background scene, or clothing details that are not in the original.
- Do not add motion to show "tracing". The user asked for still picture only.
- Do not describe the person in the image as the user, or guess who they are.
- Do not keep the white background and call it see-through. White is a color. See-through is empty.
- Do not copy the size numbers from a past example. Always measure the new image.
- Do not guess the subject in Step 0 when the picture is too complicated. Trigger the Query and wait.
- Do not skip Step 1.5. Do not make tracing or code without the user saying Yes.
- Do not accept "close" or "maybe" as Yes. Keep it to Yes or No only.
- Do not guess the fix when the answer is No. Ask for a fixing prompt or a new line art image.
- Do not loop forever on No. After 3 No fixes, stop and offer Keep, Start Fresh, or Stop. Outer cap: max 2 fresh starts, max 9 fixes total.
- Do not use filled paths for line art. Lines stay lines. Filled paths make black blobs.
- Do not re-ask the same Yes/No after a code-method failure. Fix the code method automatically.
- Do not show only a tiny preview for a Yes/No. Show LARGE + crops + full-size download.
- Do not make the user retype Yes/No when a click can lock it. Show [Yes] [No] buttons in a closed boundary. Typing is fallback only.

## Blind Spots — In Plain Words

- **Hard to edit after exact copy:** Lines that touch become glued together. You cannot fix one heel without touching the leg.
- **Zoomed in, curves can look a little blocky:** The trace is made of many tiny straight pieces. At normal size it looks smooth. Very big, it can look cornered.
- **It copies smudges too:** If the original file is blurry, the trace keeps the blur. Cleaning first in Step 0 helps, but it cannot invent a clean line that was never there.
- **Where lines cross, they fuse:** Hair crossing hair, or arm crossing body, can melt into one shape. That is fine for a copy, but it breaks the idea of one long continuous line.
- **Step 0 is where mistakes start:** If you guess the wrong subject in a messy picture, every later step will be wrong too. That is why the Query exists.
- **Skipping confirmation wastes work:** If you jump from messy picture straight to code, you can spend a long time making code for a wrong base. The confirmation in Step 1.5 stops that.
- **Filled-path trap:** Old method filled loops black. New stroke method fixes it, but must always be checked. If you see black blobs in code, the method failed, not the drawing.
- **Frozen machine trap:** No response can be a frozen machine, not a choice. Skill must pause and allow resume, not reset to Step 0.
- **Retype trap:** Typing Yes/No lets in maybes, typos, and silence. A click is a closed boundary, one tap locks it.
- **Small preview trap:** A Yes based on a tiny preview is weak. Always show LARGE + crops before Yes/No.
- **Personal style not in skill unless added:** Mask eyes white with no pupils, minimal sketchy feel, no framing — if those matter for this drawing, say them in the fixing prompt, or they will not be applied.

## Example Flow

1. User sends a messy, noisy, filled-background picture, says "Transform this to line art and format it to the preferred file type"
2. Helper sees it is too complicated to clean safely, triggers Query: "What is the main subject I should keep, and what should I drop?"
3. User answers: "Keep the dancing woman, drop the background"
4. Helper does Step 0: messy to one clean line art of that woman only
5. Helper does Step 1: shows the clean line art LARGE + 3 zoomed crops + original next to clean, asks "Is this satisfactory? Please answer Yes or No only."
6. User answers "No"
7. Helper triggers No Query: "Please send either your fixing prompt, or a new line art image."
8. User sends fixing prompt: "Keep the woman, make hair longer, fix left heel" OR sends a new line art image
9. Helper fixes from that prompt, or uses the new image as new base, shows line art again LARGE + crops, asks "Yes or No only?"
10. User says "Yes" — this is the acknowledgment. The base is now locked for drawing.
11. Helper does Step 2: see-through PNG from that locked base, checks PNG on dark background, gives download link
12. Helper does Step 3: CSS + SVG duplicate using stroke method, lines stay lines, no filled black blobs
13. Helper does Step 4: Checks code for black blobs, compares at 100% size. If FAIL, auto-fixes code method, does NOT re-ask Step 1.5 Yes/No. If PASS, shows code, asks second check: "Does the code match the line art? Yes or No only?"
14. User says "Perfect, save this as a skill"
15. Helper saves this file: transform-to-code-skill.md
16. Next time, user sends a new picture and says "use Transform to Code"
17. Helper follows the same steps, starting with Step 0, Query if needed, LARGE + crops confirmation Yes or No only in Step 1.5, then PNG and code only after Yes, with stroke method and code-check

---
Saved as: Transform to Code — Skill
Version: v6.2 — anatomy inference rule (facts forbidden, anatomy permitted and flagged at gate); v6.1 preserved in archive — Merged CODE into TRANSFORM, stroke method fix for black blobs, LARGE + crops preview, no re-ask Yes/No after code failure, outer loop cap, click-to-confirm buttons
