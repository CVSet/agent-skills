# CVSet agent skills

Free skills that turn your AI agent into a careful job-search coach.
Each skill is one `SKILL.md` file. It tells the agent which [CVSet MCP](https://github.com/CVSet/mcp-guide) tools to use, in what order, and what never to do.

## Skills
| Skill | What it does |
| :--- | :--- |
| [improve-cv-score](skills/improve-cv-score/SKILL.md) | Finds the fixes worth the most points and works through them with you |
| [tailor-and-prepare](skills/tailor-and-prepare/SKILL.md) | Tailors your CV to one job and gets you ready for the first call |
| [mock-interview](skills/mock-interview/SKILL.md) | Practises interview questions one at a time, with feedback |
| [weekly-job-search-review](skills/weekly-job-search-review/SKILL.md) | A Monday review: applications, follow-ups and new matched roles |
| [close-skill-gaps](skills/close-skill-gaps/SKILL.md) | Turns missing skills into a plan, then adds them to your CV with evidence |

## Install
1. Connect CVSet to your assistant: [setup guide](https://github.com/CVSet/mcp-guide).
2. Add a skill:
   - **Claude (web/desktop):** download the skill folder as a ZIP and upload it in **Customize → Skills**.
   - **Claude Code:** copy the folder into `~/.claude/skills/`.
   - **Other agents:** paste the `SKILL.md` text into your agent's instructions.
<!-- TODO: check current Claude menu names before publishing -->

## Rules every skill follows
- Never invent skills, roles, numbers or achievements. Use only what is in the user's CV.
- Ask before using a paid tool, and say how many credits it costs.
- Never apply to jobs or send emails for the user.
- Never write factual answers to an employer's screening questions.
- Never say "apply" or "don't apply". Show the facts and let the user decide.

## Share your own skill
Built a useful workflow on top of CVSet? Open a pull request with a new folder under `skills/`. See [CONTRIBUTING.md](CONTRIBUTING.md).

Licence: MIT. CVSet's own scoring code is not part of this repo.
