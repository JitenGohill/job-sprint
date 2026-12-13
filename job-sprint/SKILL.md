---
name: job-sprint
description: Use when the user pastes job links or asks for today's jobs: find fresh postings, tailor the resume, find a contact at each company, draft humanized outreach, and log it in a job tracker. Works for any field via a profile file.
---

# job-sprint

A daily job-application sprint: for each job, apply with a tailored resume and message at least one relevant person at the company.

Everything specific to the user lives in a **profile file**. This file only holds the steps, which are the same for every field. Wherever these steps say "profile: X", use field X from the profile.

## 0. Load the profile (every run)
- Look for `profile.md` in the user's working folder, then next to this SKILL.md. Read it before anything else.
- No profile yet: run **First-run setup** below, then continue.
- A profile field is blank: use the default stated in `profile.template.md`, and mention it once.

### First-run setup
Ask these one at a time, in plain words, and offer the closest example in `examples/` as a starting point:
1. Your name, home city, and work authorization line (or skip).
2. What roles are you after? (titles, and your field: e.g. software engineering, architecture, nursing)
3. Most years of experience a posting may ask for, and any titles to skip (e.g. senior, intern).
4. Where: which countries or cities, and will you relocate?
5. Where should I look for jobs? (LinkedIn searches, plus any field job boards)
6. Who should I message at each company, in order of preference?
7. Paths: your base resume (.docx), a templates file for messages (I can create one), and a tracker (.xlsx, I can create one). Portfolio link, and do postings in your field expect one?
8. Facts to stay honest about: skills or tools you have beyond the resume, and things you do NOT have.
9. Your 3-5 best results, with numbers if you have them. Before asking, read the resume and suggest candidates in the format "what you did → result → context", grouped by role type; the user confirms, fixes or adds. Never add a number the user didn't give.
If no templates file exists, copy `templates.example.md` to the working folder as profile: templates_file and write the answers to question 9 into its proof bank (replace the placeholder sections, keep "What good proof looks like" out of the user's copy).
Then write `profile.md` from `profile.template.md` with the answers, show it in one short block, and save it in the working folder.
After that, check which optional tools are available and say once, in one line each, what's missing and where to get it: hiring-panel (https://github.com/alexyc9381/hiring-panel-skill) for resume reviews, a humanizer skill for less AI-sounding messages, and the Apollo.io connector for contact emails. Set each to off if missing; the skill works without them.

## Hard rules
- Freshness: only jobs posted within profile: max_posting_age_days (default 7). Skip older ones in one line.
- Seniority: skip postings asking for more than profile: max_years, or with a title in profile: skip_titles. One line each.
- Only profile: target_roles in profile: locations.
- Never invent a fact on a resume or in a message. Only use the resume and profile: confirmed_facts; list anything else as a question for the user.
- If profile: humanizer is on, every message goes through that skill before the user sees it.
- If profile: apollo is on: one enrichment per job (a second only if the first has no email). Lookups only: never create contacts, add to sequences, or send from Apollo unless the user asks.
- Never send anything. Draft only; the user sends.

## Finding jobs (when the user asks for today's jobs)
Speed matters, so don't open postings one by one until the list is merged.
1. Run each source in profile: job_sources (LinkedIn queries filtered to the past week, job boards, lists). Use profile: role_keywords for the queries.
2. Drop jobs already in the tracker (same company + role) and duplicates across sources.
3. Keep the best ones up to profile: daily_target, best fit and newest first, and show them as one short list before working through them.

## Steps for each job
1. **Read the posting.** Note company, role, location, posting date, years asked for, and one specific thing about the team, product or projects. If a page shows no date, look for it in the job board's API or page data before guessing; say when a date is unknown.
2. **Tailor the resume** (see below).
3. **Find the contact.** Search for people at the company in the order given by profile: contact_priority, preferring people in the job's location or team. At a small company (about 50 people or fewer) or when the hiring manager isn't clear, use profile: small_company_contacts first. If profile: apollo is on, use it to find the person and their work email and LinkedIn URL. If it's off, don't guess at people: give the user 1-2 LinkedIn search strings for the top titles (e.g. `"{first title in contact_priority}" {Company} {city}`) and set Channel to LinkedIn. With Apollo on but no one found: give a LinkedIn search string such as `"{first title in contact_priority}" {Company}`. Person but no email: guess firstname@{domain} and mark it unverified.
4. **Draft** from profile: templates_file (if it's missing or its proof bank is empty, run setup question 9 first): a connection note plus either a LinkedIn message or an email. Use the proof points that match the role. If profile: portfolio_required is yes, link the portfolio and name the one or two projects most relevant to this posting. Keep emails under 150 words and LinkedIn messages under 100, with one short ask.
5. **Humanize** every message (if on).
6. **Log it** in profile: tracker_file: Date applied, Company, Role, Job link, Location, Contact name, Contact title, Contact email, Contact LinkedIn, Channel (Email if a verified email, else LinkedIn), Message sent (blank until the user confirms), Follow-up date (4 workdays after Message sent), Status = Applied, Notes (resume file used, unverified email). If the sheet has pre-styled empty rows, write into the first empty row instead of appending. If there's no tracker, create one with these columns.

## Tailoring the resume
- Optional review first: if profile: hiring_panel is on, run `/hiring-panel <resume path> <role and company>` with the posting text and use its findings. Don't use its full rebuild as the resume. It leaves `[ADD: ...]` where it needs a fact: ask the user, never fill them in.
- Make a copy of profile: base_resume and edit only the text of existing runs, so fonts, spacing and layout stay identical:
  - Location line: profile: location_line_format with the role's city. If the role is remote, or in the user's home city, leave out the "Relocating to" part. If the user isn't relocating (profile: locations), never add it.
  - Summary: rewrite it for this role, leading with the identity the posting wants, using only resume facts. Same length.
  - Bullets: reword up to about 8 experience bullets in place to use the posting's language and put the most relevant fact first. Keep every number and each bullet's meaning and length; don't merge, split or move bullets.
  - Skills: reorder so what the posting asks for comes first. Add only items in the resume elsewhere or in confirmed_facts; drop anything in not_true.
  - Leave headings, job titles, dates, education and contact lines alone.
- Re-check (if hiring_panel is on): run hiring-panel again on the tailored resume with the same posting, and keep its verdicts for the output. Don't make another round of edits from it unless the user asks; list what it still flags.
- Save as `{resume file name} - {Company} {Role}.docx` in `resumes/{YYYY-MM-DD}/` (today's date) next to the base resume, creating the day folder if needed. hiring-panel's own `.hiring-panel/` files are overwritten each run; that's fine, nothing else needs saving. Check it's still the same length as the base (compare extracted line counts, since PDF renderers paginate differently).
- For many jobs at once, give one sub-agent per job a brief with the posting, the resume text with paragraph numbers, the rules above and confirmed_facts; have each return paragraph number -> new text, then apply them.

## Output
One compact block per job, in this order:
1. **Job:** company, role, location, posted date, years asked for, and the job link (the posting URL as a clickable link).
2. **Resume:** the tailored file name and the changes in one or two lines (summary angle, bullets reworded, skills reorder), plus any questions.
3. **Hiring panel on the tailored resume** (if on): one line per reviewer with its verdict and the main reason (automated screen, hiring manager, day-one manager, rival applicant, CEO, recruiter, teammate), then "Closest to rejecting:" in one line, then up to 3 issues it still flags. Note any verdict that changed from the first run.
4. **Contact:** name, title, email (mark unverified), LinkedIn link.
5. **Messages:** each in its own code block so it copies as plain text.
