---
plan_slug: event-tracker
phase: requirements
rig: TrackEvents
rig_root: /Users/djb/repos/TrackEvents
artifact_root: /Users/djb/repos/TrackEvents/plans
status: approved
created_at: 2026-11-27T07:58:11Z
updated_at: 2026-11-28T07:18:00Z
---

# Requirements: Event tracker

## Problem Statement

The owner wants to record events they care about (for example, their weight), each with a type,
a time and a few type-specific values, and to look back over them. Hosting must be free, at
least to start with. Free hosting is the top priority.

## Solution

A small hosted web app for one person with three modes: list events (the main one), add an
event, and define event types. Sign-in is by passkey. The data lives in Cloudflare's database
and the app backs it up to the owner's Box storage.

## User Stories

### 1. Use it without paying for hosting

- HOST-1: The app shall run entirely on free service tiers, with no recurring cost.
- HOST-2: The app shall be reachable over HTTPS at a public URL.
- HOST-3: The app shall run on Cloudflare's free plan and store its data in a Cloudflare D1 database.
- UI-1: The user interface shall be built with Svelte.

### 2. Keep it private to me

- AUTH-1: The app shall require passkey sign-in before showing or changing any data or setting.
- AUTH-2: The app shall not use passwords.
- AUTH-3: The app shall refuse to register a second account.
- AUTH-4: The app shall refuse passkey registration that does not come through a valid enrollment link.
- AUTH-5: A sign-in shall expire after 30 days.
- AUTH-6: The user shall be able to sign out.
- AUTH-7: A command run on the owner's computer, using the owner's Cloudflare login, shall create an enrollment link.
- AUTH-8: An enrollment link shall work only once.
- AUTH-9: An enrollment link shall expire 10 minutes after it is created.
- AUTH-10: Running the command shall remove any existing passkey.
- AUTH-11: Running the command shall end all signed-in sessions.
- AUTH-12: Running the command shall leave event types and events unchanged.
- AUTH-13: A registration attempt that is cancelled or fails shall use up its enrollment link.
- AUTH-14: Creating a new enrollment link shall cancel any earlier unused link.

### 3. Define event types

- TYPE-1: The user shall be able to create an event type by giving it a code (for example `weight`).
- TYPE-2: Event type codes shall be unique.
- TYPE-11: Event type codes that differ only in letter case shall be treated as the same code.
- TYPE-12: In an event type code, a space and an underscore shall be treated as the same character.
- TYPE-13: An event type code may contain spaces.
- TYPE-14: Leading and trailing spaces in an event type code shall be ignored.
- TYPE-19: Leading and trailing underscores in an event type code shall be trimmed.
- TYPE-20: The app shall refuse an event type code made only of spaces and underscores.
- TYPE-3: An event type shall define zero or more values.
- TYPE-4: Each defined value shall have a name.
- TYPE-15: Two values of one event type shall not have the same name.
- TYPE-16: Value names that differ only in letter case shall be treated as the same name.
- TYPE-17: In a value name, a space and an underscore shall be treated as the same character.
- TYPE-18: Leading and trailing spaces and underscores in a value name shall be trimmed.
- TYPE-5: Each defined value shall have a kind, either number or text.
- TYPE-6: A defined value may have a unit.
- TYPE-9: Each defined value shall be either required or optional.
- TYPE-10: A defined value shall be required unless the user marks it optional.
- TYPE-7: The user shall be able to delete an event type that has no events.
- TYPE-8: The app shall refuse to delete an event type that has events.

### 4. Add an event

- ADD-1: The user shall be able to add an event by choosing an event type and filling in the values that type defines.
- ADD-2: A saved event shall record its type, a date, a time and its values.
- ADD-3: The date and time shall default to the current local date and time.
- ADD-4: The user shall be able to change the date and time before saving.
- ADD-5: The form shall show each value's unit, when it has one.
- ADD-6: The form shall not ask the user to enter units.
- ADD-7: A number value shall accept only a number.
- ADD-8: The app shall not save an event while a required value is empty.

### 5. Look back over events

- LIST-1: The event list shall be the first screen after sign-in.
- LIST-2: The list shall show events newest first.
- LIST-3: Each listed event shall show its type code, date, time and values.
- LIST-4: Each listed value shall show its unit, when it has one.
- LIST-5: An event's date and time shall be shown as entered, whatever time zone the viewing device is in.
- LIST-6: With no filter set, the list shall show all events.
- LIST-7: The user shall be able to filter the list to one or more event types.
- LIST-8: The user shall be able to filter the list by a date range that includes both end dates.
- LIST-9: The user shall be able to leave either end of the date range empty.
- LIST-10: With both a type filter and a date range set, the list shall show only events matching both.
- LIST-11: The list shall load more events automatically as the user scrolls (infinite scroll).
- LIST-12: The list shall not split events into separate pages.
- LIST-13: Every event matching the current filters shall be reachable by scrolling.

### 6. Remove a flawed entry

- DEL-1: The user shall be able to delete an event.
- DEL-2: The app shall ask for confirmation before deleting an event.

### 7. Keep my data

- DATA-1: Event types and events shall persist across sign-ins, devices and redeployments.
- DATA-2: The user shall be able to download all event types and events as one file.
- DATA-3: The user shall be able to start a backup to Box from the app.
- DATA-4: The app shall back up to Box automatically once a day when the data has changed since the last successful backup.
- DATA-5: Each backup shall be a separate file that does not overwrite earlier backups.
- DATA-6: A backup file shall be enough to recover all event types and events without Cloudflare.
- DATA-7: The app shall never receive the owner's Box password.
- DATA-10: The user shall be able to connect and reconnect the app to Box from the app.
- DATA-8: The app shall show the date and time of the last successful backup.
- DATA-9: The app shall show a warning when the latest backup attempt failed.
- DATA-11: The app shall show a warning when the daily Box token refresh fails, including on a day with nothing to upload.
- DATA-12: The app shall show a warning when a daily backup run finds Box not connected.
- DATA-13: The failed-refresh and not-connected warnings shall clear as soon as the owner reconnects Box.
- DATA-14: The failed-refresh and not-connected warnings shall clear when a later token refresh or backup succeeds.
- DATA-15: A daily backup run that finds Box not connected shall not count as a failed backup attempt.
- DATA-16: The failed-backup warning shall stay after the owner reconnects Box, until a backup succeeds.

### 8. Start the project the way HomePort is set up

- DOCS-1: The repository shall contain `AGENTS.md`, `README.md` and `docs/ROADMAP.md` adapted from HomePort's files of the same names.
- DOCS-2: Those files shall describe this project's stack, layout and commands.
- DOCS-3: Those files shall contain no content that applies only to HomePort.
- DOCS-4: The repository shall contain HomePort's `product-docs`, `javascript-formatting` and `tech-docs` skills.
- DOCS-5: The copied skills shall contain no content that applies only to HomePort.
- TOOL-1: The project shall use pnpm, strict TypeScript, oxlint, oxfmt and Vitest, as HomePort does.

## Out Of Scope

- Other users, sharing and roles
- Editing an existing event (delete it and add it again)
- Editing an existing event type
- Charts, statistics and reminders
- Importing data from other sources
- A restore feature inside the app
- Offline use
- Box as the primary data store
- Registering more than one passkey

## Other Notes

### Decisions (owner, 2026-11-27)

- The data lives in Cloudflare D1.
- The app sends backups to Box. The owner chose this after being told that Cloudflare then holds
  a token able to read and change the whole Box account.
- Registration and passkey recovery use a one-time enrollment link.
- AUTH-13, AUTH-14, TYPE-11 to TYPE-15, LIST-11 to LIST-13, DATA-11 and DATA-12 record the
  owner's answers to the build's six open questions. Spaces in a type code may be shown to the
  user and stored internally as underscores.
- TYPE-16 to TYPE-20, DATA-13 and DATA-14 record the owner's answers to build questions Q-7 to Q-9.
- DATA-15 and DATA-16 record the owner's answers to plan questions PQ-1 and PQ-2, added after
  version 1 was built. The build copy of the requirements does not list them; version 1 already
  behaves this way.

### Backup and enrollment notes (input to the implementation plan)

- Box access uses OAuth 2.0 user sign-in. The owner creates the Box app and sets its client ID
  and secret in Cloudflare; agents do not handle those credentials.
- Box community answers say free accounts can use this; not tested here. Confirm early.
- Box refresh tokens are single-use and expire after 60 days unused. Store each new one, and have
  the daily job refresh the token even when there is nothing to upload.
- Cloudflare's free plan allows 5 cron triggers per account. Confirm a backup fits the CPU limit.
- Store only a hash of the enrollment token.

### Hosting notes (input to the implementation plan, not requirements)

- Limits seen 2026-11-26: 100,000 requests a day and 10 ms CPU per request; D1 5 million rows
  read and 100,000 written a day, 500 MB per database.
- SimpleWebAuthn, which HomePort uses, lists Cloudflare Workers as a supported runtime (listing
  seen for 13.3; HomePort is on 14).
- Confirm early that passkey verification fits the CPU limit.
- Moving to a custom domain means registering the passkey again.
- Deployment needs a Cloudflare account that the owner creates and signs into.

### Repository context

- `TrackEvents` holds only a `.gitignore` (one commit); origin is `github.com/bodawei/TrackEvents`.
- HomePort is Vue 3, Fastify and SQLite, with one passkey account and 30-day cookie sessions. It
  has no recovery flow, and whoever registers first claims a new instance.
- HomePort's skills are in `.opencode/skills/`. A search found HomePort specifics in
  `product-docs` (ChatDevEnv, terminal examples, Fastify, `node-pty`, Vue) and
  `javascript-formatting` (`.vue`); review all three by reading them. This city's agents run
  Claude Code, which looks for project skills in `.claude/skills/`, so confirm they can find them.

### Source

The owner's verbatim inputs: `/Users/djb/cities/track-events/plans/intake/requirements-inputs.md`
