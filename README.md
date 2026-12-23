# Goal Tracker

A personal goal, habit and to-do tracker that works on phone, tablet and computer. It's a single web page hosted on GitHub Pages, with data stored in a private Supabase database.

**Live app:** https://YOUR-USERNAME.github.io/goal-tracker/
(add `#habits` or `#todo` to the address to open straight to that tab)

## Features

### Goals
- **Weekly goals** that start over each week. Week 1 always starts on Jan 1.
- **Year goals** that last all year, and **monthly goals** that either repeat each month (optionally only for some months, e.g. Mar–Oct) or belong to one month.
- Each goal is either **a number to reach** (books, miles, workouts…) or **done / not done**.
- Progress bars with a pace marker showing where you'd be at an even pace.
- One-tap **+1**, a history of every entry with the time it was logged, and undo.
- Drag to reorder (works on touch screens and with the keyboard).
- Archive goals, and copy goals and habits into next year.

### Habits
- Weekly targets with a running balance: what you miss is added to next week, and extra is saved up toward it.
- A negative number shows how much you have saved up.
- Balances start fresh each year.

### To-do list
- Add items with an optional deadline, using the shortcuts **Today**, **Tomorrow**, **End of week**, **End of month** and **No deadline**, or any date.
- Items sort themselves into **Today** (including overdue items), **This week**, **This month** and **Other**, and move along as the days pass.
- Check items off with undo; completed items collapse into their own section.
- The tab shows a count of what's due today.

### Your data
- Download goals, habits and progress as **Excel** (Summary, Progress log, Goals) or **CSV**, for one year or all years. To-dos download separately.
- Query everything directly in Supabase's SQL Editor or from your own tools (Excel, Power BI, Python, etc.).
- **Demo mode** lets you try the app with data stored only in your browser.

## Files

| File | What it is |
|---|---|
| `index.html` | The whole app |
| `config.js` | Supabase project URL and publishable (anon) key |
| `schema.sql` | Database tables, security rules and a summary view (run in the Supabase SQL Editor) |
| `SETUP.md` | Step-by-step setup and usage guide |

## How it works

- **Front end:** one HTML file with plain JavaScript. There's no build step and no frameworks; the only library loaded is the [Supabase JS client](https://github.com/supabase/supabase-js).
- **Back end:** [Supabase](https://supabase.com) (PostgreSQL) on the free plan, with email/password sign-in and new sign-ups turned off.
- **Security:** row-level security means only the signed-in owner can read or change their rows. The key in `config.js` is the publishable key, which is designed to be public. The database password and `service_role` key are never stored in this repository.
- **Hosting:** GitHub Pages, serving from the `main` branch root.

## Setup

See [SETUP.md](SETUP.md) for the full walkthrough. In short:

1. Create a Supabase project and run `schema.sql` in the SQL Editor.
2. Add your user under **Authentication → Users**, and turn off new sign-ups.
3. Put the project URL and publishable key in `config.js`.
4. Upload `index.html` and `config.js` here and turn on GitHub Pages.

## Updating

Edit a file on GitHub with the pencil icon, or upload a replacement with the same name. The live site updates within a minute or two. If an update adds database tables, `SETUP.md` explains what to run in Supabase.
