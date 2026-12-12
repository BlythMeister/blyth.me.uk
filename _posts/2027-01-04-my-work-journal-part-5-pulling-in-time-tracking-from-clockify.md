---
layout: post
title: "My Work Journal (Part 5 of 7): Pulling in Time Tracking From Clockify"
date: 2027-01-04
excerpt: Clockify time entries add Jira and project timesheets to the reports, and help me spot work missing from my notes.
categories: [productivity]
tags: [obsidian, clockify, github-actions, python, time-tracking, journal, series]
---

*This is part 5 of a 7 part series about my work journal. Part 4 covered pull requests. This part is about time tracking and how I get it into the reports.*

I track my time in Clockify. That gave me two records of the same week: the journal says what I did, Clockify says how long it took, and neither knew about the other. Writing a catch-up meant having both open and cross-referencing them by eye.

Now the workflow pulls the Clockify data into the repository and the reports include it.

## Fetching the data

The script uses a Clockify API key stored as a repository secret. It looks up the workspace, the projects and the tasks, then asks for my time entries one day at a time and writes each day to its own JSON file in `.github/data/clockify_time_tracking`, for example `2026-12-10.json`. Entries are totalled per task, and anything with zero seconds is dropped.

It only fetches completed days, which means yesterday and earlier. A day that already has a file in the right format is never fetched again, so a normal daily run makes no Clockify requests at all unless a day is missing. If I change the catalogue format, the version string at the top of the script is bumped and every file is rebuilt on the next run. Like the GitHub calls, the API requests retry up to five times with a 30 second delay.

Having the data as plain files in the repository means reports can be regenerated any time without the API, and I can diff a day's entries if something looks wrong.

## Making sense of task names

My Clockify tasks follow a fixed pattern, with the Jira key first, then the project in square brackets, then the task.

```text
ABC-123 [Project name] - [Task description]
```

The script splits that into three fields with a regular expression. Anything that doesn't match exactly is recorded as `unknown` instead of being guessed at. That has a useful side effect: if I've been sloppy with a task name, it stands out in the report.

## What the reports show

Weekly reports have two timesheets. Timesheet by Jira has a row per ticket and description, a column for each weekday from Monday to Friday, and a total. Timesheet by Project has the same layout with one row per project. Durations are written like `5h 58m`, a day with no time is left blank, and the totals row is in bold.

Monthly reports use one column per week, and annual reports use one per month. A monthly report that covers part of a week has a note saying that totals may not add up to contracted hours, because a partial week is exactly that.

## The side benefit

The timesheet was supposed to be the end of it, but it turned out to be a good prompt for the journal. The ticket list shows me which pieces of work I touched, including the ones I forgot to write down. A row for a ticket I never mentioned in my daily notes is a reminder to add a line about it. When I'm writing a catch-up, I can check that the tasks I've listed and the hours I've logged tell the same story.

## Next

Part 6 covers how weekly reports are rolled up into monthly and annual summaries.
