# Instructions for coding agents

You are integrating the SchedJoules Calendar API into an app.

1. Read `llms-full.txt` in this repository: it is the whole API description in one file. Start with the Integration Guide section, then the Android or iOS section, then the UI section that fits the app:
   - **The app already shows calendars or events** (a calendar, agenda or planner app): follow Embedding the Catalogue, pattern 3 "A source among sources", even when you were asked for a "calendar store". Build the Browse and Calendar screens from A Basic UI and open them from the app's existing "add calendar" entry. Do not build A Basic UI's My calendars or Settings screens: subscribed calendars appear in the app's own calendar list, and country and language go in the app's own settings.
   - **The app has no calendar views of its own**, or you were asked for a standalone catalogue: build all four screens of A Basic UI.
   - **Only one kind of content is wanted** (public holidays, one sport): Embedding the Catalogue, pattern 1 or 2.
   If none of these clearly applies, ask the person you work for before building screens.
2. Do not use the SchedJoules SDKs or the Swift client library. They are deprecated. Call the REST API directly.
3. Use `examples/` as test fixtures: real API responses and feeds, including the placeholder feeds.
4. The rules that break integrations most often:
   - Every API request sends `Authorization: Token token="<key>"`. Parse responses leniently: new fields appear without notice.
   - Feed URL = the calendar item's `url` + `&u=<random id of 20+ characters, stable per user>`. Never remove or rebuild other parameters. Never fetch a URL that still contains `{placeholders}`.
   - On a key from schedjoules.com/api-key (the account route), register each user once with `POST /accounts/{u}/licenses` before their feeds return events; until then every feed answers the `expired_subscription` placeholder. See Integration Guide, step 4. The public test key does not need it.
   - Accept a feed body only if it starts with `BEGIN:VCALENDAR` and ends with `END:VCALENDAR`.
   - Feeds answer access problems with `200` and a placeholder event. Recognise them by `UID` (`no_access@`, `expired_subscription@`, `expired_<lang>@`, `empty_<id>@schedjoules.com`), never show them as events, and never copy a placeholder feed's `X-WR-CALNAME` over the calendar's name.
   - Sync by `UID`; delete events only based on a complete feed; refresh with `If-None-Match`.
   - Never log feed URLs.
   - Sync into the device calendar from the iCalendar feed: JSCalendar can sync too, but most calendar clients read only iCalendar. For your own event list screen, use the JSCalendar list; for an event detail screen, fetch that event as JSCalendar (Calendars section) rather than parsing `DESCRIPTION` text, and fall back to `DESCRIPTION` on any non-200.
   - Do not build on jCal (`.json`) or xCal (`.xml`). They still work but are not recommended: use JSCalendar for JSON and iCalendar for syncing.
   - Show "Calendars by SchedJoules" on every screen where users browse, search or pick calendars (README, Attribution). It is required.
5. The public test key returns the real catalogue, and every calendar URL serves that calendar's real events, limited to the next 5 (in every format: iCalendar, the JSCalendar list, jCal, xCal; a JSCalendar event outside those 5 answers `404`). So with the test key a calendar never shows more than 5 events. That is expected, not a parsing or sync bug. Test the other feed states with `examples/feeds/`. Your own key comes from https://www.schedjoules.com/api-key (the person accepts the terms and confirms their email; the key is shown once). It is a 30-day trial with the same 5-event limit; production is arranged by replying to the key mail (README, Licensing).
6. Check your screens against the UI checklist at the end of A Basic UI before you report the work as done.
