---
name: "update-job-tracker"
description: "Use when Ary asks to update his job tracker: reads his LinkedIn Applied jobs in Chrome and refreshes his Excel job tracker."
---

# Update job tracker

Refresh Ary's job application tracker from his LinkedIn "Applied" list without losing anything he has typed into the sheet himself.

## Where things live
- Tracker file: `<your tracker folder>\job_tracker.xlsx` (on his computer; reach it through the remote-devices folder tools). If that folder is not connected, request access to it.
- Source: LinkedIn Job tracker, Applied stage: https://www.linkedin.com/jobs-tracker/?stage=applied
- Browser: Claude in Chrome (his real Chrome, already signed in to LinkedIn). If the extension is not connected, tell him to open Chrome with the Claude extension signed in to this account, and stop. Never sign in for him.

## Sheet format (keep exactly)
Sheet1, header row: `job title | company | date applied  | url | outcome  | notes` (note the trailing spaces in "date applied " and "outcome "). Calibri font, date format `d-mmm`, url cells are clickable hyperlinks, header row frozen, and an italic grey source line two rows below the last job.

## Steps
1. Stage the current tracker from the folder and read every row. Key each row by its LinkedIn job ID (the number in `/jobs/view/<id>/`); rows with no LinkedIn URL are manual entries.
2. In Chrome: get tab context, open a new tab at the Applied URL, wait about 3 seconds for the list to render (get_page_text can come back empty before it does).
3. Extract each job with JavaScript: for every `a[href*="/jobs/view/"]`, take the job ID, title, company, location and the "Applied Nd ago" text from the row. The list is paginated (10 per page): click through every page button until all pages are read. Compare your count with LinkedIn's "Applied · N" counter and report any gap (LinkedIn sometimes counts removed listings it no longer shows).
4. Also check the Interview stage (`?stage=interview`) and any "Did you hear back?" answers; a job in Interview gets outcome "Interview".
5. Merge:
   - New job ID → add a row. Date applied = today (Sydney time) minus N days from "Applied Nd ago"; notes = `<location>. LinkedIn: 'Applied Nd ago' as of <today>`.
   - Existing job ID → never overwrite Ary's own `outcome` or `notes` text; only fill outcome if it is blank and LinkedIn now shows a status.
   - Manual rows (no LinkedIn URL) → keep untouched.
   - A job that disappeared from LinkedIn → keep the row, append "no longer listed on LinkedIn as of <date>" to notes.
6. Sort rows by date applied, newest first. Update the source line with today's date.
7. Write the file and commit it back to the same path, passing the staged mtime as expectedMtimeMs. If the commit is rejected because the file changed (e.g. he has it open or edited it), re-stage, re-merge, and retry once; if it still fails, tell him to close the file in Excel.
8. Close the Chrome tab you opened.

## Reply
One short summary: how many jobs total, which are new since last time, any outcome changes, and any count mismatch with LinkedIn. Then show the full list as a table (title, company, location, date applied, outcome).