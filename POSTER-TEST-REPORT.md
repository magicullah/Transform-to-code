# Transform to Code — Poster Test Report
Date: 2026-12-27
Input: multi-subject event poster (messy, multi-subject, text-dense)
Flow: Step 0 Query triggered (confidence < 0.75) -> Yeah -> line art -> No (fix: single continuous line art) -> continuous line -> Yes -> transparent PNG (gray test pass) -> stroke-method SVG/HTML (204 paths) -> blob check fail 1.35x -> auto-fix stroke width -> 0.98x pass -> Yes code matches -> DONE
Rule learned: inference forbidden for facts/identity/text; permitted for anatomy the pose implies, flagged at gate (legs/heels completed below poster crop, approved knowingly).
