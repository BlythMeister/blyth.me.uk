---
layout: post
title: "My Work Journal (Part 2 of 7): Weekly Reports in Markdown and PDF"
date: 2026-12-24
excerpt: How daily notes become weekly catch-up reports in Markdown and PDF, including completed work and tasks still in progress.
categories: [productivity]
tags: [obsidian, github-actions, python, journal, reports, pdf, series]
---

*This is part 2 of a 7 part series about my work journal. Part 1 covered the daily note and the automatic rollover of unfinished tasks. This part is about turning a week of those notes into a report.*

The daily notes answer "what do I need to do today?". They're poor at answering "what did I do this week?", which is the question I get asked in a weekly catch-up. Scrolling through five files and reconstructing the week from memory is slow, and I always forget something.

So every day the workflow generates a weekly report for each week since the start of the previous month, in Markdown. The most recent week that has finished is also turned into a PDF and emailed out on Monday morning.

## What's in a weekly report

The report is built from the same daily notes I already write. There are four sections.

Completed Work has one heading per day, Monday to Sunday, listing every ticked task from that day's note. Each task is tagged with the priority heading it sat under, such as `{Priority1}` or `{Ad-Hoc}`. If I wrote anything under Notes that day, it appears there too. Saturday and Sunday are left out unless there's something to show on them.

GitHub Activity and Time Tracking come from data pulled in by other steps. I'll cover those in parts 4 and 5.

Carried Over / In Progress lists everything still unticked at the end of the period. This is the section I find most useful, because of how it's grouped.

## Showing how long things have been sitting there

Part 1 explained that unfinished tasks roll over from day to day. The report uses that. For each open task it looks back through the daily notes to find the day the task first appeared, then groups tasks by age.

```markdown
### ⚠️ 70+ days (Time to move to Plans?)
### ⏳ Since Nov 12 (30 days)
### ⏳ Since Dec 03 (9 days)
### 🆕 New today
```

The top group has a deliberately nagging heading. Anything on the list for more than about two months is either something I should plan properly or something I'm never going to do. The report doesn't decide which. It just puts the question in front of me every week.

There's one more section that only appears when it's needed. If a task was present at some point during the week but was never ticked and is gone from the end of the period, because I deleted or renamed it, it shows up under Removed / Renamed Tasks. That way a task can't disappear from the record without me noticing.

## From Markdown to PDF

The Markdown report is what I read. The PDF is what I send. A Python script converts the Markdown to HTML with the `markdown` library, wraps it in a stylesheet, and asks headless Chrome to print it to a PDF. The workflow installs Chrome with `browser-actions/setup-chrome` and also installs the Noto Color Emoji font, because without it the icons in the headings come out as empty boxes.

The script skips any PDF that's already newer than its Markdown file, so a daily run doesn't regenerate every report since the start of the previous month. Weekly PDFs go into `Weekly PDF` and monthly ones into `Monthly PDF`, next to the Markdown in the same year folder.

## Getting it to the right people

On Monday the workflow emails the PDF for the week that just ended. It sends through SMTP using credentials held in repository secrets, with a configurable recipient list and an optional CC list. On the first of the month it does the same for the previous month's report. Any other day it generates the files and sends nothing.

A manual run from the Actions tab sends to a separate address, with no CC, which is handy for testing a change without emailing anyone else.

The workflow finishes by updating the README in the vault root, which links to the current and previous weekly and monthly reports, today's note, and a few other documents. Everything gets committed back to the repository.

## The result

A Monday catch-up is now a PDF I can read in a couple of minutes. Because the reports are Markdown files in the repository, I also have every past week to look back through.

## Next

Part 3 covers leave. The reports used to treat a week off as a week with nothing in it, which wasn't helpful.
