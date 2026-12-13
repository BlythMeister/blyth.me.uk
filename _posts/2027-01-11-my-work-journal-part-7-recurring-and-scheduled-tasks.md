---
layout: post
title: "My Work Journal (Part 7 of 7): Recurring and Scheduled Tasks"
date: 2027-01-11
excerpt: Recurring and one-off scheduled tasks are added to the daily list when they are due, without relying on memory.
categories: [productivity]
tags: [obsidian, python, journal, to-do, recurring-tasks, series]
---

*This is part 7 of a 7 part series about my work journal. Part 6 covered monthly and annual summaries. This last part is about tasks that appear on a schedule, so I don't have to remember to write them down.*

Some jobs come round on a fixed pattern. A review of my goals every Thursday. A backlog grooming session every other Monday. A tool update check every other month. I used to rely on remembering these, which works until a week where I'm busy, and then it doesn't.

Part 1 described how the daily note is built each morning. Two more files now feed into that step, one for repeating tasks and one for tasks with a single date.

## Recurring tasks

`RecurringTasks.md` is a table of three columns: the task, a recurrence pattern, and the date it was last added.

```markdown
| Task Name | Recurrence Pattern | Last Added |
| --- | --- | --- |
| Review Goals | Weekly Thursday | 2026-12-03 |
| Backlog Grooming | Fortnightly Monday Odd | 2026-12-03 |
| Check Tool Updates | Monthly First Monday Jan,Mar,May,Jul,Sep,Nov | 2026-12-03 |
```

When the rotation script builds a note, it checks every row against today's date. If a pattern is due, the task is added to the Ad-Hoc section, unless a task with the same name is already on the list in any section. That check ignores case. It means an unfinished recurring task doesn't get duplicated each time it comes round. The Last Added column is updated by the script, so I leave it blank when adding a row.

The patterns are simple words, not cron syntax.

| Pattern | Meaning |
| --- | --- |
| `Daily` | Every day |
| `Weekly <Day>` | Every week on that day |
| `Fortnightly <Day> <Even/Odd>` | Every other week, based on whether the ISO week number is even or odd |
| `Monthly <First/Second/Third/Fourth/Last> <Day>` | That weekday of the month, optionally limited to a list of months |
| `Monthly <1-31>` | A day of the month, optionally limited to a list of months |

Patterns aren't case sensitive. A pattern the script doesn't understand is simply never due, which is quieter than I'd like. If a task never turns up, the pattern is the first thing to check.

Fortnightly tasks use the ISO week number rather than counting from a start date. That's why the pattern needs "Even" or "Odd". The catch is a 53 week year such as 2026. Week 53 and week 1 of the next year are both odd, so an "Odd" task runs in two weeks in a row at the turn of the year.

`Monthly 31` skips months with fewer than 31 days instead of moving to the last day, and `Last` is worked out by checking whether the same weekday next week is in a different month.

## Scheduled tasks

`ScheduledTasks.md` is for things that happen once. It's a two column table of a task and a date in `YYYY-MM-DD` format, and I use it for planned deployments, deadlines and anything else I know about in advance.

```markdown
| Task | Date |
| --- | --- |
| Prepare the release | 2027-01-20 |
```

On or after the date, the task goes into the Ad-Hoc section of that day's note, and the row is removed from the table. The "or after" part matters. If the workflow doesn't produce a note on the exact date, because it failed or I was away, the task is added to the next note that is generated instead of being lost. As with recurring tasks, a task already on the list isn't added again.

## How it all fits together

Once a task lands in the Ad-Hoc section it behaves like anything else. If I tick it off, it appears in the weekly report. If I don't, it rolls over each day and starts to age in the Carried Over section, until it's either done or I admit it's not going to be.

That's the whole system: a daily note that creates itself, reports that read it, leave, pull requests and time tracking as extra sources, and two tables that put routine tasks on the list ahead of me. If you'd like to build something similar, I'm happy to share the workflow scripts and bare Markdown templates. Contact me if you're interested.


## What's next

I've also written about the Copilot Squad I use at work: [setting it up]({% post_url 2026-12-16-building-an-ai-dev-team-part-1-setting-up-squad %}), [the roles and how they check each other]({% post_url 2026-12-17-building-an-ai-dev-team-part-2-roles-and-checks %}), and [how the team gets used and has evolved]({% post_url 2026-12-18-building-an-ai-dev-team-part-3-working-with-the-squad %}).

One idea I'm still turning over is whether to include a history of the Squad's activity in these reports. I'm not sure where to draw the line: is work carried out by the Squad work I've done, or do the pull requests already show the useful part of that history? I haven't settled on an answer, so for now it's a question rather than another report section.
