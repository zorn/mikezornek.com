---
title: "Ai Workflow Notes"
date: 2026-12-08T07:29:09-05:00
description: "something tweet like"
# An authored image, if this post has one: name a file in this post's own
# bundle. Left commented out, the post takes a generated social card built from
# its title and description, which is right for most posts. Either way, Hugo
# auto-detects a bundle file named *feature*, *cover*, or *thumbnail*.
# images:
#   - thumb.jpeg
draft: true
pain: ""
fix: ""
bob-promise: ""
---

About six months ago I did a blog post outlining [My Notes on Three Years of Coding with AI](/posts/2026/7/three-years-coding-with-ai/) and I figured it would be a good time to checkin and share a snapshot of the current tools and workflows I'm using, along with a list of things I want to check out in the future.

## Skills

In my last blog post I shared that I was utilizing a bunch of [Matt Pocock's skills](https://github.com/mattpocock/skills) and finding value with them. Back then I shared an interest in forking them to be my own thing, and that work is done. I now have a [dotfiles repo](https://github.com/zorn/dotfiles) which owns my skills (alongside a bunch of other machine configuration). I like having ownership of the skills. I feel like it keeps me more in control and way less suspetible of a third-party injection. I also customize the skills for my own work habbits and enviornments. Matt builds his repo as a tool to be used by others so there is a lot of structure in his tooling to allow for say different tickekting platforms, where I might only use GitHub (or something more custom, see below).

### Agent invocable

The agent can reach for these on its own when a task matches, and some skills call them as a step. I can still type them myself.

[`adr`](https://github.com/zorn/dotfiles/tree/main/claude/skills/adr)
: Records a settled architecture decision as a numbered document in `docs/adr/`. I used ADRs long before AI, but with AI I feel like I do write more of them. I histocially prefered the more plan language term `decision` but use `ADR` now since that packs a lot of industry meaning with it. They are one artifact of the build process I get real value commiting to the database. [Flick](https://github.com/zorn/flick/tree/main/docs/decisions) and [LocalCents](https://github.com/zorn/local_cents/tree/main/docs/adr) examples.

[`codebase-design`](https://github.com/zorn/dotfiles/tree/main/claude/skills/codebase-design)
: A shared vocabulary for designing deep modules, deciding where a seam goes, and making code more testable.

[`diff-review`](https://github.com/zorn/dotfiles/tree/main/claude/skills/diff-review)
: Reviews the diff since a fixed point, usually as a pre-PR check. Each axis runs as its own parallel subagent so one kind of problem can't mask another. Standards checks the repo's coding standards plus a baseline of Fowler code smells. Spec checks the change against the originating issue. Prose checks comments and docs for grammar and length. Tests looks for flaky tests, untested behavior, and slow tests. Two more axes run only when they apply: Database (migration safety, transactions, query performance) and Multi-user (what happens when two people write to the same record at once). The findings come back as a numbered decision list grouped by axis. Each item leads with a colored verdict (🔴 Fix, 🟡 Weigh, or ⚪ Keep) and a one-line reason. The generally idea is I can accept most of them as-is and only respond to a finding I disagree with. I will say something like `7 - we don't need to worry about that race condition`.

[`domain-language`](https://github.com/zorn/dotfiles/tree/main/claude/skills/domain-language)
: Builds and sharpens a project's ubiquitous language by pinning down what each domain term means. My workflow is built to continouius update this as new work happens, but I do find that this needs to be manually kicked off and edited from time to time. 

[`prototype`](https://github.com/zorn/dotfiles/tree/main/claude/skills/prototype)
: Builds a throwaway prototype to answer a design question about a state model, some logic, or a UI. I love doing this.

[`pull-request`](https://github.com/zorn/dotfiles/tree/main/claude/skills/pull-request)
: Writes a pull request that tells the story of a change (the problem, the fix, and what deserves the reviewer's attention) and then opens it. 

[`research`](https://github.com/zorn/dotfiles/tree/main/claude/skills/research)
: Investigates a question against high-trust primary sources and saves the findings as a Markdown file in the repo. I kick off research agents a lot to help me understand the code patterns of a repo, or even multiple repos of an organization; to look for coding pattern norms in the Elixir open source community, third-party library options or documentation. The research artifact is usually only helpful to me to make a decision or to be referenced during the development of a single epic or issue. I don't like commiting these to a project repo as I don't want agents to try to keep the research note up to date or otherwise get side tracked while searching the repo for varaious terms.

[`tdd`](https://github.com/zorn/dotfiles/tree/main/claude/skills/tdd)
: Guides test-first development and integration tests.

### Human invoked

These skills set `disable-model-invocation: true`, so they only run when I type the slash command myself.

[`/elixir-deps-update`](https://github.com/zorn/dotfiles/tree/main/claude/skills/elixir-deps-update)
: Updates a project's Hex dependencies and opens a pull request that documents every version change.

[`/elixir-security-audit`](https://github.com/zorn/dotfiles/tree/main/claude/skills/elixir-security-audit)
: Runs a full-project security audit of an Elixir or Phoenix app with Hex and Sobelow scans, a manual hunt, and a skeptical second reviewer. Forked from [Paraxial.io](https://github.com/paraxialio/skills).

[`/grill`](https://github.com/zorn/dotfiles/tree/main/claude/skills/grill)
: Interviews me in batched rounds of questions to pressure-test a plan or design before any of it gets built. I run this to talk about issues or small changes. The outcome of those sessions are usually tickets to work on. I also sometimes will `grill` and say `review and update ticket 123` since the state of the system may have changed AND because agents are non-deterministic it sometimes just finds new things to note.

[`/handoff`](https://github.com/zorn/dotfiles/tree/main/claude/skills/handoff)
: Compacts the current conversation into a document another agent session can pick up. This is a Matt skill that I ported but have not used much day to day. I tend to have a session write artifact outcomes as tickets and just end the session there.

[`/retro`](https://github.com/zorn/dotfiles/tree/main/claude/skills/retro)
: Looks back on a coding session, finds where the agent struggled, and proposes changes to its environment so the next run goes better. I've run this a few times and it seems to help but hard to measure the impact of the recommended changes. I still don't have good obseribility into my agent sessions to track costs, performance, etc. so whenever I edit agent skills or tooling it feels very much like I am just ajusting [how I pronounce my spell](https://jawns.club/@zorn/116846854434238987) -- which for things that only impact me I'm fine with. I treat most localized, personal AI tooling to be very fluid. Whenever I am building code for others I am much more concerned about hardening and consistency.

[`/teach`](https://github.com/zorn/dotfiles/tree/main/claude/skills/teach)
: Turns a directory into a multi-session course of cited HTML lessons and learning records. I've been using this to teach me observibility and it worked well. We did a bunch of lessons on general telemetry and then focused on adding [obserbibility to Flick](https://jawns.club/@zorn/117662981077293401). Each lesson is a mix of brief overviews, links to source documents, instructions to edit a project and quizes to evalate your understanding. In my own fork I customized some of the mechanics, such as using browser local storage to save quiz answers for more consist copy answers as markdown to feed back into the agent. You can see Matt demo his origional skill [on YouTube](https://www.youtube.com/watch?v=s5T5oQJcJ6U).

[`/writing-skills`](https://github.com/zorn/dotfiles/tree/main/claude/skills/writing-skills)
: A reference for writing skills and other documents that agents read. Again (similar to `retro`), I often take the suggestions of these even though it is hard to measure. 

## Workflow Skills

[`/wayfinder`](https://github.com/zorn/dotfiles/tree/main/claude/skills/wayfinder)
: Plans work too big for one session as a map of decision tickets on GitHub, resolved one at a time. If I have a big idea or feature I really enjoy using `wayfinder`. How it works is I explain my idea (usually using the voice-to-text tooling) and then it creates a map of tickets (think fog of war for my gamers). This is kind of a discovery map where we will look into the surface area of the problem and possible solution. The map will be filled out through grilling sessions, research, and prototypes. These sessions really shake out sharp edges of the problem, help you figure out not only the happy paths but the unhappy paths. Once you finish the map you have a much stronger understanding of the path you want to take to get this feature working. From there, you run `to-spec` and `to-tickets`.  

[`/to-spec`](https://github.com/zorn/dotfiles/tree/main/claude/skills/to-spec)
: Turns what we already discussed in the conversation into a specification (spec) and publishes it as a GitHub issue. 

[`/to-tickets`](https://github.com/zorn/dotfiles/tree/main/claude/skills/to-tickets)
: Breaks a plan or spec into tracer-bullet tickets, each declaring what blocks it, published as GitHub issues. 

I cribbed `to-spec` and `to-tickets` directly from Matt's workflows. Similar to research, I do not commit the spec to the repo and as such it kind of feels like a throw away artifact to me. I do usually keep the spec on the [parent epic issue](https://github.com/zorn/local_cents/issues/229) in GitHub but it is not something I spend much time with. I spend more time with the tickets. I also (depending on the project) might push the agent to make sure tickets are deliverable individually. Like, if you have a private proof of concept you are working on, you can merge things without much care, but in a production app you might value contious intergration of code changes and do not want to break things while you are on step 2 of 6. You can usually do this via feature flags or other patterns, but something to keep in mind when you are shapping tickets.

[`/implement`](https://github.com/zorn/dotfiles/tree/main/claude/skills/implement)
: Builds an issue (usually souced from a ticket) end to end: branch, test-driven development, review, pull request, and the Copilot feedback loop. This is a core skill I run all the time. My [work version](https://github.com/zorn-rxv/dotfiles/blob/main/claude/skills/implement/SKILL.md) varries a little in that we don't use the GitHub Copiolt PR reviews and so the ordering changes a little. At work I also always have it make draft PRs since I still do read most of the code and really like kicking the tiers in the UI before opening the PR for my teammates to review.

WORK SKILLS `HERE

## Work dotfiles

For my day job, I want isolation, so I have a work specific GitHub account and a work-specific dotfiles repo. The skills are mostly the same but do have work-specific choices to match our tooling and projects. This does have the negative requirement to cross update two repos on occation, but that is a cost I am willing to pay for isolation.


## Prose

HAving my agents write prose (for PR summaries, PR reviews, findings documents, discovery documents)


## CI Guardrails

## Herdr

## Worktrees and Worktrunk

[`/dispatch`](https://github.com/zorn/dotfiles/tree/main/claude/skills/dispatch)
: Launches parallel agents into their own worktrees, one per issue or pull request, then reports on them and cleans up the merged ones.

## Models

Opus 5.5 high -- work pays API token costs. For personal use I have a Claude $100 month plan which worked fine for the most part. If I used Fable for things I'd have to be careful, but with Opus the subscription limits 

How to utilize "extra tokens". I don't for the most part try to token max. Some people feel like they are leaving some productivinty wins on the floor if they let weekly tokens disappear. I don't let that bother me. 

if you do have tokens, maybe run more brower-based UI verification, so security audits, do searches for N+1 queries, missing indexes, missing alt text / acceibility issues, run performance experiemnts for high traffic areas of the app.

I do try to keep my sessions lean and focused. Run /context to see stats, clean memory every so often.

## Future

- More experiments with Pi and local models (work data concerns)
- Cloud agents (not as much for code gen, but maybe regular platform health verification, docs/repo correctness scans, etc.)
