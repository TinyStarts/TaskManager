# TinyStarts

**quick. easy. no shame. no regret.**

TinyStarts is an ADHD-friendly tiny-task daily planner. Pick a few small steps, start the first one, and let the rest wait.

[Open the live app](https://tinystarts.github.io/TaskManager/)

<!-- Screenshot or GIF: none is in this repo yet (the PNGs here are app icons). When you add one, replace this comment with ![Today in TinyStarts](today.gif) -->

On the page, the line under the name is “Low friction. No guilt.”

## What I've built

- **[MD Building Solutions](https://md-building-solutions.mdbuildingsolutions.workers.dev)**. The site presents Luminous Property Services: owner-operated pressure washing for homes and businesses, plus residential painting and home automation, in the Greater Philadelphia area.
- **[Buttoned Up Tech](https://buttoned-up-tech.mdbuildingsolutions.workers.dev)**. Small-business tech for the Keystone State, set up in person from Wyndmoor: office assistants, business email, websites, and security for shops in Montgomery County, Bucks County, and Philadelphia.

## Features

- **A daily Top 3** of tiny, concrete steps. The card asks for the next action. Low energy shows one slot, Medium two, High three.
- **A low-energy, one-step view.** The title becomes “One thing,” and the extra cards stay folded until you tap Show more.
- **Leftovers carry to the next day.** Unfinished Top 3 items from yesterday, and a “tomorrow’s #1” if you set one, can fill today’s open slots. A single task can also move onto tomorrow.
- **A Later list** with no date on it. Park a line from the brain dump, then pull it into Today.
- **A first-tiny-step timer** on the current task: a “first tiny step” line, plus 5, 15, and 25 minute timers.
- **Supplement tracking, with a save status.** Morning checks for Vitamin D, Vitamin K, and Zinc. Lunch has fish oil. Evening has magnesium glycinate. Extra items can be added or hidden. They save with the day and start unchecked the next day. The header reads Saving…, then Saved.
- **A gentle end of day.** The Today page shows what moved, lets unfinished steps wait until tomorrow, and can hold tomorrow’s #1.
- **A today snapshot.** Copy a short summary or download JSON from Today, without a cloud login.
- **Voice dictation** on each Top 3 line, the brain dump, and your own affirmations, in browsers that support the Web Speech API.
- **CSV and JSON export** of your days (last 7, last 30, or all), plus a fuller backup you can download and restore.
- **Add to Google Calendar, and .ics export.** An event can open as a new Google Calendar item, or download as `.ics`. The planner can download as one `.ics` file too.
- **Sign-out after an hour idle.** An hour without a click, keypress, or touch ends the session.

Also on those same pages: a brain dump, a daily affirmation, morning and afternoon meds, a schedule (day, work week, week, and month), a progress page, light and dark themes, a calm background, an optional authenticator code, and a **Download app** guide for Firefox, Chrome, Samsung Internet, and iPhone Safari.

## Tech stack

| Piece | Where it lives |
| --- | --- |
| HTML, CSS, and JavaScript | The whole app. Static files in the repo root, served as-is. |
| GitHub Pages | Hosts that root at [tinystarts.github.io/TaskManager](https://tinystarts.github.io/TaskManager/). |
| Supabase Auth and Postgres | Sign-in and the saved rows. The browser loads `@supabase/supabase-js` 2.47.12. |
| `localStorage` | The working copy on the device, then written up to Supabase while you are signed in. |
| Secret GitHub Gist | Optional extra backup from Settings. The token stays in that browser. |
| `manifest.webmanifest` and `sw.js` | Install metadata, and a network-first cache of the app shell. |

The tables are `task_days`, `planner_entries`, `user_affirmations`, and an insert-only `audit_log`. Who can touch which row is in [`supabase/supabase-rls.sql`](supabase/supabase-rls.sql): a signed-in user reads and writes their own planner data.

## Built with Grok

Mike builds TinyStarts and keeps iterating on it with Grok Bot, an AI assistant, and with Grok Build cloud coding agents. The agents open pull requests. Mike reviews them and merges the ones he wants onto `main`.

That shows up in git. Agent commits are authored as Cursor Agent, often co-authored on a pull request, and the TinyStarts account merges them. His own commits sit alongside those.

## Run it locally

From the repository root, serve the files over HTTP (sign-in and the service worker expect a real page address):

```bash
python3 -m http.server 8080
```

Open [http://localhost:8080](http://localhost:8080).

A local server uses the same Supabase project as the live site. Sign-in works for an account that already exists. The URL and the public anon key are the constants `SUPABASE_URL` and `SUPABASE_ANON_KEY` in [`app.js`](app.js). To use a different project, replace those two values with that project’s URL and anon key, then run [`supabase/supabase-rls.sql`](supabase/supabase-rls.sql) in the Supabase SQL editor. Keep service-role keys and personal access tokens out of the repository. A Gist token, if you use the optional backup, is entered in Settings and stays on that device.

### Username accounts

The sign-in page asks for a username and a password. Supabase stores an email, so the app sends `<username>@users.tinystarts.app` and does not show that address. You do not need to own the domain, and these accounts skip email confirmation. A value that already contains `@` is sent as-is, so an older email login still works.

Leave **Allow new users to sign up** off. Create each account in the Supabase dashboard:

1. **Authentication → Users → Add user → Create new user**
2. Email: the username, lowercased, plus `@users.tinystarts.app`
3. Set a password and check **Auto Confirm User**

Usernames are 3–32 characters: letters, numbers, dots, underscores, and hyphens. The form fields are `#authEmail` (username), `#authPassword`, and `#authSubmitBtn`.

## Status

A personal daily planner, actively developed.

**Possible later:** two-way Google Calendar sync. Today an event can go out as a Google Calendar link or an `.ics` file. Bringing a Google calendar back into TinyStarts is the piece still to build.
