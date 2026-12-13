# job-sprint

A Claude skill for a daily job-application sprint, for any field. For each fresh job posting it tailors your resume, finds one relevant person at the company, drafts a short message, and logs it all in a spreadsheet tracker. You do the applying and sending.

## How it works
1. **Profile.** Everything about you lives in `profile.md`: your target roles, where to look for jobs, who to contact, your resume and tracker, and the facts it may use. The first time you run the skill it asks you a few questions and writes this file for you.
2. **Find jobs.** It searches your job sources (LinkedIn plus any boards you list) for postings from the last week, skips ones that are too senior or already in your tracker, and shows a short list.
3. **Per job.** It tailors a copy of your .docx resume to the posting (summary, bullets, skills order, never inventing facts), finds a contact, drafts a LinkedIn note and an email or message, and adds a tracker row with a follow-up date.

## Install
Copy the `job-sprint` folder into your skills folder (for Claude Code, `~/.claude/skills/`), or zip it and upload it as a skill on claude.ai. Then ask Claude for "today's jobs".

## Profiles
- `job-sprint/profile.template.md`: every field with its default.
- `job-sprint/examples/software-engineer.md`: junior software / AI engineer in the US.
- `job-sprint/examples/architect.md`: early-career architect (job boards, portfolio, firm contacts).

Copy the closest example to `profile.md` in your working folder and edit it, or let the first run ask you.

## Message templates
`job-sprint/templates.example.md` has the message rules, four templates (LinkedIn note, LinkedIn message, email to a hiring manager, email to a recruiter), two follow-ups, and an empty **proof bank**. The proof bank (your 3-5 best results, with numbers) is what makes each message specific, so fill it in. On the first run the skill suggests results from your resume and asks you to confirm them.

## Optional extras
- [hiring-panel](https://github.com/alexyc9381/hiring-panel-skill): seven-reviewer resume critique before tailoring (best for tech resumes).
- A humanizer skill to make drafts sound less like AI.
- The Apollo.io connector to find contacts' work emails and LinkedIn profiles.
Without them, the skill still runs; it just skips those steps.
