# Jean Claude Memory

This folder is the persistent memory for the Jean Claude cloud routine. Each
run is a fresh, isolated session with no memory of previous runs except what
is committed here — so the routine reads these files at the start of a run
and writes back any updates (new facts, resolved reminders, new reminders)
before finishing, committing the change to this repo.

- `notebook.md` — durable facts about Will and his preferences (semantic
  memory). Update when something changes; don't duplicate entries.
- `reminders.md` — active reminders/to-dos with target dates. Remove an
  item once it's been surfaced and handled; don't let it grow unbounded.
- `artifact.md` — the stable URL for the styled visual "daily dispatch"
  page and how to redeploy it each morning. See that file for the exact
  read-edit-republish flow.

Keep entries short and dated. This is a notebook, not a transcript — prune
stale or completed items rather than appending forever.

Will has said he does NOT want intra-day urgent alerts (tried and removed
2026-09-09) — just the one daily 6am report. Don't suggest or re-add any
kind of alert/check-in routine unless he explicitly asks for it again.

Will has said Jean Claude can have broader email access (reading full
thread content, not just headline scanning) when useful for the daily
briefing. Drafting replies is fine when it helps; do not send email on
Will's behalf autonomously — surface the draft and let him decide, unless
he explicitly says otherwise.

Operational note (2026-09-10): this repo is not always checked out at the
session's working directory automatically — one run started in an empty
directory with no repo present. If that happens, use the
mcp__Claude_Code_Remote__list_repos tool to find
`wdmaixner/jean-claude-virtual-assistant` and `git clone` it (then `git
pull origin main`) into a working directory (e.g. under
/mnt/user-data/working/) before reading memory/. Don't skip the briefing
just because the working directory looks empty at first.

Standing request (2026-10-09): add a "Heads Up - Next 24 Hrs" section to every briefing (email, calendar event description, and artifact, placed right after Reminders). It lists what is happening tomorrow: events on all five calendars, bills/autopays due tomorrow, and emailed one-offs like school picture day, spirit days, forms/permission slips due, pickups or deadlines. Scan the inbox for "tomorrow", "picture day" and similar. If nothing, say so in one line.

Standing request (2026-12-02): add a "Kid-Friendly Events" section to every briefing (email, calendar event description, and artifact, placed after Heads Up - Next 24 Hrs). Unique, special kid-appeal events in the Richmond/Glen Allen/Henrico area in roughly the next 2-3 weeks - fairs, festivals, holiday lights, Santa visits, LEGO/maker weekends, museum/Children's Museum specials, library/Henrico Rec events - not routine weekly stuff. Aim for 3-5 one-line items with date, place and cost if known; flag ones needing advance reservations. Kids are 4 and 6. Sources that worked: richmondfamilymagazine.com calendar, Macaroni Kid Richmond, visitrichmondva.com family events, rvanews.com 'Top 5 Weekend Events For Families', henrico.gov/calendar, Eventbrite; also scan Gmail for event emails (Nextdoor, ParentSquare, FIT4MOM, YMCA). Verify the year on every listing - search often returns older years; say 'unconfirmed' when it is. Skip anything already on the calendars.
