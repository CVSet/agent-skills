---
name: close-skill-gaps
description: Use when the user asks what skills to learn next, or says they learned a new skill.
---

# Close skill gaps

## Tools
`list_skills_to_learn`, `generate_learning_plan` (1 credit), `graduate_skill`

## Steps
1. Call `list_skills_to_learn`. Show the skills target roles ask for most.
2. Ask which 1 to 3 skills the user wants to learn and how many hours a week they have.
3. Offer a learning plan (1 credit, ask first) with `generate_learning_plan`.
4. When the user says they learned a skill, ask for real evidence: a project, a role bullet or a certificate.
5. Show the change, get a clear yes, then call `graduate_skill`.

## Never
- Add a skill to the CV without evidence and the user's approval.
