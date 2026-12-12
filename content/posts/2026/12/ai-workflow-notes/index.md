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

These are skills the agent can invoke directly or are invoked by a larger workflow. Sometimes I invoke them manually as well.

[`adr`](https://github.com/zorn/dotfiles/tree/main/claude/skills/adr)
: Records a settled architecture decision as a numbered document in `docs/adr/`. I used ADRs long before AI, but with AI I feel like I do write more of them. I histocially prefered the more plan language term `decision` but use `ADR` now since that packs a lot of industry meaning with it. They are one artifact of the build process I get real value commiting to the repo. [Flick](https://github.com/zorn/flick/tree/main/docs/decisions) and [LocalCents](https://github.com/zorn/local_cents/tree/main/docs/adr) examples.

[`codebase-design`](https://github.com/zorn/dotfiles/tree/main/claude/skills/codebase-design)
: A shared vocabulary for designing deep modules, deciding where a seam goes, and making code more testable.

[`diff-review`](https://github.com/zorn/dotfiles/tree/main/claude/skills/diff-review)
: Reviews the diff since a fixed point, usually as a pre-PR check. Each axis runs as its own parallel subagent so one kind of problem can't mask another. Standards checks the repo's coding standards plus a baseline of Fowler code smells. Spec checks the change against the originating issue. Prose checks comments and docs for grammar and length. Tests looks for flaky tests, untested behavior, and slow tests. Two more axes run only when they apply: Database (migration safety, transactions, query performance) and Multi-user (what happens when two people write to the same record at once). The findings come back as a numbered decision list grouped by axis. Each item leads with a colored verdict (🔴 Fix, 🟡 Weigh, or ⚪ Keep) and a one-line reason. The generally idea is I can accept most of them as-is and only respond to a finding I disagree with. I will say something like `7 - we don't need to worry about that race condition`.

[`domain-language`](https://github.com/zorn/dotfiles/tree/main/claude/skills/domain-language)
: Builds and sharpens a project's ubiquitous language by pinning down what each domain term means. My workflow is built to continuously update this as new work happens, but I do find that this needs to be manually kicked off and edited from time to time. 

[`prototype`](https://github.com/zorn/dotfiles/tree/main/claude/skills/prototype)
: Builds a throwaway prototype to answer a design question about a state model, some logic, or a UI. I love doing this. The prototypes are not simple static HTML. They use a ton of JavaScript to really simulate how the app works. 

[`pull-request`](https://github.com/zorn/dotfiles/tree/main/claude/skills/pull-request)
: Writes a pull request that tells the story of a change (the problem, the fix, and what deserves the reviewer's attention) and then opens it. 

[`research`](https://github.com/zorn/dotfiles/tree/main/claude/skills/research)
: Investigates a question against high-trust primary sources and saves the findings as a Markdown file in the repo. I kick off research agents a lot to help me understand the code patterns of a repo, or even multiple repos of an organization; to look for coding pattern norms in the Elixir open source community, third-party library options or documentation. The research artifact is usually only helpful to me to make a decision or to be referenced during the development of a single epic or issue. I don't like commiting these to a project repo as I don't want agents to try to keep the research note up to date or otherwise get side tracked while searching the repo for varaious terms. GitHub wiki or discussions might be a better option to keep them around somewhere they can be shared with others.

[`tdd`](https://github.com/zorn/dotfiles/tree/main/claude/skills/tdd)
: Guides test-first development and integration tests.

### Human invoked

These skills set `disable-model-invocation: true`, so they only run when I type the slash command myself.

[`/elixir-deps-update`](https://github.com/zorn/dotfiles/tree/main/claude/skills/elixir-deps-update)
: Updates a project's Hex dependencies and opens a pull request that documents every version change. [My introduction blog post for this skill.](https://mikezornek.com/posts/2026/8/elixir-dependency-update-skill/)

[`/elixir-security-audit`](https://github.com/zorn/dotfiles/tree/main/claude/skills/elixir-security-audit)
: Runs a full-project security audit of an Elixir or Phoenix app with Hex and Sobelow scans, a manual hunt, and a skeptical second reviewer. Forked from [Paraxial.io](https://github.com/paraxialio/skills).

[`/grill`](https://github.com/zorn/dotfiles/tree/main/claude/skills/grill)
: Interviews me in batched rounds of questions to pressure-test a plan or design before any of it gets built. I run this to talk about issues or small changes. The outcome of those sessions are usually tickets to work on. I also sometimes will `grill` and say `review and update issue 123` since the state of the system may have changed since the issue was built AND because agents are non-deterministic it sometimes just finds new things to note.

[`/handoff`](https://github.com/zorn/dotfiles/tree/main/claude/skills/handoff)
: Compacts the current conversation into a document another agent session can pick up. This is a Matt skill that I ported but have not used much day to day. I tend to have a session write artifact outcomes as issues and just end the session there.

[`/retro`](https://github.com/zorn/dotfiles/tree/main/claude/skills/retro)
: Looks back on a coding session, finds where the agent struggled, and proposes changes to its environment so the next run goes better. I've run this a few times and it seems to help but hard to measure the impact of the recommended changes. I still don't have good observability into my agent sessions to track costs , performance, etc.  so whenever I edit agent skills or tooling it feels very much like I am just ajusting [how I pronounce my spell](https://jawns.club/@zorn/116846854434238987) -- which for things that only impact me I'm fine with. I treat most localized, personal AI tooling to be very fluid. Whenever I am building code for others I am much more concerned about hardening and consistency. I have [edited Claude configs](https://github.com/zorn-rxv/dotfiles/pull/81) to keep history around longer than 30 days to help retro be more informaed in the future for more historic trends.

[`/teach`](https://github.com/zorn/dotfiles/tree/main/claude/skills/teach)
: Turns a directory into a multi-session course of cited HTML lessons and learning records. I've been using this to teach me observibility and it has worked well. We did a bunch of lessons on general telemetry and then focused on adding [obserbibility to Flick](https://jawns.club/@zorn/117662981077293401). Each lesson is a mix of brief overviews, links to source documents, instructions to edit a project and quizes to evalate your understanding. In my own fork I customized some of the mechanics, such as using browser local storage to save quiz answers for more consist "copy answers as markdown" to feed back into the agent. You can see Matt demo his original skill [on YouTube](https://www.youtube.com/watch?v=s5T5oQJcJ6U).

[`/writing-skills`](https://github.com/zorn/dotfiles/tree/main/claude/skills/writing-skills)
: A reference for writing skills and other documents that agents read. Again (similar to `retro`), I often take the suggestions of these even though it is hard to measure. 

## Workflow Skills

[`/wayfinder`](https://github.com/zorn/dotfiles/tree/main/claude/skills/wayfinder)
: Plans work too big for one session as a map of decision issues on GitHub, resolved one at a time. If I have a big idea or feature I really enjoy using `wayfinder`. How it works is I explain my idea (usually using the voice-to-text Claude tooling) and then it creates a map of issues/tickets (think fog of war for my gamers). This is kind of a discovery map where we will look into the surface area of the problem and possible solution. The map will be filled out through grilling sessions, research, and prototypes. These sessions really shake out sharp edges of the problem, help you figure out not only the happy paths but the unhappy paths. Once you finish the map you have a much stronger understanding of the path you want to take to get this feature working. From there, you run `to-spec` and `to-tickets`.  

[`/to-spec`](https://github.com/zorn/dotfiles/tree/main/claude/skills/to-spec)
: Turns what we already discussed in the conversation into a specification (spec) and publishes it as a GitHub issue. 

[`/to-tickets`](https://github.com/zorn/dotfiles/tree/main/claude/skills/to-tickets)
: Breaks a plan or spec into [tracer-bullet](https://wiki.c2.com/?TracerBullets) tickets, each declaring what blocks it, published as GitHub issues. 

I cribbed `to-spec` and `to-tickets` directly from Matt's workflows. Similar to research, I do not commit the spec to the repo and as such it kind of feels like a throw away artifact to me. I do usually keep the spec on the [parent epic issue](https://github.com/zorn/local_cents/issues/229) in GitHub but it is not something I spend much time with. I spend more time with the tickets. I also (depending on the project) might push the agent to make sure tickets are deliverable individually. Like, if you have a private proof of concept you are working on, you can merge things without much care, but in a production app you might value contious intergration of code changes and do not want to break things while you are on step 2 of 6. You can usually do this via feature flags or other patterns, but something to keep in mind when you are shapping tickets.

[`/implement`](https://github.com/zorn/dotfiles/tree/main/claude/skills/implement)
: Builds new work (usually souced from an issue) end to end: branch, test-driven development, review, pull request, and the Copilot feedback loop. This is a core skill I run all the time. My [work version](https://github.com/zorn-rxv/dotfiles/blob/main/claude/skills/implement/SKILL.md) varries a little in that we don't use the GitHub Copiolt PR reviews and so the ordering changes a little. At work I also always have it make draft PRs since I still do read most of the code and really like kicking the tiers in the UI before opening the PR for my teammates to review.

Two skills currently live only in my work dotfiles. They cover that manual testing step, before a draft PR goes to my teammates for review.

[`/to-test-plan`](https://github.com/zorn-rxv/dotfiles/tree/main/claude/skills/to-test-plan)
: Turns a pull request into a manual test plan: a Markdown checklist a reviewer can follow cold in local dev. Every step names the exact link to open, the account to use, and the value to type, and every expected result is a separate **Check** to tick. The skill also carries a list of app quirks a reviewer can't find in the seeds or router, such as which dev login shortcuts exist and where emails land. My new work does not have a dedicated QA person and so there is more pressure to validate user behavior as a dev. These test plans are a good tool to guide me what to verify and can help when I am reviewing a PR I am less familiar with.

[`/run-test-plan`](https://github.com/zorn-rxv/dotfiles/tree/main/claude/skills/run-test-plan)
: Works through a test plan in headless Chrome with Playwright, writing the plan first if none exists. It ticks each Check it saw pass, leaves failures unticked with a note, and saves the screenshots the plan names. It then looks at every screenshot to confirm it shows what the Check claims, and fixes wrong wording in the plan itself, like a mislabeled button or a changed flash message. Running an automated test plan can add confidence that nothing broke with a refactor or the PR works as expected. Even flipping through the screenshot artifacts can sometimes point out concerns.

One skill from Claude (not in my dotfiles) I use is `/code-review` ([docs](https://code.claude.com/docs/en/code-review-local)). I find this is mostly about correctness and not style (I check for and steer my own style through my `/diff-review`). For my own work I tend to run `/diff-review` first and then `/code-review`. I also use `/code-review` when looking at peer's PR.

## Work dotfiles

For my day job, I want isolation, so I have a work specific GitHub account and a [work-specific dotfiles](https://github.com/zorn-rxv/dotfiles/) repo different from my [personal dotfiles](https://github.com/zorn/dotfiles). The skills are mostly the same but do have work-specific choices to match our tooling and projects. This does have the negative requirement to cross update two repos on occation, but that is a cost I am willing to pay for isolation.

## Prose

Having my agents write prose (for PR summaries, PR reviews, findings documents, discovery documents) is a touchy subject for me. I feel like I am in a better place with Opus 5.5 and my own skill nudges to [Write to be scanned](https://github.com/zorn/dotfiles/blob/main/claude/CLAUDE.md#write-to-be-scanned) but it is still far from perfect. No doubt in my mind I am forgoing terseness and clarity for speed when relying on this generated prose. For one off things, that is probably acceptable, but for more long lived prose I really am better off writing it myself. Even this blog post right now, I'm typing out the whole thing myself. I will use tooling to check my content and suggest grammar changes, but I feel like AI-copy is pretty mid.

## PR Reviews

When it comes to my peers and their PRs, my general flow is checkout their branch, start up a `/code-review` and while that runs I'll read through the summary and start browsing the code. If there is UI to test I'll launch the server and click around. When the code review agent is done, I'll tell it to capture those concerns in a draft PR review doc in markdown and open in [Zed](https://zed.dev/) for me to read. I tell it to use inline comment and code suggestions where it makes sense. I'll read and challenge some of the findings and ask the agent to make changes to the draft. I'll copy URLs from the GitHub site to selected code lines in the PR diff and ask the agent to explain code, or add personal suggestions around this code to be added to the draft. I then tell the agent to post the review to GitHub as a comment or approval. (I used to have it post review drafts but that seemed buggy in GitHub for me.)

I like approving as much as I can, trusting my peer to manage the feedback appriopiatly. I might only post a commenting review when there are changes I'd like to see be made before merging. I avoid the GitHub requested changes option, since that puts me personally on the hook to come back and approve the PR and I'm happy just as well if other team memebrs approve, knowing my comments.

## Herdr

![](this-is-where-the-fun-begins-star-wars-3205470308.gif)

When I started using AI more agressively in spring 2026 I tended to run it inside Cursor sessions or later multiple Claude terminals. I would do some concurrent work, but usually spread out accross different personal projects. Having multiple terminal windows open wasn't awful but there was room for improvement. 

I eventually watched some videos on [Herdr](https://herdr.dev) and gave it a shot. For me I use the herdr terminal interface and what it allows me to do is have a single terminal window with multiple sessions going. Herdr specifically is built around creating spaces (for your different projects) and tracking agent progress (accross all your shells) -- similar to [tmux](https://tmux.app/). My personal laptop has spaces for:

- `notebook` - my journaling area that I read through [Obsidian](https://obsidian.md/)
- `dotfiles` - houses my skills and other machine configuration
- `local_cents` - my recent Automerge proof-of-concept project
- `elixir-book-club-website` - the simple html page for [book club](https://elixirbookclub.github.io/website/)
- `flick` - my [RankedVote.app](https://rankedvote.app/) project
- `learn_elixir_observability` - the repo that houses the `/teach` skill artifacts talked about above.
- `mikezornek` - my personal website

Each space can have multiple sessions (via horizontal tabs) and if a session is running an Agent you see its status in the agents overview area.

Herdr terminal is very friendly to people who want keyboard shortcut or use the mouse to interact. Internally Herdr runs seperate client and server processes so you can close your terminal window and the sessions do not stop. I'm still on the terminal client, but there is a new Windowed desktop (and mobile) version that allow you to do some [really crazy and fun customization](https://herdr.dev/gallery/). That is a future learning project for me.

I've been enjoying herdr and while the organization habbits it enables are helpful they are not by themselves ground breaking. For that we need to talk about Worktrunk.

## Worktrees and Worktrunk

Early on learning AI-assisted coding you should go slow, really try to learn and understand the tools. After a certain level of comfort you way want to start to work on multiple things at the same time and this can be a real problem.

It starts with just simple file editing isolation. You can't kick off two agents to work from the same repo root, else all the commits get messed up. A simple approach could be having multiple copies of your project repo (clone-a, clone-b, clone-c). Kick off agents in each and let them work concurrently. For a simple static html thing that might work but for anything of reasonable complexity you will have shared things like databases or port conflicts when running the web app.

I'd generalize and say there are two approaches one can take, containorization (pure isolation) and git worktrees with special configs (simulated isolation). 

Containers are probably the more safe and durable of the approaches, and any such investment can likely help with the idea of running structured agents in the cloud. I have not done much with this style to date. Instead I've slowly evolved my simulated isolation via git worktrees and a tool called [Worktrunk](https://worktrunk.dev/).

Using git worktrees you can kind of isolate files but it is is not without its challenges. Specificially with an Elixir project a shared dependency folder or a build artifacts folder can get into some wierd states when shared accross worktrees. Additionally to actually get an Elixir Phoenix app to run in isolation it really needs its own database and ports -- this is where I utilize Worktrunk. It helps me with quality of life things to make sure I can quickly make a new worktree space that quickly duplicates the build and dependency artifacts, the database and generate a random port to build in isolation. I team this up with Herdr which displays worktrees under the project space. What I end up with is a root space where I keep up to date with main and do general high level work and then `/dispatch` new worktrees to start a new agent on an `/implement` tasks or a peer PR review. New skill:

[`/dispatch`](https://github.com/zorn/dotfiles/tree/main/claude/skills/dispatch)
: Launches parallel agents into their own worktrees, one per issue or pull request, then reports on them and cleans up the merged ones.

![](herdr-sample.png)

## CI Guardrails

I've [blogged about this in the past](https://mikezornek.com/posts/2026/7/guarding-against-ai-drift/) and I won't repeat myself. Some things I've done since that post:

- Some examples from Flick and LocalCents.

## Models

My daily driver is Opus 5.5 high and then Fable for more complex things. Work pays per API token costs and generally speaking I am not capped, but try to be responsible. For personal use I have a Claude $100 month plan which works fine for the most part (and to be frank, my side project development has been pretty quiet since starting the full time job so the sub is lightly used right now).

How to utilize "extra tokens". I don't for the most part try to tokenmax. Some people feel like they are leaving some productivinty wins on the floor if they let weekly tokens limits disappear without use. I don't let that bother me and try to use the tool while I'm working and avoid have it generate a bunch of stuff for me to off hours. I feel like I have enough on my plate just using it during work hours.

if you do have tokens and want to do something, maybe run more brower-based UI verification, so security audits, do searches for N+1 queries, missing indexes, missing alt text / acceibility issues, run performance experiemnts for high traffic areas of the app.

I do try to keep my sessions lean and focused, usually work towards building an issue or implimenting an issue. Run `/context` to see stats, and `/clear` memory every so often. I feel like if you are compacting context often you get a lot drift/noise -- though again that is more gut without proof. I know some people just use the same session forever.

## Tidewave

We have a team license and I'm starting to tinker with it. I do observe my Claude agents using it some. I know some coworkers have used the [Tidewave Connect](https://tidewave.hexdocs.pm/vision_mode.html#using-with-tidewave-toolbar-connect) to chain together multiple Phoenix apps that are built to intergrate in production to better validate behavior in local dev.

## Future

A few learning projects on the horizion

- More experiments with Pi and local models. At Work we have privacy and regalatory restrictions to be mindful of and currently I don't let a Claude agent go near production data (though it can hand me sql reads to run to product aggorgate counts and totals). I would like to add more tracing to our Grafana and then use pi and some local models to help analyize that data. 
- Cloud agents (not as much for code gen, but maybe regular platform health verification, docs/repo correctness scans, etc.). I feel very invested in my local dev tooling and skills which are hard to replicate in cloud agents.
- Agent observibility (cost, tool use, performance, eval different models)
- Start adding agent interfaces in my own software. A private MCP for production that is built to intentionally sanatize PII and PHI.
- Might be helpful to expand test plans to verify UIs in dark and light mode, at different viewport widths.
- I've been told to consider doing more ambitious throw away branches of big ideas at work. We release PRs to review enviornments and so it could be a way to do more informed versions of my current throw away prototypes. 
- I have coworkers using [Rex](https://www.superlogical.com/) and I want to try it out. I think the big value they get is cordinating agents running on different hardware and/or controlling them from your phone (which I prob won't do).
- I've started [cataloging defects](https://github.com/zorn-rxv/dotfiles/pull/74) I find via my own code review tooling and PR feedback I get from others so I can overtime improve my own review toolings. I also have started an [intentional review loop](https://github.com/zorn-rxv/dotfiles/pull/73) of feedback and fixes -- with the core idea, those secondary reviews only review the patches from previous feedback. If I just keep rerunning a code review agent over the same PR, it can get very noisy and often want to fix things out of scope of the PR.
-
