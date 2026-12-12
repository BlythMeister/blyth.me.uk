---
layout: post
title: "Building an AI Dev Team (Part 1 of 3): Setting Up Squad"
date: 2026-12-16
categories: [ai, development]
tags: [ai, copilot, squad, github-copilot, agents, series]
---

*This is part 1 of a 3 part series about the AI "squad" I've built to help with my day job. Part 2 covers the roles in the team and how they keep each other honest. Part 3 is about what it's actually like to work with them.*

I spend most of my working week in a folder full of .NET repositories. Some are mine, some are forks, and most have a build script, a set of house rules and a few years of habits baked in. Copilot has been useful in that folder for a while, but I kept hitting the same problem: every new chat starts from nothing. I'd explain the commit message format again, remind it not to touch the child repos directly, tell it off for skipping the formatter, and then do the same thing tomorrow.

[Squad](https://github.com/bradygaster/squad) is what I'm using to stop doing that. I didn't write it. It's an open source framework that sits on top of GitHub Copilot CLI and gives you a coordinator plus a team of specialist agents, all defined as plain files in your repo. The first pull request against my squad repo is dated 11 December and there were twelve by the end of the next day, which got it to a roster I'm happy to talk about. Squad is someone else's project, so this series is about how I've set it up and the specific way I'm using it, not about Squad in general. This post covers the setup and the day to day use. The next one covers the team itself.

## What Squad actually is

Squad is not a separate app. It's a custom Copilot agent (`.github/agents/squad.agent.md`) plus a `.squad/` folder of markdown and JSON that the agent reads on every session. You talk to one coordinator, and it decides which specialist should handle the work and spawns them with that specialist's instructions.

Everything the team knows lives in files I can read, diff and commit:

* `.squad/team.md` is the roster.
* `.squad/routing.md` says which kind of work goes to whom.
* `.squad/agents/<name>/charter.md` is each agent's job description. `history.md` sits next to it and collects what they've learned.
* `.squad/rules/` holds the rules every agent has to follow.
* `.squad/decisions.md` is where team-wide decisions get written down.
* `.squad/ceremonies.md` defines the meetings, such as the review before a pull request goes out.

Because it's all files, the team is versioned like code, and the file contents are mine to customise. If an agent behaves badly I can find the line that told it to, and fix that line.

## Installing it

You need Copilot CLI and the Squad CLI. I pinned the Squad version so an upgrade doesn't surprise me:

```
npm install -g @bradygaster/squad-cli@2.0.0
```

Then, from the root of the workspace, start Copilot with the Squad agent:

```
copilot --agent squad
```

With no `.squad/team.md` present, the coordinator runs its init mode, and it does this in two steps. First it proposes a team and asks you to confirm, without writing anything. Once you say yes, it creates the `.squad/` scaffolding and the built-in agents. Those are Scribe (keeps the logs and decisions), Ralph (work monitor), Rai (responsible AI reviewer) and Fact Checker (verifies claims and argues the other side).

After that, `squad doctor` checks the install is healthy and `squad upgrade` brings Squad itself up to date. I was nervous about upgrades overwriting my work, so one early decision was to keep my customisations out of Squad's own files. I use the stock coordinator and put everything of mine in the charters, rules and routing table. The upgrade leaves `team.md`, `routing.md`, the casting registry, `config.json` and the history files alone.

## Casting: where the names come from

Squad gives each agent a persistent name drawn from a "universe", so you can say "ask Peter" instead of "ask the .NET agent". The defaults lean on film and TV casts. I went with a biblical universe because I wanted names I'd remember and roles that loosely fit. Thomas the Doubter does testing because he won't believe anything until he's seen the failing test. Noah builds the pipelines because he delivered to spec. Solomon settles design arguments.

It's a bit silly, but it works. I've never forgotten who owns what.

## Rules go in once

This was the biggest win. The workspace has a `.squad/rules/` folder, and every charter starts with the same instruction: read the rules before doing anything. Mine cover:

* Code style and architecture, including the .NET conventions I care about, and the build, test and format commands that count as "done".
* Git behaviour: small commits, conventional commit messages, never working directly on a trunk branch, never bypassing GPG signing, and a ` (Squad)` suffix on the author name so I can tell their commits from mine.
* How to write GitHub comments, reviews and pull requests, including always opening PRs as drafts with an AI usage notice on the bottom.
* How the squad gets my attention when it's stuck.
* A simple APDR loop (assess, plan, do, review) for anything non-trivial.

I used to repeat all this at the start of chats. Now it's read automatically, and when I change my mind I change one file.

## Using it day to day

I run it in two ways.

The first is attended. I open a terminal, run `copilot --agent squad` and describe what I want. A few examples of how things get routed:

* "Add retry handling to the order service" goes to Peter, with Thomas writing the tests.
* "Update the NuGet packages in this repo" goes to Bartholomew.
* "Review this PR before I raise it" goes to Philip. If it's someone else's PR it goes to Judas, who drafts a review for me and never posts it without approval.
* "Production is down after the deploy" goes to Jude.
* "Jesus, tighten Peter's charter so he always runs tests" changes the team itself. More on that next time.

The second is unattended. I tell the coordinator "Ralph, go" and it starts working through open issues labelled for the squad. It scans the board, picks up each item, follows the issue to branch to pull request lifecycle, and rescans when it's done. Ralph isn't a separate process, so it only runs while the session stays open. That means a spare machine and a terminal multiplexer if I'm connecting remotely. There's also a GitHub Actions heartbeat workflow that triages issues as they arrive, which needs no local session at all.

## Keeping it from running off

Letting agents loose on real repositories needs some guard rails, so a few things are deliberately boring:

* The coordinator writes no application code. It routes.
* Nothing is committed inside a child repo except by a specialist using `git -C <repo>`, and the fork and upstream remotes are checked first.
* Pull requests start as drafts and aren't marked ready until I've reviewed them.
* The workspace repo that holds the squad is private, and there's a rule that its issue numbers never leak into branch names, commits or PRs elsewhere.
* No secrets or connection strings anywhere, and there's a security agent whose whole job is to look for them.
* When the squad is blocked or finished and needs me, it comments on the issue or PR with my handle and posts to a Slack channel. GitHub doesn't notify you about your own comments, so the squad uses a second bot account's token for that.

Two small helper scripts round it out. One is a live terminal view of the current Copilot session, showing which agents are running. The other commits and pushes the whole workspace on a schedule, so the squad's configuration is always backed up.

## What's next

So that's the plumbing. In part 2 I'll go through the roster: who's on it, how the roles hand work to each other, and the checks that stop any one agent marking its own homework. That includes Jesus, whose entire job is to improve the team whenever I tell it off.
