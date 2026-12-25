---
layout: post
title: "My Work Journal (Part 4 of 7): Keeping Track of Pull Requests"
date: 2026-12-31
excerpt: How I use GitHub pull request data to track work I opened, work I merged and PRs still waiting.
categories: [productivity]
tags: [obsidian, github, github-actions, python, pull-requests, journal, series]
---

*This is part 4 of a 7 part series about my work journal. Part 3 covered leave. This part is about pull requests: the ones I've opened and the ones I've merged.*

Much of my work ends up as a pull request, and much of the rest is reviewing other people's. Neither shows up in a to-do list. A PR that's open for three weeks is invisible once the task that created it has been ticked off, and a morning spent reviewing leaves nothing behind except a few notifications.

I wanted two things. A record, so the weekly report could say what I'd opened and what I'd merged. And a list of my own PRs that haven't been merged yet, so they stop slipping through the cracks.

## Two catalogues

The workflow keeps two JSON files in the repository, built from the GitHub search and pull request APIs.

The first is PRs I opened. The script searches the organisation for PRs where I'm the author, one calendar month at a time, because GitHub search stops at 1,000 results and a whole year can go over that. Each hit is then loaded from the pull request API and kept only if the author really is me.

The second is PRs I merged. It searches for closed PRs merged in a date range, loads each one, and keeps those where I'm the person who merged it. The author is stored too. If I merged my own PR it's dropped, since that's not review work.

I use merges as my record of reviewing. It misses reviews that never end in me clicking merge, such as a comment that sends a PR back for changes. That's a limitation I've accepted for now.

Neither catalogue starts from scratch each day. Merged PRs are stored once. Unmerged ones are refreshed on every run, and if a detail request fails, the script keeps the search result it already has and tries again next time. API calls retry up to five times with a 30 second pause, and the detail requests are made one at a time with a short delay between them.

## What the reports show

Weekly, monthly and annual reports get a GitHub Activity section with totals for PRs opened and PRs merged. The merged count is split into dependency updates, release candidates and everything else, because a week with forty Dependabot merges and a week with four substantial reviews look very different.

Below the totals are two tables. My Pull Requests lists what I opened in the period, with opened and merged dates and who merged each one. Pull Requests I Merged lists everything I merged for other people, with the author, type and dates.

## Pulls.md

The second goal, a list of unmerged work, is a file called `Pulls.md` in the root of the vault. It's regenerated on every run and groups my unmerged PRs by repository.

```markdown
## owner/repository

| Ignore | #Number | Title | Opened Date | Closed Date |
| :---: | ---: | --- | --- | --- |
|  | [#215](https://github.com/owner/repository/pull/215) | feat: add a helper | 2026-09-18 | 2026-10-16 |
```

Some PRs never get merged. An experiment gets replaced, or a branch is abandoned. These would otherwise sit in my lists forever. The Ignore column handles that: put `Y`, `X` or `✓` in it, and from the next run the PR is no longer refreshed, counted in the totals or shown in reports. It stays in the catalogue, so nothing is lost. I just stop seeing it.

## In the daily note

The same list also goes into each day's note. When the rotation script creates a note, it appends an Open Pull Requests section containing a link for every unmerged, non-ignored PR, with the repository and number as the link text. It also removes that section from the previous day's note, so only the latest note carries the list and I don't end up with a month of stale copies.

## Setup

None of this works without access to GitHub, so the workflow needs a personal access token and my username as repository secrets. It fails the run if either is missing, or if the refresh finds no PRs at all that I opened or merged. I'd rather have a failed run than a report that says I did nothing because the data didn't load.

## Next

Part 5 covers the other data source: Clockify time tracking.
