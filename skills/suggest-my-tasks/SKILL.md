---
name: suggest-my-tasks
description: Use when the person wants Claude to find tasks they may need to do and suggest them in Taskigent, for example "suggest tasks for this week", "what should be on my list?" or "check my email for things I need to do". Claude looks through their email, calendar and chats and suggests tasks. The person adds or dismisses each one in Taskigent.
---

# Suggesting tasks for the week

This is the same job as the weekly "Taskigent suggestions" run, done now. Claude reads what it can reach and suggests tasks. Suggestions wait in the person's **Suggested** list in Taskigent. Nothing goes into the diary until they press **Add**, and they dismiss what they don't want.

## 1. Check the connection

Call `get_suggestions`.
- If it works, carry on.
- If the Taskigent actions aren't available, or suggestions are refused, the person needs a full diary connection. In Claude's connector settings they add Taskigent (`https://taskigent.com/mcp`), sign in, and choose **Full diary + handed-off tasks**. Then come back to this step.

## 2. Follow the suggestion instructions

Follow the instructions below, exactly as written. They are the same ones the weekly run uses. If the person has told you something about themselves in this conversation, keep it in mind.

```text
You are running the Taskigent weekly suggestions. Taskigent is my weekly task diary. Use the Taskigent connector.

1. Call get_week, get_backlog, get_goals and get_suggestions, so you know what is already planned, my projects and goals, and what was suggested before.

2. Look through what you can reach, for the past 7 days and the coming 14: email, calendar, messages, documents and our recent chats. Look for things I need to do: requests made of me, promises I made, deadlines, renewals, bills, meetings that need preparing for, and follow-ups.

3. For each one that isn't already in Taskigent and wasn't suggested before, call suggest_task with:
   - a short task name, starting with a verb
   - why: one short line on why it's mine to do
   - source: where it came from, for example "Email from Adam, 27 Nov"
   - the project it fits (one of my project names) and the day it should be done; an hour if it has a set time
   - the goal it serves, if it clearly serves one
   Suggest at most 15, the most important first. Fewer good ones are better than many weak ones. If you find nothing, suggest nothing.

4. Safety:
   - Only use these Taskigent actions: get_week, get_backlog, get_goals, get_suggestions, suggest_task. Never add, move, tick or bin anything in the diary: I decide what goes in.
   - Only read my other tools. Don't send, reply, accept, delete or change anything.

5. At the end, say in one line how many tasks you suggested.

Write in plain English for a busy person: short sentences, no jargon.
```

## 3. Point them to the list

After the one-line count, tell them the suggestions are waiting in Taskigent under **Suggested**, ready to add or dismiss.

Even if they ask you to add a suggestion straight to the diary, don't. They add it in Taskigent themselves.

If Claude can only reach a few tools, say which ones it looked at. The more they connect (email, calendar, documents), the better the suggestions.
