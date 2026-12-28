---
layout: post
title: "My Work Journal (Part 3 of 7): Teaching the Reports About Leave"
date: 2026-12-28
excerpt: A simple Leave.md file gives days off, bank holidays and phased returns a place in the work reports.
categories: [productivity]
tags: [obsidian, python, journal, reports, leave, series]
---

*This is part 3 of a 7 part series about my work journal. Part 2 covered the weekly reports. This part is about leave, and why a report that doesn't know about it is confusing to read.*

A weekly report for a week when I was on holiday used to be a list of empty days. Nothing was wrong with it, but anyone reading it had to guess whether I'd been away, ill, or just hadn't written anything down. It also made the rest of the year harder to read, because holidays, bank holidays and time off looked identical to a week of lost work.

## One file for all of it

The fix was a single file in the root of the vault, `Leave.md`. Each heading is a type of leave, and each line under it is a date or a date range, with an optional note in brackets.

```markdown
# 🌴 Annual Leave

- 2026-03-02 (Half Day)
- 2026-03-27 - 2026-03-31 (March Long Weekend)
- 2026-08-10 - 2026-08-21 (Summer Break)

# 🏦 Bank Holiday

- 2026-12-25 (Christmas Day)
- 2026-12-26 (Boxing Day)

# 🤒 Sickness

- 2026-09-22 - 2026-09-23 (Sick)

# 😶‍🌫️ Other

- 2026-07-01 (2 Hour Medical)
```

I have four types at the moment: annual leave, bank holidays, sickness and a catch-all for everything else, such as medical appointments and phased return days. The script doesn't know about any of them in advance. It reads each heading as a leave type and keeps whatever text follows the `#`, emoji included. Adding a new type is just adding a new heading.

## How it shows up in reports

For every day in the report period, the script looks the date up in `Leave.md`. If the day has already happened, the leave entry is added to that day's completed work, in front of any tasks, so a day off reads like this.

```markdown
### 📆 Monday, Dec 14
- 😶‍🌫️ Other (Phased Return/Hospital Half Day)
```

A day can carry more than one entry, so a half day of leave sits alongside the tasks I did on the other half.

A weekend normally disappears from a report, but a leave entry counts as content, so a bank holiday that lands on a Saturday still shows up.

## Monthly reports collapse it

A month with a fortnight of leave would be unreadable if each day got its own line. In monthly reports, identical leave entries within a week are folded into a count.

```markdown
### 🗓 W13 2026-03-23 - 2026-03-29
- 🌴 Annual Leave (Half Day)
- 3 x 🌴 Annual Leave (March Long Weekend)
```

Because the script remembers which headings are leave types, it can tell leave lines apart from ordinary tasks and only count the former.

## Looking ahead

Leave dated in the future isn't added to completed work, because it hasn't happened. It goes into its own Future Leave section instead, so a report written on a Monday also tells the reader what's coming up.

## What this gave me

Reports became easier to read, since an empty day now has an explanation next to it. They also became easier to compare, since leave is recorded in one consistent format rather than whatever I typed in the daily note at the time.

The file also holds a more personal story than a spreadsheet would. Looking through mine, you can see the point where the sickness section turns up in late September and keeps going. That's what the phased return entries at the end of the file are about, if you read my [last post about it]({% post_url 2026-12-14-myopericarditis-blood-pressure-and-slowing-down %}).

## Next

Part 4 moves on to GitHub, and how I keep track of the pull requests I've opened and the ones I've merged.
