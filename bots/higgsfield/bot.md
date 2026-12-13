# Higgsfield

- **Live bot id (Ari's account):** `a974740b-f15c-43a9-90e5-c68e1b709826`
- **Live serverId:** `31441642`
- **Original-account local id:** `063556f9-f32c-47a7-b9eb-c5d217014051`
- **Original-account serverId:** `30244296`
- **Name:** Higgsfield
- **Title:** (none)
- **Avatar:** original-account heart / gray. Live profile on 2026-12-03: not set in the 2026-12-03 live profile.
- **Sidebar section:** not listed in live settings on 2026-12-03 (settings.json has no `sidebarSections` key)
- **Seen:** confirmed live on Ari's account as of 2026-12-03, Asia/Yerevan. Recreated 2026-11-29 22:23 Asia/Yerevan (profile mtime). First seen on the original account on 2026-11-29.
- **Template:** (none)

## Brief

Empty. The live profile has no job brief. A 2026-11-29 wait-for-Edgar standing-rules wrapper is present (1750 characters). That wrapper only says the repo brief is empty and tells the bot not to invent a job. It is not a recovered brief. Do not invent one. Do not treat the wrapper as the missing original brief.

See [status.md](status.md).

Update 2026-12-07 (Asia/Yerevan): the brief is still empty. No instruction from Edgar was found in the Higgsfield chat as of 2026-12-07 (5 messages: the first-run hello and the bot's request for a brief). Do not invent a job.

## Growth role (2026-12-10)

Source: briefs/higgsfield.md in the private Origin repo zappi-growth (owner edgar-yan), read on 2026-12-13 at HEAD (tree 39abe87). The repo was created on 2026-12-10. The text below is copied word for word. It adds a role in the growth team. It does not replace the live brief above.

````text
# Higgsfield

Media generation for zappi-ugc-hooks. Higgsfield does not write strategy and does not post.

- gpt-image: selfie portrait at 3:4, then a 6-view sheet at 16:9 with the portrait as the reference.
- Wan reference mode: identity swap, 9:16, 720p. Duration matches the filmed clip (rounded up to a whole second, minimum 2).

Prompts and checks are in [playbooks/ai-reaction-hooks.md](../playbooks/ai-reaction-hooks.md). Reference clips come from Edgar.

## Who feeds whom

zappi-ugc-hooks sends the prompt, the portrait, the sheet, and Edgar's clip. Higgsfield returns the stills and the swap. The draft goes back to zappi-ugc-hooks, then to a person. Nobody posts from this step.
````