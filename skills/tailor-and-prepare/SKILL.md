---
name: tailor-and-prepare
description: Use when the user shares a job link or description and wants to apply or prepare for a first call.
---

# Tailor and prepare

## Tools
`list_cvs`, `tailor_cv_for_job` (1 credit), `get_job_status`, `get_application`, `generate_application_pack` (1 credit), `get_download_link`

## Steps
1. Get the job link or text. Pick the CV with `list_cvs`.
2. Ask before tailoring: "This uses 1 credit. Go ahead?"
3. Call `tailor_cv_for_job`. If it is queued, check with `get_job_status`.
4. Show the fit score and the main suggestions with their "why". The user accepts or skips each one.
5. Offer the application pack (1 credit, ask first). It has a cover letter, interview questions, call prep and a follow-up email.
6. Give a PDF or Word link with `get_download_link` when the user asks.
7. Remind the user that they apply themselves.

## Never
- Submit the application or send emails.
- Write factual answers to screening questions (salary, right to work, notice period). Tell the user to answer them.
- Say "apply" or "don't apply".
