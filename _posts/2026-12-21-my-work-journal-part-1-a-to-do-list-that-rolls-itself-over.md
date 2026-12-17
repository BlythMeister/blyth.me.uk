---
layout: post
title: "My Work Journal (Part 1 of 7): A To-Do List That Rolls Itself Over"
date: 2026-12-21
excerpt: How I turned a plain Markdown to-do list into a daily note that carries unfinished work forward.
categories: [productivity]
tags: [obsidian, github-actions, python, journal, to-do, series]
---

*This is part 1 of a 7 part series about the work journal I keep in Obsidian and the automation that has grown around it. This part covers the daily note and how it creates itself each morning. The later parts cover weekly reports, leave, pull requests, time tracking, monthly and annual summaries, and recurring tasks.*

My work journal is an Obsidian vault that lives in a private GitHub repository. Each day has one Markdown file. Each file is a to-do list, a place for notes and a place for reminders. Everything else in this series is built on top of those files, so it's worth explaining them first.

## The daily note

The template has three parts. The first is the Done List, which is split into five headings: Ad-Hoc, then Priority 1 to Priority 4. The second is Notes, for anything free-form I want to remember. The third is Reminders.

```markdown
# 📋Done List
## Ad-Hoc
- [ ] 
## Priority 1
- [ ] 
## Priority 2
- [ ] 
## Priority 3
- [ ] 
## Priority 4
- [ ] 
# 📝Notes
- 
# 🔔Reminders
- 
```

Priority 1 is what I'm working on right now. Priority 4 is the pile of things I'd like to get to. Ad-Hoc is for everything that doesn't belong to a project: one-off requests, training, admin and chores. Having five buckets is enough to tell me what to pick up next without turning planning into a job.

## The problem with a new note every day

A fresh note every day is nice for a journal and bad for a to-do list. Anything unfinished has to be copied across by hand, and on a bad morning I'd forget. I'd also lose track of how long something had been sitting there.

So I stopped copying by hand. A GitHub Actions workflow runs every day, and one step of it, `phase_daily_note_rotation.py`, writes the new note.

## What the rotation does

The step looks back through up to 30 days for the most recent daily note. It doesn't need yesterday's note to exist, so weekends, holidays and sick days don't break the chain. From that note it takes three things.

Unticked tasks go into the same priority heading in the new note. Ticked tasks stay behind, which means every old note is a record of what I finished that day.

Reminder lines carry over as well, because they tend to be things I need to see until I act on them.

Notes don't carry over. They belong to the day they were written.

If a heading has carried-over tasks, the empty `- [ ]` placeholder from the template is dropped so I don't start the day with a stray blank checkbox. If today's note already exists, the script does nothing, so running the workflow twice is harmless.

## Why it's only a text file

The rolling list stays in plain Markdown on purpose. I can open the vault in Obsidian on a laptop, tick things off, and the next morning's note reflects it. There's no app state to sync and no database to look after. If the automation breaks, I still have a perfectly usable set of notes and I can copy tasks across by hand until it's fixed.

The next morning's rollover only sees what is committed to the repository, so I use the Obsidian Git plugin to push my changes.

## Tidying up old notes

The same step also moves completed weeks into `Daily Notes Archive`, filed by year and then by week label, for example `2026/W50 2026-12-07 - 2026-12-13`. The `Daily Notes` folder only ever holds the current week, which keeps it easy to scan. The reports in the next part still read from the archive, so nothing is lost by moving files.

## How the pieces fit together

The workflow is a chain of small Python scripts, one per phase, which pass a JSON manifest between them: GitHub catalogue, Clockify catalogue, daily note rotation, summary generation, PDF generation, README update, report emailing and cleanup. It runs on an `ubuntu-latest` runner in the Europe/London time zone. An external scheduler sends a `repository_dispatch` event to start it each day, and I can also run it by hand from the Actions tab. At the end it commits any changed files back to the repository.

The scripts are linted and format-checked with Ruff on pull requests, and the phases have unit tests.

## Next

Part 2 covers the weekly reports that are built from these daily notes, in Markdown and PDF.
