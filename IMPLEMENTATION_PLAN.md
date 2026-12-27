# Transform to Code — Implementation Plan
Language: Universal. For an engineer to build the real application from the Blueprint.

## Goal
Build a real application that runs the Blueprint, not just a prototype that shows the steps.

## Tech — Any Stack That Meets The Spec
Front-end: Any web framework. Back-end: Any language. Image: Any library that can do skeleton + stroke.
No specific stack is required. What is required is the behavior below.

## File Structure (Example)

```
/app
  /src
    input.py — accept image, check type, size
    abduction.py — propose main subject, return confidence 0.0 to 1.0
    clean.py — binarize, remove background, skeletonize
    vector.py — trace center lines to SVG paths, stroke only
    transparency.py — RGBA, alpha 0 for background
    codegen.py — emit HTML + CSS + SVG
    gates.py — state machine, binary gates, loop limit, pause-and-keep
    store.py — save last good version at each gate, never delete on timeout
  /tests
    test_pack.md — see TEST_PACK.md
  /docs
    ARCHITECTURAL_BLUEPRINT.md
    VISUAL_SPEC.md
    README.md
    transform-to-code-skill.md
```

## Core Functions (Names Can Change, Behavior Must Not)

- `propose_subject(image) -> {subject_box, confidence}`
  If confidence >= 0.75, skip Query. If < 0.75, go to Query.

- `make_line_art(image, subject_box) -> line_art`
  Binarize, skeletonize, remove clutter. Output thin strokes only.

- `to_png(line_art) -> png_rgba`
  Alpha 0 for background. No white box.

- `to_svg(line_art) -> svg_string`
  Paths with fill="none", stroke, stroke-width, round cap/join. No fill paths for line areas.

- `to_html(svg) -> html_string`
  One HTML file, inline CSS + inline SVG. No animation, no outside files.

- `gate(state, decision) -> next_state`
  Decision must be Yeah or No only. No decision = stay in same state. No = clean in place, not erase. After 3 No at same state, offer Start Fresh.

- `save(state, artifact)` / `load(state)`
  Save last good artifact. Load on recovery after freeze. Never delete on timeout.

## State Machine
Implement exactly as in ARCHITECTURAL_BLUEPRINT.md Section 4. No hidden transitions. No auto-Yes on timeout. No auto-No on timeout.

## Acceptance
Run all tests in TEST_PACK.md. All must pass. Check VISUAL_SPEC.md for every gate. If one test fails, fix and re-run all.

## What Is NOT Needed For V1
- User accounts
- Cloud storage
- Animation
- Multiple styles
- Text in image

V1 = One image in, line art + PNG + code out, with gates, pause-and-keep, loop limit.

## Done Means
A new person can upload a messy image, click Yeah / No, get PNG + code, with no help, and an engineer can read the Blueprint and rebuild it without asking the original user.

End of Implementation Plan.
