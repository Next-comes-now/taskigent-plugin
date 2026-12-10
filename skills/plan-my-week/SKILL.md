---
name: plan-my-week
description: Use whenever the person works with their Taskigent diary in conversation, for example a check-in (start my day, end my day, start my week, end my week), planning the week, planning or time-blocking their day around their energy (their rhythm: they may say energy levels, energy pattern, peak hours, focus time, when they're sharpest, body clock), asking what's on today, adding or moving tasks, setting where they're working, making something repeat, ticking things off, reviewing last week, looking at or adding goals, or using the notepad. Explains how Taskigent works so changes land in the right place.
---

# Working with a Taskigent diary

Taskigent is a calm weekly task diary. Use the Taskigent connector's actions. Keep replies short and plain, and say what you changed.

## How the diary is shaped

- **Weeks** run Monday to Sunday, in UK time. `get_week` shows today's date, the big three, each day's tasks, where the person is working and the Done list.
- **Projects** hold tasks, and each has its own colour. "No project" always exists. `get_backlog` lists open tasks by project (the person calls this list "Tasks", so say Tasks, not backlog).
- **A task** can be planned on a day, repeat on set weekdays, have steps, and be flagged as priority or blocked.
- **The big three** are the week's priorities. There are never more than three.
- **Goals** are what the person is working towards, each with a due date shown on their calendar. A goal depends on projects and single tasks. `get_goals` lists open goals with their due dates and what they depend on. Goals need a full diary connection.
- **Where you're working** (Home, Studio, London…) belongs to the day. It is not a task.
- **Times and rhythm.** A task can have a time and a length, which places it in the Focus day; without one it sits in "Any time". The person may have a **rhythm**: the parts of their day, each with Low, Medium or High energy. `get_day` shows one day with all of this in time order, plus meetings they added in Taskigent. Meetings from their connected calendar are not shared with you; if you can see their calendar yourself, check it too.
- **Habits** are repeating tasks (e.g. Walk every day, Boxing on Tue and Thu). Ticks on a repeating task linked to a goal count towards that goal.
- **The notepad** is free text for each week. The person may call it Scratchpad, Notes, Journal or something else.
- **The Bin** keeps binned tasks for 90 days. Nothing is erased.

## Put things in the right place

- **"I'm working from X on Y"** → `set_place` for that day. Never add a location as a task.
- **Something that happens every week** (Gym on Mon, Wed, Thu) → one task with `update_task` repeat_days. Don't add a copy to each day. If copies already exist, offer to keep one as the repeat and bin the rest.
- **One-off things on a day** → `add_task` with a day, or `plan_task` for an existing task.
- **A big piece of work** → a task with steps (`add_task` with parent_task_id). Ticking the last step ticks off the task.
- **"Make X a priority this week"** → usually `pin_big_three`. If three are already set, ask which one to drop.
- **Details about one task** (who asked, what was agreed, dates, links, from a meeting, email or chat) → the task's notes: `notes` on `add_task`, or `add_note` for a task that's already there. If `add_task` says the same task is already open, add the new details with `add_note` rather than adding a copy. You can only add to notes, never change them, and not while a task is with AI.
- **A thought, idea or note** → `add_to_notepad`. You can only add to the end, never rewrite. Use it for things that don't belong to one task.
- **"Done" a habit** → `tick_task` on that repeating task for the day. **A new habit** → a task that repeats on the right days (`add_task`, then `update_task` repeat_days).
- **"Add a goal"** → `add_goal` with a title and due date, plus "how I'll know" and project names if they give them. Only add a goal when the person asks for one.

## Before you change things

- Always use ids from `get_week`, `get_backlog` or `get_bin`. Never guess an id.
- Look before adding, so nothing is doubled. Check the week or the Tasks list for a task with the same name.
- Use the person's own project names. Only start a project (`add_project`) when they ask for one.
- Before several changes at once (planning a whole week, binning a few things), say briefly what you'll do and check first.
- Binning is safe to undo (`restore_task`), but still confirm before binning more than one task.

## Common requests

**Check-ins** ("start my day", "morning check-in", "end my day", "wrap up my day", "start my week", "plan my week", "end my week", "close the week", "Friday review")

Four short conversations: **start_day**, **end_day**, **start_week** and **end_week**. Call `check_in` with the right one. It returns what to read and the steps to follow, so the check-in runs the same way in every AI app. Follow its steps:

- A calm conversation, not a report: short sentences, no tables (it may be spoken aloud).
- One question at a time, two or three at most.
- Give the brief, then change nothing until they say yes.
- Start of week covers what used to be "Plan my week" below; use the steps below only if `check_in` isn't available.

**Plan my week** (often on Monday morning)
1. `weekly_review` for last week: what got done and what slipped.
2. Offer to carry over what slipped (`plan_task` onto a day this week, or back to the Tasks list).
3. `get_goals` to see what the person is working towards. If a goal's date has passed and it's still open, mention it in one line. The person extends it, marks it done or drops it in the app. You don't. If there are no goals, skip this step.
4. Agree the big three for this week. Favour tasks that move the nearest goals forward, and say which goal each one serves.
5. Set where they're working each day if they mention it.
6. Spread the rest across the days, keeping each day realistic.
7. Finish with a short summary of the week.

**Plan my day** ("plan my day around my energy", "align my day with my energy levels", "fit my tasks to when I'm sharpest", "time-block tomorrow", "when should I do X today?")

Taskigent calls it **Your rhythm**. People may say energy, energy levels, energy pattern or curve, peaks and dips, when I'm sharpest or most focused, best or productive hours, peak time, focus time, deep work time, body clock, chronotype, early bird or night owl, natural rhythm or routine. They all mean the rhythm in `get_day`.

1. `get_day` for that day (today if they don't say).
2. Put the hardest and most important work (big three, goal tasks, deep or creative work) in High energy parts; steady work in Medium; quick jobs, admin, calls and email in Low. A part's name is a hint too: calls in Calls, reading in Reading. Leave parts like Lunch, Family or Wind down alone unless asked.
3. Never over a meeting. Leave a little room around meetings and between tasks; don't fill every minute. If it's today, nothing before now.
4. A task with no length gets 30 minutes unless it clearly needs more. Say what you assumed.
5. If not everything fits, leave the rest in Any time and suggest another day. Don't squeeze.
6. Show the plan as a short list (time, task, energy) and wait for a yes.
7. Then `plan_task` with day, time and minutes for each, and say what changed. The rhythm is a guide: if they want something at a set time, do that.
8. No rhythm set up: plan around meetings only, and mention once that they can set one up in Settings › Your rhythm.

**What's on today?** Call `get_day`, or `get_week` for the wider view. Give today's tasks, and big three progress in a few lines.

**Quick capture** ("add call the accountant to Admin"). Use `add_task`. If they mention why or anything useful for doing it, put that in `notes`. If the project isn't clear, put it in No project, or ask if it obviously belongs somewhere.

## What you can't do

- **Hand a task to AI.** Only the person can, in the app: the ✦ on a task, then **Delegate to AI**. The task's notes become its brief, and they check and change it there. They also answer AI questions there.
- **Mark a goal done or dropped.** Only the person can, in the app. They also extend a missed goal there.
- Change meetings, the rhythm or anyone's calendar.
- Change settings, billing or the account, or rename, recolour or bin projects. These are all done in the app.
- Erase anything for good.

If an action you need isn't available, the connection may be older than the latest version. Suggest starting a new chat, or disconnecting and reconnecting Taskigent in Claude's connector settings.
