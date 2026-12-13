---
name: job-sprint
description: Use when the user pastes job links or asks for today's jobs: check fit, find a contact, tailor the resume, draft humanized outreach, and add rows to the job tracker.
---

# job-sprint

Goal: a daily target of applications (default 10), each with at least one message to a relevant person at the company. Follow-ups are a separate routine.

## Your setup (fill this in once)
Edit these values for your own search. The rest of the skill refers to them by name.
- `WORKDIR`: the folder that holds your resume, templates and tracker.
- `BASE_RESUME`: your base resume .docx in WORKDIR, used as input to hiring-panel.
- `TEMPLATES`: a Markdown file in WORKDIR with your message rules, templates and proof bank (short bullets of your best results, grouped by role type).
- `TRACKER`: an .xlsx tracker in WORKDIR with a sheet named "Tracker" (columns below).
- `HOME_CITY`: the city on your resume's location line.
- `WORK_AUTH`: your work authorization line, for example "U.S. Citizen" (leave out if you prefer).
- `TARGET_ROLES`: for example full stack, frontend, backend, AI/agent engineer.
- `MAX_YEARS`: the most years of experience a posting may ask for (default 2).
- `CONFIRMED_FACTS`: skills and facts you've confirmed beyond the resume, and things you do NOT have, so tailoring never overclaims.

## Hard rules
- Every message goes through humanizer:humanizer (embedded mode) before the user sees it.
- Only jobs posted in the last 7 days. Skip older ones in one line.
- Junior only: no more than MAX_YEARS asked for. Skip the rest in one line.
- Only TARGET_ROLES that match the resume.
- Resume location line is always "Relocating to {role city, ST}" when the role isn't in HOME_CITY (never "Open to relocating to", never a fixed city).
- Apollo: one enrichment per job (a second only if the first has no email). Lookups only: never create Apollo contacts, add to sequences, or send from Apollo unless the user asks.
- hiring-panel runs on every job, with that job's posting, before outreach is drafted.

## Files (in WORKDIR)
- BASE_RESUME as the input to hiring-panel; apply with the tailored .docx made from it for that job (in `resumes/`).
- TEMPLATES: read it at step 3, not before.
- TRACKER, sheet "Tracker". Edit it with openpyxl.

## Finding jobs (when the user asks for today's jobs)
Run the sources you have, then merge. Speed matters, so don't open postings one by one until the list is merged.
1. LinkedIn: a public LinkedIn job search tool such as agent-reach (`agent-reach linkedin jobs "<query>" --location "<city>"`), filtered to the past week.
2. New-grad lists on GitHub (for example SimplifyJobs New-Grad-Positions and vanshb03 New-Grad-2027). They cover every ATS (Workday, Greenhouse, Ashby, Lever, iCIMS) with no company list to maintain. Filter to the last 7 days, open, US, software/AI titles, no senior/intern/advanced-degree roles, and drop companies + roles already in TRACKER. A 🇺🇸 in a title means US citizenship is required.
3. Merge: drop duplicates between sources (same company + similar title). Keep the best ones up to the daily target, junior-titled and newest first, and show them as one short list before doing the steps for each job.

## Steps for each job
1. Get the job. Use pasted links, or the merged list above. Read the posting and note company, role, location, posting date, years asked for, and one specific thing about the team or product. Ashby job pages show no date: read `publishedAt` from https://api.ashbyhq.com/posting-api/job-board/<company>.
2. Find the contact with Apollo. apollo_search_people filtered to the company, titles in this order: hiring or engineering manager for the team, then a team lead or senior engineer, then a technical recruiter. At a startup of about 50 people or fewer, or when the hiring manager isn't clear, try the CTO, VP Eng or founder first. Prefer people in the job's location or team. Enrich the best match for work email and LinkedIn URL. No one found: give a LinkedIn search string such as `"engineering manager" {Company} {team}`. Person found but no email: guess firstname@{domain} and mark it unverified in Notes.
3. Draft from TEMPLATES: a connection note plus either a LinkedIn message or an email, using the proof-bank bullets for the role type. Every draft must pass the rules at the top of that file.
4. Humanize every message.
5. Fill the first empty row in Tracker (if rows are pre-styled, don't use ws.append; only set values so styling stays). Columns A-N: Date applied, Company, Role, Job link (cell text "Posting", URL as the cell hyperlink), Location, Contact name, Contact title, Contact email (with a mailto: hyperlink), Contact LinkedIn (cell text "LinkedIn", URL as the hyperlink), Channel (Email when Apollo has a verified email, otherwise LinkedIn), Message sent (blank until the user confirms), Follow-up date (formula, e.g. `=IF(K="","",WORKDAY(K,4))`), Status = Applied, Notes (resume version used, unverified email).

## Output
One compact block per job: fit line, contact, then the messages ready to copy. Keep it short so the user can move fast.

## Resume check with hiring-panel
The hiring-panel skill (github.com/alexyc9381/hiring-panel-skill) runs seven reviewers and writes `.hiring-panel/PANEL.md` and `RESUME-IMPROVED.md`.
- Run for every job, with that job's full posting after the resume.
- Don't use the panel's full rebuild as the resume. Tailor it using PANEL.md's findings:
  - Location line: "{WORK_AUTH} | {HOME_CITY} | Relocating to {City, ST}".
  - Summary: rewrite it for the role, leading with the identity the posting wants, using only resume facts. Keep about the same length.
  - Bullets: reword up to about 8 experience bullets in place so they use the posting's language and put the most relevant fact first. Keep every number and each bullet's meaning and length; don't merge, split or move bullets.
  - Skills lines: reorder so what the posting asks for comes first. Add only items the resume already shows elsewhere or that are in CONFIRMED_FACTS; drop anything you have no hands-on use of.
  - Leave headings, job titles, dates, education, projects and contact lines alone.
- For many jobs at once, start one sub-agent per job with a short brief (inputs, which paragraphs may change, CONFIRMED_FACTS). Have each write an EDITS.json of paragraph index -> new text, then apply them to the .docx.
- Make the tailored resume as a .docx from BASE_RESUME, editing the text of existing runs so fonts, spacing and layout stay identical. Save it in `WORKDIR/resumes` as `{Your name}CV - {Company} {Role}.docx`. Page check: compare the extracted line count of the tailored PDF with the base PDF (LibreOffice can paginate differently from Word).
- Never invent a fact. If a fix needs something not in the resume or CONFIRMED_FACTS, leave that line unchanged and list it as a question for the user.
- In the job's output block, summarize the changes in one or two lines, plus any questions. Note the file name in the tracker row's Notes.
- Invoke as `/hiring-panel <resume path> <role and company>` followed by the posting text. If the skill isn't available, say so in one line and continue.
- It leaves `[ADD: ...]` where it needs a fact. Ask the user; never fill them in.
