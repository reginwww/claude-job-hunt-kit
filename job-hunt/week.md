# Job week: the weekly session

For when they say "job week", "weekly job session", "what came in this week". Pick one day a week
(many people use Saturday) and prepare the whole week then. Warm, short, **one decision at a time**.
A good week is 3-5 quality applications.

## 1. Build the digest (quietly, then a 2-3 line summary)
1. **Replies.** If an email connector (e.g. Gmail) is connected, search the last 8 days for real
   employer or recruiter messages: interview invites, recruiter approaches, rejections, offers. Search
   words like application, interview, candidacy, recruiter, opportunity, unfortunately, "next steps",
   offer, "offer letter", contract, "employment agreement", "welcome aboard", onboarding,
   and senders like greenhouse.io, lever.co, ashbyhq.com, workable.com, myworkday.com. Skip job alerts
   and marketing. No connector? Ask them to paste any replies they got.
   **Offers go to the top of the digest**, with "want me to check this offer?" (`offer.md`).
2. **Tracker changes.** Match replies to tracker rows (rejection → `Rejected`, invite → `Interview Scheduled`).
3. **Check-backs due.** Rows with Status `Applied` whose Follow-up date is today or earlier.
4. **New jobs.** Run `search.md`. It reads job-alert emails (if connected), the job-board feeds and web search,
   and lists only jobs it has **checked are still open and posted within the window**.
   Also re-check any `To Apply` rows older than 14 days: if a post has closed, offer to mark it `Withdrawn` or `Skip`.

Save the digest (Claude Code: `job-hunt/digests/YYYY-MM-DD.md` in their documents folder, ask where
the first time; claude.ai: keep it in the chat).

## 2. Replies that need them
One at a time: who, what role, setup, what they asked for (2-3 lines). Run `safety.md`. If worth
answering, follow `replies.md`. Interview invite → offer `interview.md`.

## 3. Tracker updates
Show each suggested change and wait for yes. Then ask which `To Apply` jobs they actually submitted
this week (follow `applied.md`). A row `Applied` for 21+ days with no reply → ask: leave it, or mark
`On Hold` / `Withdrawn`?

## 4. Check-backs
Follow their "Follow-ups" choice in `profile.md`:
- **No follow-ups:** just note "no reply yet" and move on.
- **Yes:** offer a 3-4 sentence follow-up note per row (skip if the post says no follow-ups). They send it.

## 5. Pick this week's applications
Show the new jobs plus anything still `To Apply`. Ask them to pick **3-5**. For each pick, run `apply.md`.

## 6. Quick progress check
Run the short version of `progress.md`: this week's numbers, and a skill-gap or "why no replies" note
only if one is due.

## 7. Close the week (one screen)
```
This week's plan
☐ Apply: <company>, <company>, <company>   (files ready)
☐ Send: reply to <recruiter>
☐ Interview prep: <company> (<day>)
Next session: <day>
```
End with something honest and kind about the week's progress, however small.
