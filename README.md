# job-sprint

A Claude skill for a daily job-application sprint: find fresh junior roles, tailor your resume to each posting, find one relevant person at the company, draft a short humanized message, and log it all in a spreadsheet tracker.

## What it does
- Finds jobs posted in the last 7 days from LinkedIn and the GitHub new-grad lists, removes ones you've already applied to, and shows a short list.
- Runs [hiring-panel](https://github.com/alexyc9381/hiring-panel-skill) on your resume against each posting, then tailors a copy of your .docx (summary, bullets, skills order) without inventing facts.
- Uses Apollo.io to find a hiring manager, team lead or recruiter, with work email and LinkedIn.
- Drafts a LinkedIn note plus a message or email from your templates, and runs it through a humanizer skill.
- Adds a row per job to an .xlsx tracker with a follow-up date.

## Install
Copy the `job-sprint` folder into your skills folder (for Claude Code, `~/.claude/skills/`), or upload `job-sprint/SKILL.md` as a skill on claude.ai.

## Setup
Open `job-sprint/SKILL.md` and fill in the "Your setup" section: your working folder, base resume, templates file, tracker, home city, target roles and the facts you've confirmed about your experience.

## Works with
- [hiring-panel](https://github.com/alexyc9381/hiring-panel-skill) for resume review
- A humanizer skill for message rewriting
- Apollo.io connector for contacts
- agent-reach (optional) for public LinkedIn job search
