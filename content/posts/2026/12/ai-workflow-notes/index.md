---
title: "AI Workflow Notes, December 2026"
date: 2026-12-11T21:30:00-05:00
description: A snapshot of the skills, tools, and habits I use to code with AI today, six months after my last check-in.
pain: AI tooling changes so fast that six-month-old advice already feels stale, and it's hard to see what a working setup looks like today
fix: share a concrete snapshot of my current skills, Herdr and Worktrunk setup, and daily habits, each linked to its source
bob-promise: after reading this you'll have a list of real skills and tools to borrow from, with links to the source of each
tags:
  - ai
  - software-craft
  - elixir
---

About six months ago I wrote [My Notes on Three Years of Coding with AI](/posts/2026/7/three-years-coding-with-ai/), and it feels like a good time to check in. Here is a snapshot of the tools and workflows I use today, along with a list of things I want to try next.

## Skills

In that post I shared that I was using a bunch of [Matt Pocock's skills](https://github.com/mattpocock/skills) and finding value in them. I also mentioned an interest in forking them into my own thing, and that work is done. My [dotfiles repo](https://github.com/zorn/dotfiles) now owns my skills (alongside a bunch of other machine configuration). I like owning the skills. It keeps me more in control and much less susceptible to a third-party injection. I also customize the skills for my own work habits and environments. Matt builds his repo as a tool for others, so there is a lot of structure in it to support, say, different issue trackers, where I might only use GitHub (or something more custom, see below).

### Agent invocable

These are skills the agent can invoke directly, or that a larger workflow invokes. Sometimes I invoke them manually as well.

[`adr`](https://github.com/zorn/dotfiles/tree/main/claude/skills/adr)
: Records a settled architecture decision as a numbered document in `docs/adr/`. I used ADRs long before AI, but with AI I find I write more of them. Historically I preferred the plainer term `decision`, but I use `ADR` now since it carries a lot of industry meaning. ADRs are one artifact of the build process I get real value from committing to the repo. See examples from [Flick](https://github.com/zorn/flick/tree/main/docs/decisions) and [LocalCents](https://github.com/zorn/local_cents/tree/main/docs/adr).

[`codebase-design`](https://github.com/zorn/dotfiles/tree/main/claude/skills/codebase-design)
: A shared vocabulary for designing deep modules, deciding where a seam goes, and making code more testable.

[`diff-review`](https://github.com/zorn/dotfiles/tree/main/claude/skills/diff-review)
: Reviews the diff since a fixed point, usually as a pre-PR check. Each axis runs as its own parallel subagent so one kind of problem can't mask another. Standards checks the repo's coding standards plus a baseline of Fowler code smells. Spec checks the change against the originating issue. Prose checks comments and docs for grammar and length. Tests looks for flaky tests, untested behavior, and slow tests. Two more axes run only when they apply: Database (migration safety, transactions, query performance) and Multi-user (what happens when two people write to the same record at once). The findings come back as a numbered decision list grouped by axis. Each item leads with a colored verdict (🔴 Fix, 🟡 Weigh, or ⚪ Keep) and a one-line reason. The general idea is that I can accept most of them as-is and only respond to a finding I disagree with. I will say something like `7 - we don't need to worry about that race condition`.

[`domain-language`](https://github.com/zorn/dotfiles/tree/main/claude/skills/domain-language)
: Builds and sharpens a project's ubiquitous language by pinning down what each domain term means. My workflow is built to update this continuously as new work happens, but I find it still needs a manual kickoff and some editing from time to time.

[`prototype`](https://github.com/zorn/dotfiles/tree/main/claude/skills/prototype)
: Builds a throwaway prototype to answer a design question about a state model, some logic, or a UI. I love doing this. The prototypes are not simple static HTML. They use a ton of JavaScript to really simulate how the app works.

[`pull-request`](https://github.com/zorn/dotfiles/tree/main/claude/skills/pull-request)
: Writes a pull request that tells the story of a change (the problem, the fix, and what deserves the reviewer's attention) and then opens it.

[`research`](https://github.com/zorn/dotfiles/tree/main/claude/skills/research)
: Investigates a question against high-trust primary sources and saves the findings as a Markdown file in the repo. I kick off research agents a lot: to understand the code patterns of a repo (or even multiple repos in an organization), to look for coding norms in the Elixir open source community, or to survey third-party library options and documentation. The research artifact is usually only helpful to me for making a decision, or as a reference while developing a single epic or issue. I don't like committing these to a project repo, since I don't want agents trying to keep the research note up to date, or getting sidetracked by it while searching the repo for various terms. A GitHub wiki or discussions might be a better home, somewhere they can be shared with others.

[`tdd`](https://github.com/zorn/dotfiles/tree/main/claude/skills/tdd)
: Guides test-first development and integration tests. Rarely called directly but a member of the workflows talked about below.

### Human invoked

These skills set `disable-model-invocation: true`, so they only run when I type the slash command myself.

[`/elixir-deps-update`](https://github.com/zorn/dotfiles/tree/main/claude/skills/elixir-deps-update)
: Updates a project's Hex dependencies and opens a pull request that documents every version change. [My introduction blog post for this skill.](/posts/2026/8/elixir-dependency-update-skill/)

[`/elixir-security-audit`](https://github.com/zorn/dotfiles/tree/main/claude/skills/elixir-security-audit)
: Runs a full-project security audit of an Elixir or Phoenix app with Hex and Sobelow scans, a manual hunt, and a skeptical second reviewer. Forked from [Paraxial.io](https://github.com/paraxialio/skills).

[`/grill`](https://github.com/zorn/dotfiles/tree/main/claude/skills/grill)
: Interviews me in batched rounds of questions to pressure-test a plan or design before any of it gets built. I run this to talk through issues or small changes. The outcome of those sessions is usually issues to work on. Sometimes I also `/grill` and say `review and update issue 123`, since the state of the system may have changed since the issue was written. And because agents are non-deterministic, it sometimes just finds new things to note.

[`/handoff`](https://github.com/zorn/dotfiles/tree/main/claude/skills/handoff)
: Compacts the current conversation into a document another agent session can pick up. This is a Matt skill that I ported but have not used much day to day. I tend to have a session write its outcomes as issues and just end the session there.

[`/retro`](https://github.com/zorn/dotfiles/tree/main/claude/skills/retro)
: Looks back on a coding session, finds where the agent struggled, and proposes changes to its environment so the next run goes better. I've run this a few times and it seems to help, but it's hard to measure the impact of the recommended changes. I still don't have good observability into my agent sessions to track cost, performance, etc., so whenever I edit agent skills or tooling it feels very much like I am just adjusting [how I pronounce my spell](https://jawns.club/@zorn/116846854434238987). For things that only impact me, I'm fine with that. I treat most localized, personal AI tooling as very fluid. Whenever I am building code for others, I am much more concerned about hardening and consistency. I have also [edited my Claude config](https://github.com/zorn-rxv/dotfiles/pull/81) to keep session history longer than 30 days, so future retros can look at longer-term trends.

[`/teach`](https://github.com/zorn/dotfiles/tree/main/claude/skills/teach)
: Turns a directory into a multi-session course of cited HTML lessons and learning records. I've been using this to teach myself observability, and it has worked well. We did a bunch of lessons on general telemetry and then focused on adding [observability to Flick](https://jawns.club/@zorn/117662981077293401). Each lesson is a mix of brief overviews, links to source documents, instructions to edit a project, and quizzes to evaluate your understanding. In my fork I customized some of the mechanics, such as using browser local storage to save quiz answers, which makes for a more consistent "copy answers as Markdown" to feed back into the agent. You can see Matt demo his original skill [on YouTube](https://www.youtube.com/watch?v=s5T5oQJcJ6U).

[`/writing-skills`](https://github.com/zorn/dotfiles/tree/main/claude/skills/writing-skills)
: A reference for writing skills and other documents that agents read. Again (similar to `/retro`), I often take its suggestions even though the impact is hard to measure.

### Workflow skills

[`/wayfinder`](https://github.com/zorn/dotfiles/tree/main/claude/skills/wayfinder)
: Plans work too big for one session as a map of decision issues on GitHub, resolved one at a time. If I have a big idea or feature, I really enjoy using `/wayfinder`. I explain my idea (usually with Claude's voice-to-text tooling), and it creates a map of issues (think fog of war, for my fellow gamers). It's a discovery map: we look into the surface area of the problem and possible solutions. The map gets filled out through grilling sessions, research, and prototypes. These sessions really shake out the sharp edges of the problem and help you find not only the happy paths but the unhappy ones too. Once you finish the map, you have a much stronger understanding of the path you want to take to get the feature working. From there, you run `/to-spec` and `/to-tickets`.

[`/to-spec`](https://github.com/zorn/dotfiles/tree/main/claude/skills/to-spec)
: Turns what we already discussed in the conversation into a specification (spec) and publishes it as a GitHub issue.

[`/to-tickets`](https://github.com/zorn/dotfiles/tree/main/claude/skills/to-tickets)
: Breaks a plan or spec into [tracer-bullet](https://wiki.c2.com/?TracerBullets) GitHub issues, each declaring what blocks it.

I cribbed `/to-spec` and `/to-tickets` directly from Matt's workflows. Similar to research, I do not commit the spec to the repo, so it feels like a throwaway artifact to me. I usually keep the spec on the [parent epic issue](https://github.com/zorn/local_cents/issues/229) in GitHub, but it's not something I spend much time with. I spend more time with the issues. Depending on the project, I might also push the agent to make sure each issue is deliverable on its own. If you are working on a private proof of concept, you can merge things without much care, but in a production app you might value continuous integration of code changes and not want to break things while you are on step 2 of 6. Feature flags or other patterns can help here, but it's something to keep in mind when you are shaping issues.

[`/implement`](https://github.com/zorn/dotfiles/tree/main/claude/skills/implement)
: Builds new work (usually sourced from an issue) end to end: branch, test-driven development, review, pull request, and the Copilot feedback loop. This is a core skill I run all the time. My [work version](https://github.com/zorn-rxv/dotfiles/blob/main/claude/skills/implement/SKILL.md) (I keep a separate dotfiles repo for my day job, more on that below) varies a little: we don't use GitHub Copilot PR reviews at work, so the ordering changes. At work I also always have it open draft PRs, since I still read the code and like kicking the tires in the UI before opening the PR for my teammates to review.

Two skills currently live only in my work dotfiles. They cover that manual testing step, before a draft PR goes to my teammates for review.

[`/to-test-plan`](https://github.com/zorn-rxv/dotfiles/tree/main/claude/skills/to-test-plan)
: Turns a pull request into a manual test plan: a Markdown checklist a reviewer can follow cold in local dev. Every step names the exact link to open, the account to use, and the value to type, and every expected result is a separate **Check** to tick. The skill also carries a list of app quirks a reviewer can't find in the seeds or router, such as which dev login shortcuts exist and where emails land. My new job has some QA people, but they roam, so there is more pressure on me as a developer to validate user behavior. These test plans are a good guide for what to verify, and they help when I am reviewing a PR I am less familiar with.

[`/run-test-plan`](https://github.com/zorn-rxv/dotfiles/tree/main/claude/skills/run-test-plan)
: Works through a test plan in headless Chrome with Playwright, writing the plan first if none exists. It ticks each Check it saw pass, leaves failures unticked with a note, and saves the screenshots the plan names. It then looks at every screenshot to confirm it shows what the Check claims, and fixes wrong wording in the plan itself, like a mislabeled button or a changed flash message. Running an automated test plan adds confidence that a refactor didn't break anything, or that the PR works as expected. Even flipping through the screenshots can sometimes surface concerns. I do get more value by working through the test plan manually when trying to learn and understand a new feature, but this automated option is handy under a tight deadline.

One skill I use that comes with Claude Code (not in my dotfiles) is `/code-review` ([docs](https://code.claude.com/docs/en/code-review-local)). For my own work I tend to run `/diff-review` first (for style) and then `/code-review` (for correctness). 

## Work dotfiles

For my day job I want isolation, so I have a work-specific GitHub account and a [work-specific dotfiles](https://github.com/zorn-rxv/dotfiles/) repo, separate from my [personal dotfiles](https://github.com/zorn/dotfiles). The skills are mostly the same but make work-specific choices to match our tooling and projects. This does mean I occasionally have to update both repos, but that's a cost I'm willing to pay for isolation.

## Prose

Having my agents write prose (for PR summaries, PR reviews, findings documents, discovery documents) is a touchy subject for me. I'm in a better place recently with Opus 5.5 and my own skill nudges to [write to be scanned](https://github.com/zorn/dotfiles/blob/main/claude/CLAUDE.md#write-to-be-scanned), but it's still far from perfect. No doubt I am giving up terseness and clarity for speed when I rely on generated prose. For one-off things that is probably acceptable, but for longer-lived prose I really am better off writing it myself. Even this blog post: I'm typing out the whole thing myself. I use tooling to check my content and suggest grammar changes, but I feel like AI-originated copy is pretty mid.

## PR reviews

When it comes to my peers and their PRs, my general flow is to check out their branch and start a `/code-review`. While that runs, I read through the summary and start browsing the code. If there is UI to test, I launch the server and click around. When the code review agent is done, I tell it to capture those concerns in a draft PR review doc using Markdown and open it in [Zed](https://zed.dev/) for me to read. I tell it to use inline comments and code suggestions where it makes sense. I read and challenge some of the findings and ask the agent to make changes to the draft. I also copy GitHub URLs for selected lines in the PR diff and ask the agent to explain that code, or to add my own suggestions about it to the draft. Then I tell the agent to post the review to GitHub as a comment or an approval. (I used to have it post pending review drafts, but that seemed buggy in GitHub for me.)

I like approving PRs as much as I can, trusting my peers to handle the feedback appropriately. I might only post a comment review when there are changes I'd like to see before it is merged. I avoid GitHub's "Request changes" option, since that puts me personally on the hook to come back and approve the PR, and I'm just as happy if other team members approve, knowing my comments.

## Herdr

{{< figure src="fun-begins.gif" width="25rem" link="false"
   alt="Anakin Skywalker, in a starfighter cockpit headset, grins as a subtitle reads 'This is when the fun begins.'" >}}

When I started using AI more aggressively in spring 2026, I tended to run it inside Cursor sessions, or later in multiple Claude terminals. I would do some concurrent work, but usually spread across different personal projects. Having multiple terminal windows open wasn't awful, but there was room for improvement.

I eventually watched some videos on [Herdr](https://herdr.dev) and gave it a shot. I use the Herdr terminal interface, and it lets me have a single terminal window with multiple sessions going. Herdr is built around creating spaces (for your different projects) and tracking agent progress (across all your shells), similar to [tmux](https://github.com/tmux/tmux/wiki). My personal laptop has spaces for:

- `notebook`: my journaling area that I read through [Obsidian](https://obsidian.md/)
- `dotfiles`: houses my skills and other machine configuration
- `local_cents`: my recent Automerge proof-of-concept project
- `elixir-book-club-website`: the simple HTML page for the [book club](https://elixirbookclub.github.io/website/)
- `flick`: my [RankedVote.app](https://rankedvote.app/) project
- `learn_elixir_observibility`: the repo that houses the `/teach` lessons mentioned above (yes that typo is real and I've kept it for accuracy)
- `mikezornek`: my personal website

Each space can have multiple sessions (via horizontal tabs), and if a session is running an agent, you see its status in the agents overview area.

The Herdr terminal is friendly whether you prefer keyboard shortcuts or the mouse. Internally Herdr runs separate client and server processes, so you can close your terminal window and the sessions keep running. I'm still on the terminal client, but there is a new windowed desktop (and mobile) version that allows some [really crazy and fun customization](https://herdr.dev/gallery/). That is a future learning project for me.

I've been enjoying Herdr, and while the organization habits it enables are helpful, they are not groundbreaking by themselves. For that we need to talk about Worktrunk.

## Git Worktrees and Worktrunk

Early on in learning AI-assisted coding, you should go slow and really try to learn and understand the tools. After a certain level of comfort, you may want to start working on multiple things at the same time, and this can be a real problem.

It starts with simple file-editing isolation. You can't kick off two agents in the same repo root, or the commits get mixed up. A simple approach is multiple copies of your project repo (clone-a, clone-b, clone-c): kick off an agent in each and let them work concurrently. For a simple static HTML project that might work, but for anything of reasonable complexity you will have shared things like databases, or port conflicts when running the web app.

I'd generalize and say there are two approaches: containerization (pure isolation) and git worktrees with special configs (simulated isolation).

Containers are probably the safer and more durable approach, and that investment can likely help with running structured agents in the cloud. I have not done much with this style to date. Instead I've slowly evolved my simulated isolation via git worktrees and a tool called [Worktrunk](https://worktrunk.dev/).

[Git worktrees](https://git-scm.com/docs/git-worktree) isolate files, but not without challenges. Specifically, with an Elixir project, a shared dependency folder or build artifacts folder can get into some weird states when shared across worktrees. Additionally, to actually run an Elixir Phoenix app in isolation, it really needs its own database and ports. This is where Worktrunk comes in. It handles the developer quality-of-life work so I can quickly make a new worktree that duplicates the build and dependency artifacts, clone the database, and picks a random port to run this new space in isolation. I team this up with Herdr, which displays worktrees under the project space. What I end up with is a root space where I keep up to date with main and do general, high-level work. From there I `/dispatch` new worktrees to start an agent on an `/implement` task or a peer PR review. That's a new skill:

[`/dispatch`](https://github.com/zorn/dotfiles/tree/main/claude/skills/dispatch)
: Launches parallel agents into their own worktrees, one per issue or pull request, then reports on them and cleans up the merged ones.

{{< figure src="herdr-worktrees.png"
   alt="A Herdr terminal window. The left sidebar lists seven project spaces, with flick and local_cents each showing a linked worktree for an issue branch, '#368 ballot reminder' and '#318 ofx import'. Below it, an agents list shows five Claude agents across those spaces. The main pane shows a Claude Code session greeting blog readers with ASCII art."
   caption="Herdr with two issue worktrees and five Claude agents running at once." >}}

Parallelizing work is not without it's own mental tradeoffs. As you jump from agent to agent you have to shift your brain a lot and it can be taxing. I tend to use it for the more simple, well shaped work. If I am working through a complex problem, I prefer to stay single threaded in my head.

## CI guardrails

I've [blogged about CI suggestions for AI before](/posts/2026/7/guarding-against-ai-drift/) and won't repeat myself. Some guardrails I've added since that post:

- A [secret scan of the full git history with Betterleaks](https://github.com/zorn/flick/pull/241) in Flick.
- Building the docs with ExDoc and [failing on doc warnings](https://github.com/zorn/flick/pull/250) in Flick.
- [Validating Mermaid diagrams](https://github.com/zorn/local_cents/pull/185) in LocalCents, so a broken one fails the build.
- A custom Credo check that [bans `open_browser` in committed tests](https://github.com/zorn/local_cents/pull/295) in LocalCents.
- A check that [gates net-new Credo and Sobelow skips](https://github.com/zorn/local_cents/pull/296) and edits to guardrail config in LocalCents, so an agent can't quietly turn a check off to get to green.

## Models and Tokens

My daily driver is Opus 5.5 on high effort, with Fable for more complex things. Work pays per-token API costs, and generally I'm not capped, but I try to be responsible. For personal use I have the $100/month Claude plan, which works fine for the most part (to be frank, my side project development has been pretty quiet since starting the full-time job, so the plan is lightly used right now).

What about "extra tokens"? For the most part I don't try to tokenmax. Some people feel like they are leaving productivity wins on the floor if their weekly token limits expire unused. That doesn't bother me. I use the tool while I'm working and avoid having it generate a bunch of stuff for me off hours. I have enough on my plate just using it during work hours.

If you do have spare tokens and want to put them to use, maybe run more browser-based UI verification, do security audits, search for N+1 queries, missing database indexes, or missing alt text and other accessibility issues, or run performance experiments on high-traffic areas of the app.

I try to keep my sessions lean and focused, usually working toward writing an issue or implementing a PR and then closing the session before doing something new. I run `/context` to see stats and understand what is filling up my context. I suspect if you compact context often, you get a lot of drift and noise, though again that's more of a gut feel without proof. I know some people just use the same session forever and claim no problem. 🤷‍♂️

## Tidewave

We have a team license for [Tidewave](https://tidewave.ai/), and I'm starting to tinker with it. I do see my Claude agents using it some. I know some coworkers have used [Tidewave Connect](https://tidewave.hexdocs.pm/vision_mode.html#using-with-tidewave-toolbar-connect) to chain together multiple Phoenix apps that integrate in production, to better validate behavior in local dev.

## Future

A few learning projects on the horizon:

- More experiments with [Pi](https://pi.dev/), the open-source coding harness, and local models. At work we have privacy and regulatory restrictions to be mindful of, and currently I don't let a Claude agent go near production data (though it can hand me SQL to run that returns aggregate counts and totals). I would like to add more tracing to our Grafana and then use Pi and some local models to help analyze that data.
- Cloud agents, not so much for code generation, but maybe for regular platform health checks or docs and repo correctness scans. I'm very invested in my local dev tooling and skills, which are hard to replicate in cloud agents.
- Agent observability (cost, tool use, performance, evaluating different models).
- Adding agent interfaces to my own software, such as a private MCP server for production that is built to intentionally sanitize PII and PHI.
- Expanding test plans to verify UIs in dark and light mode and at different viewport widths.
- More ambitious throwaway branches of big ideas at work, which I've been told to consider. We deploy PRs to review environments, so this could be a way to make more informed versions of my current throwaway prototypes.
- Trying out [Rex](https://www.superlogical.com/), which some coworkers use. I think the big value they get is coordinating agents running on different hardware and/or controlling them from a phone (which I probably won't do).
- Improving my review tooling. I've started [cataloging defects](https://github.com/zorn-rxv/dotfiles/pull/74) I find via my own code review tooling and PR feedback I get from others, so I can improve my review tooling over time. I've also started an [intentional review loop](https://github.com/zorn-rxv/dotfiles/pull/73) of feedback and fixes. The core idea is that follow-up reviews only review the patches from previous feedback. If I just keep rerunning a code review agent over the same PR, it gets very noisy and often wants to fix things out of the PR's scope.

## Final Thoughts

There is a lot here, and I would not expect anyone to start at this level of complexity. My general advice is to start small, with intent on a specific problem you are trying to solve in your software devleopment workflow and just keep evolving little by little. 

I'll also warn you to avoid getting distracted by dev tooling improvements. Find a balance of hour spent per week to improving you tools and actually solving problems for people. Tools need to be a means to an end, and right now the tooling is evovlving very quickly. If you spend too high a ratio working on tools you may find your tooling idea to be surpased by something brand new in two months.

I hope this was helpful. I'd love to hear what is and is not working for you, and what your own plans are for 2027.
