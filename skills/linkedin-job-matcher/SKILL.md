---
name: "linkedin-job-matcher"
description: "Use when Ary asks to find, scan or match jobs on LinkedIn: reads his resume, confirms skills and search parameters, scores roles, then drafts a tailored resume and cover letter."
---

# LinkedIn Job Matcher

Find LinkedIn roles that fit Ary, score them, and produce ready-to-submit application documents for the ones he picks.

## Step 1 — Read the resume
- Use the resume Ary attached in this chat. If none is attached, use the master resume details from the jobs project. If neither is available, ask him to attach it.
- Pull out: titles and dates, total years of experience, tools, vendors, metrics, education and certifications.

## Step 2 — Confirm skills and parameters (one round of questions)
Use AskUserQuestion (multi-select where it fits) to confirm:
1. **Skills**: list the skills found on the resume and ask him to tick the ones he wants to lead with and add any that are missing.
2. **Role types**: e.g. product marketing, growth/marketing, channel/partner sales, BDR/SDR, account management, consulting.
3. **Locations**: default set is Sydney, Melbourne, London, New York and the San Francisco Bay Area. Ask him to tick or untick them, add others, and pick a work mode (on-site / hybrid / remote) for each.
4. **Level**: work this out from the resume (about 2–2.5 years means Associate / Entry–Mid; leave out Senior/Lead/Manager+ unless he asks for them) and confirm it with him.
Also ask once about deal-breakers (e.g. no graduate programs, salary floor, contract only).
Don't ask again within the same run.

## Step 3 — Search LinkedIn
- Use the browser (his preferred browser, signed in to LinkedIn). Load the built-in-browser or chrome-browser skill first.
- Go to linkedin.com/jobs/search and set keywords, location, experience-level filter, date posted (past week by default) and remote filter.
- Run a separate search for each role type × location. Use these LinkedIn location strings: "Sydney, New South Wales, Australia", "Melbourne, Victoria, Australia", "London Area, United Kingdom", "New York City Metropolitan Area", "San Francisco Bay Area". Open each promising listing and read the full description.
- Collect about 5–10 listings per city (up to ~40 in total): title, company, city, work mode, posted date, URL, Easy Apply (yes/no), salary if listed (in local currency), visa/sponsorship wording, and the key requirements.
- Remember the time zones: London and the US are 11–19 hours behind Sydney. 'Posted 1 day ago' can mean a different date, so record the date LinkedIn shows.
- Only read pages. Do NOT click Apply, Easy Apply, Save, Follow or message anyone without asking Ary.
- If LinkedIn shows a CAPTCHA or a sign-in wall, stop and ask Ary to clear it himself.

## Step 4 — Match score (0–100)
Score each role on:
- Skills overlap with his confirmed skills — 35
- Experience-level fit (years asked vs his years) — 20
- Domain fit (B2B SaaS, channel/partner, cybersecurity vendors, AI/automation, payments) — 20
- Role-type match with his targets — 15
- Location/work-mode fit, including work rights — 10
Deduct points for hard requirements he clearly lacks (e.g. SQL required, 5+ years) and name each gap.
For London, New York and the Bay Area: if the ad says 'no sponsorship' or 'must have existing right to work', set the score to 0 and move the role to an 'Excluded' list. If the ad says nothing either way, keep it but flag 'Work rights: unclear' and take off 5 points. Never assume Ary has work rights outside Australia; ask him once per run what his situation is for the UK and US.

Show one table per city, sorted by score: Score | Role | Company | Work mode | Salary | Why it fits (1 line) | Gaps | Work rights | Link.
Group the rows as Strong (80+), Worth a look (65–79) and Stretch (<65), then list Excluded roles with the reason. Then ask which roles to apply for.

## Checks before showing the shortlist
Run every check below and list any role that fails one, with the reason. Don't drop it silently.
1. **Live listing**: the ad is still open (no 'No longer accepting applications') and was posted within the date range.
2. **Duplicates**: merge the same role from the same company across cities or reposts, and keep the most recent one.
3. **Level check**: re-read the title and requirements. Drop roles with Senior/Lead/Manager/Director titles or 5+ years required unless Ary asked for stretch roles.
4. **Recruiter / spam check**: flag agency ads that don't name the client, MLM or commission-only roles, and ads with no company page.
5. **Score sanity**: for every role scoring 80+, quote the 2–3 requirements it matches. If you can't, re-score it.
6. **Salary**: show salary in local currency and add an approximate AUD figure labelled as approximate. Never make up a salary that the ad doesn't list.

## Step 5 — Build the application (per selected role)
Follow the jobs-project flow and conventions:
- Tailor the resume to the job description: action → analysis → outcome bullets, no task-oriented phrasing, no inflated claims, leave out irrelevant hospitality roles unless relevant. Ask per role which optional entries to include (Art of Smart, kitchen, receptionist, vendor list, honours, reference).
- Cover letter: plain paragraphs, no bold sub-headings, name/contact header. Use the structure: something he built/executed → AI/automation use → role fit. The reseller qualification framework and the Claude pricelist workflow are the anchor stories.
- Format: A4 Word (.docx), Arial, centred name + contact line, ruled section headings, no one-page limit (the Huntress format).
- Filenames: AryanSadawarte_Company_Role_Resume.docx and AryanSadawarte_Company_Role_CoverLetter.docx, saved as new separate files for each role.
- Overseas roles: use local spelling (UK English for London, US English for NY/Bay Area). For US roles, use a 1–2 page resume with no photo or date of birth. Use the city's phone format in the contact line only if Ary gives you an overseas number; otherwise keep +61.
- Load the docx skill before building.

## Checks before sending documents
1. **Truth check**: every claim, metric, vendor and date in the resume and cover letter must be in the master resume or the jobs project. If something isn't there, remove it or ask Ary. Never strengthen a claim (e.g. don't call the renewals stint upselling).
2. **Job-ad check**: confirm that the company name, role title and city in the cover letter match the listing, and that no text was carried over from another application.
3. **Keyword check**: list the top 5–8 keywords from the ad and say which ones the resume now covers.
4. **Format check**: open the .docx after building it and confirm A4, Arial, the correct filenames and no leftover placeholder text.
Then send both files with SendUserFile, along with the job link, 2–3 lines on what was tailored, and the results of the checks.

## Step 6 — Submitting
- Give him the files and the listing link to submit himself.
- If he explicitly asks Claude to fill in an Easy Apply form, fill in the fields, then stop and confirm before every submit click. Never enter passwords and never accept terms on his behalf.