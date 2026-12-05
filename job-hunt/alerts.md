# Set up job alerts and connect email

For when they say "set up job alerts", "connect my email", or when `search.md` finds no alert emails.
Job-alert emails are the freshest source and the only reliable way to cover sites that block Claude
(LinkedIn, Indeed, Jobstreet, SEEK). Claude only **reads** these emails: it never sends, deletes or
archives anything.

## 1. Connect email (once)
- **claude.ai / Claude app:** Settings → Connectors → **Gmail** → Connect, and sign in.
- **Claude Code:** connectors added in claude.ai are usually available in Claude Code under the same
  account; check with `/mcp`. If Gmail isn't there, they can still paste alert emails into the chat.
- Outlook / other email: connect it if their Claude has a connector for it; otherwise paste.

## 2. Turn on alerts on each job site
Walk them through it for the sites that matter for where they live. For each of their track job titles:
- **LinkedIn:** search the title → filters: Remote (and/or their city), Date posted: past week → turn on
  **Set alert**, frequency daily, notifications by email.
- **Indeed:** search title + location (or "remote") → **Get new jobs for this search by email**.
- **Jobstreet / SEEK:** search → **Save search** → email alerts on.
- **OnlineJobs.ph, Himalayas, Remotive, We Work Remotely:** sign up for their job alert / newsletter
  emails for the category.
Tip: one alert per job title works better than one alert with many titles.

## 3. Optional: a Gmail label
Suggest a Gmail filter that labels these emails "Job alerts" and skips the inbox, so their inbox stays
calm and Claude can find them easily (they create the filter themselves).

## 4. Done
Tell them: "From now on, 'job search' and 'job week' will read your alerts from the last 14 days, check
each job is still open, and only show you fresh ones."
