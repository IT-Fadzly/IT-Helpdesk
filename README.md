# IT Helpdesk

A single-page IT ticket system: log tickets, set P1–P4 priority with SLA clocks, assign them, move them through New → In progress → Waiting on requester → Resolved → Closed, and keep a full activity history.

## Logging a ticket

Open the page link, signed in to claude.ai, click **New ticket**, fill in the summary (required), category, priority, asset tag, location and description, then **Create ticket**. Requester defaults to the person logging it; IT staff can pick someone else to log a ticket on their behalf (e.g. from a phone call).

## How it runs

`index.html` is the source of the live page published as a Claude artifact. It stores tickets and looks up people through the artifact runtime (`window.claude.use("db")` and `window.claude.use("user")`), so ticket saving only works when the page is opened as that artifact, signed in to claude.ai.

Opened directly in a browser (or from GitHub Pages), the page loads and shows the layout, but displays a notice that tickets can't load, and nothing can be saved. Running it standalone would need a different storage backend.

## Features

- Ticket fields: summary, category, priority, requester, asset tag, location, description
- Priorities and SLA targets: P1 Critical 4h, P2 High 8h, P3 Normal 3d, P4 Low 5d, with countdown and overdue flags
- Queue summary (New, In progress, Waiting, Past SLA, Resolved) that doubles as filters
- Search by ticket number, title, asset tag, location, category or person; filter by status, category, priority, "assigned to me"; sort by SLA due, newest or recently updated
- Assign to me, assign to a colleague, unassign
- Notes, "add note and resolve", and an automatic change log
- Work timer on each ticket: Start, Pause (breaks or switching tasks), Resume and Stop. Total time and time per person are shown on the ticket, and a bar at the top shows the clock you have running. Starting a timer on one ticket pauses your timer on any other. Resolving or closing a ticket stops all its timers. Starting the timer on a New ticket moves it to In progress and assigns it to you if nobody has it.
- Link straight to a ticket with `#IT-YYMMDD-XXX`
- Works on phones; light and dark mode

## Updating

After changing `index.html`, republish it to the same artifact so the live page picks up the change.
