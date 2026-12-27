# DevOpsAssignment
Assignment: GitHub Branching, Pull Requests &amp; AI Code Review

## Task Tracker

A small dependency-free task tracking app. It supports:

- Adding tasks
- Editing task titles
- Marking tasks complete or active
- Deleting tasks
- Filtering by All, Active, or Completed
- Persisting tasks in browser `localStorage`
- Typed natural-language quick add
- Browser voice quick add where speech recognition is available
- Local due dates/times, tags, and reminder alerts

### Natural-language quick add

Enter a phrase such as:

```text
Renew domain invoice Friday at 4 PM, urgent
```

The app extracts the title, local due date/time, and tags. `urgent` adds an alert rule of 60 minutes before the due time. An explicit reminder overrides that default:

```text
Submit report tomorrow at 9 AM, urgent, remind me 30 minutes before
```

Supported quick-add patterns include:

- Today, tomorrow, or a weekday plus `at 4 PM`
- Month and day plus `at 18:30`
- Tags such as `urgent`, `#work`, or `tagged work`
- Reminders such as `remind me 30 minutes before` or `alert me in 20 minutes`

Use the **Voice** button for browser speech recognition. Voice recognition is only shown by browsers that support it; the text box remains a usable fallback.

Use **Enable alerts** to grant browser notification permission. Reminders can also appear in the app banner. This static app can only check reminders while it remains open, and scheduled notifications depend on browser notification support and permission.

### Run

Serve the repository directory with any static server, for example:

```powers
python -m http.server 8000
```

Then open `http://localhost:8000`.

### Test

Node.js 18 or newer is sufficient:

```powers
npm test
```
