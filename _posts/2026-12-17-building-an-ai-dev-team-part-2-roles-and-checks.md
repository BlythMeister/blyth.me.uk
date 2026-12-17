---
layout: post
title: "Building an AI Dev Team (Part 2 of 5): The Roles and Who Checks Whom"
date: 2026-12-17
excerpt: "Part 2 of 5: the specialist roles in my AI dev team, how they check each other's work, and how the team improves itself."
categories: [development]
tags: [ai, copilot, squad, github-copilot, agents, series]
---

*This is part 2 of a 5 part series. Part 1 covered installing Squad and how I use it. This one is about the team I've set up on top of it. Squad itself isn't my project; the roster, charters and rules below are my configuration.*

The obvious way to build an AI team is to make one agent that does everything. I didn't, for the same reason I wouldn't want one human to write the code, test it, approve it and deploy it. A single agent happily marks its own homework as excellent. So most of the design work went into splitting roles and making sure nobody signs off on their own output.

I ended up with 24 named specialists, plus the stock coordinator and four built-ins. That's more than I need on a normal day, and I'll come back to why it hasn't turned into a mess.

## The shape of the team

Each specialist has a charter with the same sections: what they own, when they activate, how they work, what they don't handle, who they hand off to and what "done" means. The "don't handle" section does more work than any other. Without it, agents drift into each other's territory.

The roster splits roughly like this.

The builders write the product code. Peter handles C# and the .NET services, James the Greater does frontend JavaScript, James the Lesser does Node and TypeScript backends, and Matthew owns schemas and migrations. Paul looks after API and messaging contracts between repos, and Daniel looks at performance and failure modes such as retries, timeouts and load.

The planners work before any code exists. Andrew turns a large piece of work into a plan and a tracking issue. John runs spikes: can we upgrade this package, what breaks, is it feasible. When a spike finishes there's a short readout where Andrew and the relevant engineers decide whether to adopt it, reject it or look further.

The checkers are the part I care most about, and I've covered them below.

The operations people keep the lights on. Noah owns CI/CD and packaging. Bartholomew handles dependency updates. Martha triages flaky tests and failing builds and tidies stale branches. Jude is the incident responder for production problems and hotfixes.

The communicators are Luke (docs, changelogs, PR descriptions), Gabriel (status updates and notifications to me), Barnabas (onboarding and walkthroughs), Mary Magdalene (UX and accessibility), Ezra (developer tooling) and Moses, who turns the team's learnings into blog posts (more on him below).

The routing table in `.squad/routing.md` maps types of work to those owners, and the coordinator reads it to decide who to spawn.

## Nobody marks their own homework

The rule I stuck to was that whoever produces something is not the one who approves it. In practice:

* Thomas writes and runs tests, but his charter says he never edits production code to make a test pass. He reports the defect and hands it to Peter or one of the other engineers. His other rule is that a new test must fail without the change and pass with it.
* Philip audits the squad's own branches before a PR is raised. He diffs the branch, checks the .NET patterns and the rules, and looks for leftover debug code, missing tests and unrelated changes. He ends with `AUDIT_PASSED` or `AUDIT_FAILED`, and a PR can't be created without a pass for the current HEAD. His charter says an item he can't verify counts as a finding, not a pass.
* Simon is the security check. He scans for leaked secrets, vulnerable dependencies and bad input handling, and issues `OPSEC_CLEARED` or `OPSEC_BLOCKED`. He rates severity conservatively and says what evidence would lower it. He raises tickets rather than rewriting other people's code.
* Judas reviews other people's pull requests. He drafts the review and never posts it without my approval.
* After a PR merges, Philip runs a second, separate review on the merged diff. It confirms CI is green and that every checklist item and acceptance criterion was actually delivered, and ends with `MERGE_REVIEW_CLEAN` or `MERGE_REVIEW_FINDINGS`. Findings become new issues. Philip never edits merged code himself.
* A workspace issue only gets closed once every linked PR is merged and has come back clean.

These are written into the ceremonies file as well. The Pre-PR Gate brings Philip, Thomas and Simon together before any PR opens: hygiene, then build and tests, then security. The Post-Merge Review has Thomas and Noah check CI and the deployed behaviour. A weekly sweep has Bartholomew and Simon look at outdated dependencies and scanning alerts.

When two specialists disagree, it goes to Solomon. He lists the options, judges them against my architecture rules, gives a verdict and records the reasoning and the conditions for revisiting it in `.squad/decisions.md`. His charter says Andrew plans and Solomon judges, and that he doesn't split the difference. If a decision is hard to reverse, he escalates to me.

## The four built-ins

Squad ships with four support agents, which aren't roster members:

* Scribe records decisions, orchestration logs and session memory.
* Ralph watches the board and keeps work moving, as described in part 1.
* Rai is a responsible AI reviewer. It blocks things like hardcoded secrets, injection vulnerabilities and hallucinated citations, and flags softer concerns without blocking them.
* Fact Checker has two modes. In verification mode it checks that URLs resolve, packages exist at the stated version and quoted text is really in the source, rating each claim as verified, unverified, contradicted or needing investigation. In devil's advocate mode it challenges a plan before I commit to it.

Rai and Fact Checker act as review gates before shipping and before a PR merges.

## Self-improvement: Jesus

The team improves itself through one agent. Jesus owns the charters, the rules, the roster and the routing table, and he's only allowed to edit the `.squad/` folder and my Copilot instructions file. He doesn't touch product code.

There are three ways he gets involved:

1. I give feedback on an agent. Jesus decides whether it's a one-off or a standing rule. If he isn't sure, he asks me.
2. A task shows friction, a failed hand-off or an instruction breach. He finds the root cause in a charter, rule or routing entry and fixes that.
3. I correct or reject an agent's work. This is automatic: my general rules require the coordinator to run a Course-Correction Review after the corrected work finishes. Jesus captures what I said and what the agent did instead, works out whether the cause was a missing rule, a charter gap, a routing mistake or an ignored rule, and applies the smallest durable fix. He logs it and commits it.

Two constraints on Jesus matter to me. He prefers editing an existing rule to adding a new one, so the rulebook doesn't bloat, and he never loosens a safety gate such as approval, signing or secrets without my explicit instruction. There's also a monthly Rules Audit where he looks for contradictory, duplicated or stale rules and prunes them.

The weekly retrospective works the same way. Its action items must become GitHub issues rather than markdown checklists, because a checklist in a log file is easy to ignore forever.

## Moses and the blog ceremony

Moses is the newest member, and this series is the reason he exists. Once the squad finishes work that involved an interesting technical challenge, a Blog Opportunity ceremony runs. The rule is that the topic can't be specific to my employer: no company, customer, repository or ticket details, and if the story can't be told without them, it doesn't get told.

If the topic passes, Moses asks me with a one-line pitch covering the topic, the angle and the takeaway. Nothing gets written without a yes. After that he drafts the post and runs it through the humanizer skill, Simon checks the draft for secrets, and Fact Checker verifies any outside claims. Then he raises a draft pull request on this blog's repository, dated today and in the format of my other posts. He doesn't publish or merge anything. I do that.

## Keeping the roster lean

Twenty-four specialists could easily sprawl, so Jesus's charter tells him to propose merging overlapping roles instead of adding a new one. Every charter follows the same structure: identity, ownership, activation, boundaries, hand-offs, and what to do when unsure.

Whether 24 is the right number is something I'll come back to once I've had longer with it.

## Next

Part 3 is a one month check-in, on the third Tuesday of January (19 January 2027) because of Christmas. It covers how the squad gets used in practice and how it has evolved. Parts 4 and 5 follow at three months (16 March) and six months (15 June).
