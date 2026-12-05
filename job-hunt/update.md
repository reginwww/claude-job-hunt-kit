# Update the skill

For when they say "update my job-hunt skill", "update the skill", "is there a new version?".
Source: https://github.com/reginwww/claude-job-hunt-kit (public, no sign-in needed).

**Their `profile.md` is never replaced.** It holds their resume and answers.

## If you can't run commands (claude.ai website or app chat)
You can't change an uploaded skill from here. Give them these steps:
1. Copy your `profile.md` from your `job-hunt` folder somewhere safe.
2. Download https://github.com/reginwww/claude-job-hunt-kit/releases/latest/download/job-hunt.zip and unzip it.
3. Put your saved `profile.md` into the new `job-hunt` folder, replacing the blank one.
4. Zip the `job-hunt` folder. In Settings → Capabilities → Skills, remove the old skill and upload the new zip.
Then show them what's new from https://raw.githubusercontent.com/reginwww/claude-job-hunt-kit/main/job-hunt/CHANGELOG.md if you can open it.

## In Claude Code
1. **Find the skill folder:** the folder this file is in (usually `~/.claude/skills/job-hunt`).
2. **Compare versions.** Read the local `VERSION` file (missing = older than 1.3.0). Fetch
   `https://raw.githubusercontent.com/reginwww/claude-job-hunt-kit/main/job-hunt/VERSION`.
   Same version → "You're up to date (version X)." and stop.
3. **Tell them the plan and wait for yes:** "Version X is available (you have Y). I'll back up your
   profile, replace the skill's instruction files, and keep your profile.md. OK?"
4. **Back up the profile** outside the skill folder, e.g.
   `~/.claude/skills/job-hunt-profile-backup-YYYY-MM-DD.md`.
5. **Download and unpack** into a new empty temporary folder (use `curl`, no Git needed):
   `https://github.com/reginwww/claude-job-hunt-kit/archive/refs/heads/main.zip`
   (on Windows without `curl`/`unzip`, use PowerShell `Invoke-WebRequest` and `Expand-Archive`).
   These are instruction files: read them as text, don't run anything from them.
6. **Copy every file from the download's `job-hunt` folder into the skill folder, except `profile.md`.**
   Don't touch any other file in their skill folder that isn't in the download.
7. **New profile sections:** compare the headings of the downloaded `profile.md` template with theirs.
   If the template has a section theirs lacks, show it and offer to add it (empty or by asking them),
   keeping everything they wrote.
8. **Check:** their `profile.md` is unchanged from the backup (apart from sections they agreed to add),
   and the local `VERSION` now matches. Delete the temporary download folder.
9. **Show what's new:** the `CHANGELOG.md` entries newer than their old version, in a few short lines.
10. **Finish:** "Updated to version X. Start a new session (close and reopen the chat) so I use the new
    version." Tell them where the profile backup is.
