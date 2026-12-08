---
name: improve-cv-score
description: Use when the user wants a better CV score or asks what to fix first in their CV.
---

# Improve my CV score

## Tools
`list_cvs`, `get_cv_report`, `get_cv_text`, `score_cv` (3 credits), `get_account`

## Steps
1. Call `list_cvs`. If there is more than one CV, ask which one.
2. Call `get_cv_report`. Show the overall score and the 3 weakest dimensions.
3. Sort the fixes by points gained. Show the top 3 first.
4. Work on one fix at a time. Read the exact text with `get_cv_text`.
5. If a fix needs a number, ask the user for the real figure. Never guess. Leave `[add number]` if they do not know.
6. When the user has made changes, offer to re-score. Say it costs 3 credits and ask first. Check `get_account` if credits may be low.

## Never
- Judge the CV yourself. CVSet calculates the score with fixed rules.
- Add skills, tools or results that are not in the CV.
