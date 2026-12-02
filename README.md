<p align="center">
  <img src="./assets/atrium.svg" alt="Atrium" width="96">
</p>

<h1 align="center">Atrium</h1>

<p align="center">
  <strong>An open-source workplace suite for Aether: the files, planning, calendar, chat, knowledge and intranet tools a team uses every day.</strong><br>
  15 plugins on the Aether platform. Not every product of the big suites can be rebuilt; the docs say which can, and in what order.
</p>

---

## Why teams choose it

| | |
|---|---|
| **One place to start** | `atrium` is the home page and the entry on the Apps launcher. It links to every module. |
| **Bring your own servers** | Video meetings use a Jitsi Meet server, online editing uses an office editor such as Collabora Online, and personal mail uses a JMAP or IMAP server. An administrator switches on the matching bridge. |
| **Linked to HR** | `atrium_hr_link` keeps a chat channel per department and the directory profiles in step with the HRMS workspace. |
| **Open to outsiders** | Visitors can book time on a public page. |
| **Tested end to end** | Every built module has `docs/design.md` and an end-to-end script in `tests/`. |
| **Modular** | Install only the modules you need. |

## What it covers

**Files and knowledge**
Files and folders with sharing, versions, a trash and online editing of office files. Wiki spaces of linked Markdown pages with history, comments and search.

**Planning and time**
Plans with boards, tasks, assignment, due dates, checklists, repeating tasks and reminders. Shared calendars with repeating events, invitations, availability and iCalendar files. Bookable meeting types with weekly hours and free slots.

**Talking**
Teams, channels, group and direct chats, threads, unread tracking and presence, live over the WebSocket. Video meetings you start at once or plan. Shared inboxes where mail to a company address becomes a conversation a team answers together, and your own mailbox with attachments.

**People and intranet**
A directory with profiles and an org chart. Company news with pinned posts, comments, likes and read counts. Start pages for teams, departments and the organisation. Surveys and sign-up sheets.

## The plugins (15)

| Plugin | What it does |
|---|---|
| [`atrium`](./atrium) | The home page: one place to reach chat, files, planning, calendar and knowledge |
| [`atrium_drive`](./atrium_drive) | Files and folders with sharing, versions and a trash; online editing |
| [`atrium_planner`](./atrium_planner) | Plans, boards, tasks, checklists, repeating tasks, reminders |
| [`atrium_people`](./atrium_people) | Directory of people with profiles and an org chart |
| [`atrium_hr_link`](./atrium_hr_link) | Keeps Atrium in step with HR: a channel per department, directory profiles |
| [`atrium_calendar`](./atrium_calendar) | Shared calendars, repeating events, invitations, availability, iCalendar |
| [`atrium_booking`](./atrium_booking) | Meeting types, weekly hours and free slots others can book |
| [`atrium_chat`](./atrium_chat) | Teams, channels, direct and group chats, threads, presence |
| [`atrium_wiki`](./atrium_wiki) | Spaces of linked Markdown pages with history and search |
| [`atrium_news`](./atrium_news) | Company news with pinned posts, comments, likes and read counts |
| [`atrium_forms`](./atrium_forms) | Surveys and sign-up sheets with results and a CSV file |
| [`atrium_sites`](./atrium_sites) | Start pages for teams, departments and the organisation |
| [`atrium_mail`](./atrium_mail) | Shared inboxes that a team answers together |
| [`atrium_mailbox`](./atrium_mailbox) | Your own mail, from your account on the organisation's mail server |
| [`atrium_meet`](./atrium_meet) | Video meetings: start at once or plan, invite, join with one button |

## Getting started

Members are declared in [`workspace.toml`](./workspace.toml). Three modules need servers the organisation runs: a Jitsi Meet server (`atrium_meet`), an office editor such as Collabora Online (`atrium_drive`) and a JMAP or IMAP mail server (`atrium_mailbox`). See `aether/docs/bridges.md`. A personal mailbox works on a JMAP server, or on a plain IMAP server with SMTP for sending.

To run the tests, build the binary (`cargo build -p aether` in the aether repository), have SurrealDB running, then follow [`tests/README.md`](./tests/README.md).

## Documentation

- **Design and roadmap:** [`docs/`](./docs): [roadmap](./docs/roadmap.md), [platform gaps](./docs/platform_gaps.md) and the [HRMS integration](./docs/hrms_integration.md).
- **Per plugin:** each plugin keeps its design in `<plugin>/docs/design.md`.
- **Tests:** [`tests/README.md`](./tests/README.md) explains setup and the end-to-end scripts.
- **Changes:** see [`CHANGELOG.md`](./CHANGELOG.md).

## Status

Version 0.1.0. All modules above are built.
