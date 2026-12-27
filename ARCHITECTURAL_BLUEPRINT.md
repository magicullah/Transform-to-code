# Transform to Code — Architectural Blueprint
Language: Universal. Written so any engineer, in any country, can understand it, without needing to know the user.

## 1. What This System Does

Transform to Code turns a raster image, including a messy or noisy image, into three outputs:
1. Clean line art that has been checked
2. A PNG with a transparent background (RGBA, alpha = 0 for background)
3. A still image made only from CSS + SVG code, no motion

It is not one model call. It is a pipeline with checkpoints where a person must confirm before it moves forward.

## 2. Parts of the System

- **Input:** Accepts JPEG, PNG, WebP. Input may be messy. System must not assume input is already clean.
- **Best Explanation:** The system looks at the image and proposes the most likely main subject, using position, size, contrast, and continuous edges. This is called abduction: choose the best explanation from the evidence.
- **Cleaning:** Reduces the image to thin lines. Removes background clutter, texture, shadows, and solid filled areas, or turns them into edge lines.
- **Vector:** Turns the cleaned lines into SVG paths.
- **Transparency:** Turns white background into transparent alpha.
- **Code:** Produces one HTML file with inline CSS and inline SVG. No outside files, no animation, no JavaScript needed to show the image.
- **Gate Control:** Controls checkpoints, retry limits, and what happens when there is no response.
- **Storage:** Keeps the last good version at each checkpoint. Storage is never cleared on timeout or silence.

## 3. Flow

```
Input Image
  -> Best Explanation
  -> [Only if unclear] Show Query
  -> Make Line Art (Step 1)
  -> Confirm Line Art (Step 1.5)
  -> Make Transparent PNG (Step 2)
  -> Make Code (Step 3, CSS + SVG)
  -> Confirm Code (Step 4)
  -> Done: PNG + HTML
```

## 4. State Machine — States and Moves

States: START, BEST_EXPLANATION, QUERY, LINE_ART, CONFIRM_LINE_ART, PNG, CODE, CONFIRM_CODE, DONE, CLEANING

There is no automatic move on timeout. Every move needs an event.

| From | Event | To | What Happens |
|------|-------|----|--------------|
| START | Image arrives | BEST_EXPLANATION | Propose main subject |
| BEST_EXPLANATION | One clear main subject | LINE_ART | Skip Query, save time and tokens |
| BEST_EXPLANATION | Unclear, two equal subjects, or no clear subject | QUERY | Show Query |
| QUERY | User selects: Yeah, this is possible | LINE_ART | Continue with shown subject |
| QUERY | User selects: No, this is not possible | CLEANING | Fix current idea, stay in place, do not erase, do not go back to START |
| LINE_ART | Line art ready | CONFIRM_LINE_ART | Show full image + large crops |
| CONFIRM_LINE_ART | Yeah | PNG | Lock line art |
| CONFIRM_LINE_ART | No | CLEANING | Clean current version, do not erase |
| PNG | PNG ready | CODE | Make SVG from locked line art |
| CODE | Code ready | CONFIRM_CODE | Show rendered code |
| CONFIRM_CODE | Yeah | DONE | Lock PNG + HTML |
| CONFIRM_CODE | No | CLEANING | Clean code, do not erase |
| Any checkpoint | No response / system frozen | Same checkpoint | Pause and keep, see Section 6 |
| Any checkpoint | 3rd No | CLEANING / START FRESH | Offer Start Fresh with new image |

## 5. Technical Features

### 5.1 Best Judgment First
If the main subject is clear — large, central, with continuous edges — skip the Query. This saves one round, one display, one image transfer. The check moves to Step 1.5, where the line art can be seen and verified.

### 5.2 Show, Do Not Describe
When a Query is needed, show a picture, not a paragraph. Show a cropped image with background dimmed, and the proposed subject. Give two buttons only. Long text causes errors, especially with speech-to-text. A picture is universal.

### 5.3 Two Buttons Only, Closed Choice
All checkpoints use the same two buttons:
- Yeah, this is possible
- No, this is not possible

No free text, no Maybe, no retyping. This makes the decision clear and prevents typing errors.

No means: Needs cleaning. No does not mean erase, reject, or restart. Cleaning is a fix in place.

### 5.4 Stroke Method, Not Fill Method
Vector step uses skeleton + stroke:
1. Turn line art into black and white ink mask.
2. Reduce lines to 1-pixel-wide center lines.
3. Trace center lines into paths.
4. Output SVG `<path>` with `fill="none"`, `stroke`, `stroke-width`, `stroke-linecap="round"`, `stroke-linejoin="round"`.
5. Width comes from distance to edge, limited to a small range, to avoid thick blobs.

Fill method is forbidden. Fill turns closed areas into solid black shapes. It destroys empty space and turns lines into blobs. Stroke method keeps lines as lines.

### 5.5 Transparent PNG
PNG is RGBA. Background alpha = 0. No white box around the art. Test: place PNG on a gray background. Lines stay visible, background shows through.

### 5.6 Still Frame Only
Code output has no animation, no motion, no time-based change. HTML + CSS + SVG only.

### 5.7 Same Action Twice = Same Result Once
If the user clicks the same button twice because the screen froze or network repeated the click, the system moves once only. It does not count two rounds, and does not jump two steps.

### 5.8 Loop Limit
After 3 No answers at one checkpoint, offer Start Fresh with a new image. Do not loop forever. Do not auto-approve.

## 6. When Something Fails

### 6.1 No Response / Frozen System
No response means the system or network may have frozen, or the user is not looking. It does not mean Yes, and does not mean No.
System must:
- Stay at the same checkpoint
- Keep the last good version
- Not auto-approve
- Not auto-reject
- Not reset to START
- Not erase
- When the system recovers, the user decides again from the same checkpoint

This is Pause and Keep.

### 6.2 Null Means No Decision, Not Delete
Null = no decision was made.
- Null hypothesis: assume no change.
- Null set: empty decision set, not empty image set.

Silence never counts as a round, never counts as Yes, never counts as No. Erase only when the user clearly says: erase, forget, start fresh.

### 6.3 Unclear Image
If the best explanation is weak, do not guess. Go to Query and wait for the person. Guessing under low confidence creates errors: background texture becomes body lines, wrong subject is kept, solid areas are misread.

## 7. Rules That Must Always Hold

1. No guessing facts when unclear. If Step 0 is too hard to solve without guessing subject, identity, or text, STOP and ask. Anatomy completion is different: limbs, hair, and heels implied by the visible pose may be completed in retracing, must be flagged at the confirmation gate, and must pass the continuity test (one plausible continuation only).
2. No hidden change. Every change must be visible at the next checkpoint, in full size + large crops.
3. No erase on silence. Timeout and silence keep the work.
4. No fill. Vector output must not use filled paths for line-art areas.
5. No text in image. No letters, numbers, writing, or frame, unless the user clearly asks for it.
6. No motion. Code is still frame only.
7. No endless loop. Every checkpoint has a limit.

## 8. How To Check

- **Step 1.5:** Show full line art + large crops of important parts (faces, hands, pose). Person checks at large size, not small thumbnail.
- **Step 2:** Show PNG on gray background to check transparency.
- **Step 4:** Show rendered HTML next to locked line art. Person is the final check. Automatic checks are help only, not final.

## 9. History

Old versions (Trace Art to Code, Retrace Transform v2 to v5, Transform to Code v6 to v6.2) are in ARCHIVE_salute_history.md. They are kept as history, not as active systems. The final application is Transform Code Final Chain, a separate application with its own deployment. No state was copied from the earlier application.

## 10. Summary

The new part is not tracing alone. Tracing is known. The new part is the control logic that makes tracing safe and auditable: best explanation first, show with two buttons, stroke only, transparent PNG, still code, with pause-and-keep, no erase on silence, and a loop limit. This works under real failures: frozen screen, speech-to-text errors, and unclear images.

End of Blueprint. Universal language. Any engineer can read it.
