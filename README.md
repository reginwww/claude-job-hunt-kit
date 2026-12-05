# Claude Job Hunt Kit

A Claude **skill** that works like a personal job-hunt assistant. You give it your resume and what you
want once, then you can just say:

- **"job search"** → it finds fresh posts that fit you and shows a short list
- **paste a job link** → it checks your fit honestly, then writes a tailored resume and cover letter
- **"I applied to Example Co"** → it updates your job tracker
- **"prep me for my interview with Example Co"** → a one-page prep sheet (likely questions, answers
  from your real experience, gaps, questions to ask, company brief, checklist) plus a mock interview
- **"review my resume"** → scores it like a recruiter, turns duties into quantified achievements
  (it asks you for the numbers, it never makes them up) and removes anything that sounds AI-written
- Every job it shows is **checked to be still open and posted in the last 14 days** (or 7, your choice)
- **"set up job alerts"** → connects your email and sets up LinkedIn / Indeed / Jobstreet alerts so
  searches catch the newest jobs
- **"job week"** → a weekly session: replies, tracker updates, this week's picks and a one-screen plan
- **"is this legit?"** → checks a job or message for scam signs (every job gets this check anyway)
- **paste a recruiter message** → drafts a reply in your voice for you to send
- **"I got an offer"** → take-home pay (employee vs contractor), contract risks, a counter-offer draft
- **"fix my LinkedIn"** → new headline, About and experience from your real results
- **"how am I doing?"** → progress dashboard, skill gaps to learn, and "why am I not getting replies?"
- **"refresh my resume"** → adds your new job, skills or certificates and makes a new master resume

It **never invents** experience, and it **never applies or sends anything** for you. You stay in control.

---

## What's a skill?

A skill is a folder of instructions Claude reads when it needs them. Think of it as a training
manual you hand to an assistant: "here's who I am, here's how I want you to search, here's how to write
my resume". You set it up once and it follows the same steps every time.

```
job-hunt/
├── SKILL.md     ← the "front page": what the skill does and its rules
├── profile.md   ← YOU fill this in: your resume, roles, pay, deal-breakers
├── search.md    ← how to search for jobs
├── apply.md     ← how to check fit + write resume and cover letter
├── applied.md   ← how to update your tracker
├── review.md    ← resume review: numbers, achievements, sounds human
├── alerts.md    ← connect email + set up job alerts
├── week.md      ← the weekly session
├── safety.md    ← scam and red-flag check
├── replies.md   ← replies to recruiters and employers
├── offer.md     ← offer check and salary negotiation
├── linkedin.md  ← LinkedIn makeover
├── progress.md  ← dashboard, skill gaps, "why no replies?"
├── update.md    ← how to get the latest version (keeps your profile)
├── interview.md ← interview prep page + mock interview
└── refresh.md   ← how to update your master resume
```

The only file you need to change is **`profile.md`**.

---

## Quick install

**Using Claude Code** (the desktop app's Code tab, VS Code, or terminal)? Just paste this to Claude:

> Install the job-hunt skill from https://github.com/reginwww/claude-job-hunt-kit into my `~/.claude/skills/job-hunt` folder, then interview me to fill in `profile.md`.

**Using claude.ai** (website or app)? Claude can't install skills into your account by itself, so you
upload it once:
1. Download the ready-made zip: **[job-hunt.zip](https://github.com/reginwww/claude-job-hunt-kit/releases/latest/download/job-hunt.zip)**
2. Go to **Settings → Capabilities**, turn on **Code execution and file creation**, then under
   **Skills** click **Upload skill** and choose `job-hunt.zip`
3. New chat → type **`job search`**. Claude interviews you and gives you your finished `profile.md`.
4. To make Claude remember it: unzip, replace `profile.md` with yours, zip the `job-hunt` folder again
   and re-upload (Steps 3-4 below).

## Full setup, step by step (about 20 minutes)

### What you need
- A Claude account at [claude.ai](https://claude.ai) (a paid plan works best; skills and file creation
  need **Code execution** turned on)
- Your current resume (Word, PDF or plain text)
- Optional: a Google account, for the job tracker

### Step 1: Download this kit
On this GitHub page click the green **Code** button → **Download ZIP**, then unzip it.

### Step 2: Fill in your profile
Open `job-hunt/profile.md` in any text editor (TextEdit on Mac, Notepad on Windows) and replace every
`[FILL IN]`. Paste your full resume where it says so. Save.

> Don't want to type it? Skip this step. After Step 4, say **"job search"** and Claude will interview
> you and give you a finished profile. Paste that into `profile.md`, then redo Step 3 and 4.

### Step 3: Zip the skill folder
Zip **only the `job-hunt` folder** (not the whole kit):
- Mac: right-click `job-hunt` → **Compress "job-hunt"**
- Windows: right-click `job-hunt` → **Send to → Compressed (zipped) folder**

### Step 4: Upload it to Claude
1. In claude.ai, open **Settings → Capabilities**
2. Make sure **Code execution and file creation** is on
3. Under **Skills**, click **Upload skill** and choose `job-hunt.zip`
4. Make sure the skill's switch is **on**

### Step 5: Set up your tracker (optional but recommended)
1. In Google Sheets, create a new sheet and use **File → Import** to upload `tracker-template.csv`
   from this kit
2. In claude.ai **Settings → Connectors**, connect **Google Drive**
3. Paste the sheet's link into the "My tracker" section of `profile.md` (then re-zip and re-upload)

### Step 5b: Connect your email (recommended)
In claude.ai **Settings → Connectors**, connect **Gmail**. Claude only reads it (job alerts, replies,
offers); it never sends or deletes. Then say **"set up job alerts"** and Claude walks you through turning
on alerts in LinkedIn, Indeed, Jobstreet and others.

No Google? Pick "just show me the row" in `profile.md` and copy rows into any spreadsheet yourself.

### Step 6: Try it
Start a new chat and type: **`job search`**

---

## Everyday use

| You type | What happens |
|---|---|
| `job search` | Short list of up to 10 fresh jobs, each marked STRONG FIT or POSSIBLE, with links |
| a job link (or paste the job description) | Honest fit check. If it's worth it: tailored resume + cover letter files |
| a job link + its screening questions | Also drafts answers in your voice |
| `I applied to Example Co` | Marks it Applied in your tracker with a check-back date |
| `I got an interview with Example Co on Thursday` | Researches the company, asks for your real stories, builds a one-page prep sheet with tick-box checklist |
| `mock interview` | Claude plays the interviewer, one question at a time, with feedback after each answer |
| `review my resume` | Recruiter-style scorecard, top 3 fixes, before/after bullets with your numbers, AI-sounding words removed |
| `set up job alerts` | Connects email and turns on job-site alerts, step by step |
| `job week` | Weekly session: replies, tracker updates, pick 3-5 jobs, one-screen plan |
| `is this legit?` + a job or message | Scam and red-flag check with safe next steps |
| a recruiter message | Reply draft in your voice (you send it) |
| `I got an offer` + the offer | Take-home pay, contract risks, whether to negotiate, counter-offer draft |
| `fix my LinkedIn` | Headline options, About, experience bullets, skills |
| `how am I doing?` | Dashboard, top skill gaps with courses, and what to change if replies are low |
| `refresh my resume` | Adds what's new (job, skills, certificates) and makes a fresh master resume |
| `update my profile` | Helps you change pay, roles, deal-breakers, new skills |

**Always read the resume before you send it.** Claude is good, not perfect.

---

## Getting updates
Updates are **not automatic**. When there's a new version:

- **Claude Code:** type **`update my job-hunt skill`**. Claude backs up your profile, gets the latest
  files, keeps your `profile.md`, and tells you what's new. Then start a new session.
  (Installed before version 1.3.0? Your copy doesn't know this command yet. Paste this once instead:
  *"Update my job-hunt skill from https://github.com/reginwww/claude-job-hunt-kit. Replace every file in
  ~/.claude/skills/job-hunt except profile.md, then show me what's new."*)
- **claude.ai:** save your `profile.md`, download the new
  [job-hunt.zip](https://github.com/reginwww/claude-job-hunt-kit/releases/latest/download/job-hunt.zip),
  put your `profile.md` into it, re-zip and re-upload.

See what changed in [job-hunt/CHANGELOG.md](job-hunt/CHANGELOG.md).

## Changing it later
Edit `profile.md` (new skill, new pay range, new deal-breaker), zip the `job-hunt` folder again and
upload it to replace the old one. Want different search sites for your country? Edit `search.md`.

## Using Claude Code instead (for the techy)
Copy the `job-hunt` folder to `~/.claude/skills/job-hunt/`. Claude Code can then edit `profile.md`
for you directly, and save resumes straight to a folder on your computer.

---

## Privacy
- Your `profile.md` has your personal details. **Don't post your filled-in copy publicly**
  (don't commit it back to a public GitHub repo).
- The skill only reads public job pages and never signs in to job sites for you.

## Licence
**Free to use and share, not for sale.** This kit is licensed under
[CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/): you can use it, share it and change
it for yourself, as long as you credit the original (this page). You may not sell it, charge for it,
or use it in a paid product or service. See [LICENSE](LICENSE).
