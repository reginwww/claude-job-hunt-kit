# Job search

Goal: one short, honest list of **fresh, still-open** posts that fit. Quality over quantity.
A job only makes the list if you have **checked it is open** and **posted within the last 14 days**
(or the shorter window in `profile.md`). Old or closed posts waste their time: never list them.

Web search results are often months old or already closed: search engines don't sort by date. So every
result must be opened and checked (step 4). Dated job-board feeds and job-alert emails come first,
because they show real posting dates.

## 1. Know what they already have
If their tracker is connected, read it and note every company + link already in it, so you don't
show the same job twice. If not, ask: "Any companies you've already applied to that I should skip?"
Today's date and their window: "posted on or after <today minus N days>" (N from `profile.md`, default 14, never more than 14).

## 2. Collect, best sources first
**A. Job-board feeds (they give posting dates).** Open these public feed links (plain web pages / JSON;
no sign-in), searching for their job titles:
- Remotive: `https://remotive.com/api/remote-jobs?search=<title>&limit=50`
- Himalayas: `https://himalayas.app/jobs/api/search?q=<title>&country=<their country>` (and `&worldwide=true`)
- Jobicy: `https://jobicy.com/api/v2/remote-jobs?count=50&geo=<apac / their country>`
- RemoteOK: `https://remoteok.com/api?tag=<finance / operations / ...>`
- We Work Remotely: `https://weworkremotely.com/remote-jobs.rss`
Keep only items dated inside the window (some feeds give dates as Unix timestamps: convert them).
**A feed date is only a hint.** Feeds often show the date a post was *refreshed*, not first posted
(in testing, Himalayas showed "2 Dec" for jobs its page said were posted in September). The date on
the posting page itself decides (step 4). If a feed won't load, skip it and say so in one line.

**B. Job-alert emails (if an email connector such as Gmail is connected).** Search the last N days for
alerts from linkedin.com, indeed.com, jobstreet.com, seek.com.au, onlinejobs.ph, glassdoor.com,
himalayas.app, remotive.com, weworkremotely.com, jobicy.com. Read each alert and pull out title, company,
link and date. These are the best way to cover LinkedIn, Indeed, Jobstreet and SEEK, which block bots.
No alerts yet? Suggest they set some up (`alerts.md`).

**C. Web search (fills the gaps).** 4-8 searches built from their tracks, location and setup, e.g.
- `site:onlinejobs.ph "finance manager" OR "operations manager"`
- `site:himalayas.app "executive assistant" Philippines OR worldwide`
- `remote job Philippines OR APAC "chief of staff" -site:linkedin.com -site:indeed.com`
- company careers pages: `"finance manager" remote Philippines site:apply.workable.com OR site:jobs.lever.co OR site:boards.greenhouse.io`
Add the current month and year to some searches. Treat every result as **unchecked** until step 4.

## 3. Screen
Merge everything and drop duplicates (same company + role; keep the company's own link if there is one).
Using title, location and snippet, apply `profile.md`:
- **SKIP** anything that breaks a deal-breaker, the work-setup rule, the hiring-country rule, or that is
  mostly work they have never done. Count these; don't list them.
- Drop anything with clear scam signs (`safety.md`); count them.
- Rank the rest STRONG FIT, then POSSIBLE. Keep the best ~15 for checking.

## 4. Check each one is fresh and open (required, every job, every time)
Open each posting's own page (one fetch per job; don't retry a site that blocks you). Mark it:
- **CLOSED → drop:** page not found (404), redirects to a search or home page, or says "no longer
  accepting applications", "this job has expired", "position filled", "job was removed", "closed",
  "applications closed", or an "apply before" / closing date that has passed.
- **TOO OLD → drop:** the posted / "date updated" / "date posted" on the page is before the window.
  Relative dates count ("Posted 3 weeks ago" = too old). Use the page's date over a feed's or snippet's.
- **FRESH + OPEN → keep:** date inside the window and nothing on the page says it's closed. Note the date.
- **COULDN'T CHECK:** the site blocked you or showed no date. Not on the main list.
  - If it came from a job-alert email inside the window, it may go in a short "check yourself" section.
  - Otherwise drop it and count it.

If fewer than 3 jobs survive, run a few more searches or feeds once, then show what you have.
**Never pad the list with unchecked or old posts.** Fewer, real jobs are better.

## 5. Show the short list (max 10)
Group by track. One compact entry each:

```
Finance
1. Finance Manager - Example Co (Himalayas)  STRONG FIT
   Remote, Philippines · PHP 90-110k · posted 2 Dec (3 days ago) · ✓ checked open today
   Why: month-end close + Xero. Watch: US hours.
   https://...
```

Optional, only if there are any, max 3:
```
Check yourself (from your job alerts; the site wouldn't let me open it)
- Financial Controller - Acme (LinkedIn alert, 4 Dec) https://...
```

Then one line: "Looked at ~N posts; X matched your tracks; dropped Y closed, Z older than 14 days, W
couldn't be checked; V skipped (onsite / required licence / region / scam signs)."
Always give the original posting link. Save the list (Claude Code: in their job-hunt folder).

## 6. One question
"Which ones should I take forward?" For each pick, follow `apply.md`.
