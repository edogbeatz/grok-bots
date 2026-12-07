# Routines: founder-move-scout

Recovered from the bot's routine tool calls (UpdateRoutine create/update/get/pause) in its chat history. Times are Asia/Yerevan. Recreate each with UpdateRoutine `action: create` from inside the new bot.

## weekly-founder-move-digest

- **Folder/id:** `monday-founder-move-digest`
- **State:** enabled (as last seen)
- **Last workspace log:** 2026-12-07 weekly re-check. Canada Start-up Visa still paused; UAE Golden Visa page unchanged. Prompt and schedule unchanged.
- **Schedule (cron):** `0 10 * * 1`
- **Timing:** flexible
- **Server summary:** Every Monday around 10:00 AM Asia/Yerevan (may run up to 15 min early or 15 min late), next run 11/16/2026, 9:46:00 AM GMT+4.

**Saved prompt:**

````text
weekly check of uae and canada founder routes and investors for edgar's startups caretrace and zappi, where every route has to cover edgar, his wife and their newborn. re-check the routes, investors and deadlines in /workspace/founder-move/tracker.md against their official sources, and look for new openings, rule or fee changes, paused or closed streams, and deadlines or cohort dates in the next 30 days. update the tracker and add a dated entry to /workspace/founder-move/log.md. never invent fees, processing times, cheque sizes or deadlines; mark anything unconfirmed as UNVERIFIED and anything older than 12 months as stale. never apply, submit, contact anyone or pay.

send the result to edgar in this chat: only what changed since last week, ranked by fit, each item with why it fits (zappi, caretrace or both), family coverage, next action and a dated source link. casual, short, lowercase. if nothing changed, send nothing.
````
