# fathom.

A quiet, private mood calendar. Log up to three moods a day, add a short note, and watch the month build into a simple proportional "ledger" — no feeds, no streaks, no gamification.

## What it does

- Pick a day on the calendar and log up to 3 moods (happy, calm, anxious, sad, angry)
- Add an optional note for the day
- See a thin colored bar under each logged day
- A monthly "ledger" bar shows the proportion of each mood across the month, with a short written reflection
- Everything is private to your own account

## Stack

- Plain HTML/CSS/JS — no framework, no build step
- [Supabase](https://supabase.com) for auth (email/password) and data storage
- Row-level security so each user can only ever read or write their own entries

## Privacy

Entries are stored in your own Supabase project, scoped to your account via row-level security. No analytics, no third-party tracking.

## License

Personal project, built for my own use.
