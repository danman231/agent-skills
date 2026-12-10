# The prompts from "Anthropic Lists 9 Habits That Hold Claude Back"

This is the checklist and the three audit commands from the Strongin AI YouTube video, in the video's order. The checklist is our own short version of the "Adding and removing structure" guidance in Lance Martin's post for Anthropic, "Unhobbling agent harnesses: Common anti-patterns to avoid". Anthropic's original: https://claude.dev/blog/unhobbling-agent-harnesses/. The two example prompts are the ones from the video. The repo's MIT license covers only our own text.

How to use this file: run the audit for your setup first (the three commands below). Then go down the five fixes and check your CLAUDE.md, your skills or your agent's prompts against each one. In the example prompts, put your own task in the [brackets]. Keep everything under "What stays".

## Fix 1: Drop the shouting and raise effort

No prompt for this one.

- Take out IMPORTANT, MUST and CRITICAL in capital letters.
- Set how hard Claude works with effort. It goes from low up to max, and Opus 5.5 starts at medium.
- If the work looks shallow, raise effort before you add another rule.
- Don't script how Claude thinks, like "think out loud" or brainstorming inside special tags.

## Fix 2: Check the finished work once

- Swap "double-check your work" for one check of the finished work, against what done looks like.
- Don't put a reviewer on every step.
- If the check fails, send Claude the specific failure, and put a limit on how many retries it gets.
- In Claude Code, the /goal command can run that final check for you.
- On Sonnet 5.5 or Haiku 5.5, don't delete a double-check line by hand: run the audit, and it can turn it into a specific check.

```text
Done means [the page builds, every link works, and the summary is under 200 words].
```

## The three audit commands

Run claude update first, especially for harness-audit, because it's brand new. Each one reads your files, tells you what it found and where, and proposes changes. Nothing gets applied unless you ask for it.

If you use Claude Code, for your CLAUDE.md and your skills:

```text
claude update
claude
/doctor prompt-audit
```

If you built your own agent on Claude's platform, for its prompts and tool descriptions (run it in the agent's folder):

```text
claude update
claude
/claude-api prompt-audit
```

For that agent's code:

```text
/claude-api harness-audit
```

Anthropic tried the audits on bad habits it added to its own test on purpose, and the cost per ticket came down. Since they planted those habits themselves, take that as an example, not a promise for your setup. Run your own tests before and after, and compare the score and the cost.

## Fix 3: Give the goal, not the steps

- Tell Claude the goal, why it matters and what done looks like, instead of the steps to get there.
- Keep a fixed order of steps only when the order really matters.
- Take out rules that are out of date.
- For the rules you do keep, say when they apply and why.

```text
Goal: [a reply the customer can act on today].
Why: [most of them read it on their phone].
Done when [it answers their question and names the next step].
```

## Fix 4: Offer helpers, don't force them

No prompt for this one.

- Make sub-agents and tools available, not mandatory.
- If a skill says "always use a sub-agent", rewrite it to say when a sub-agent is worth it.
- Let Claude split the work by what each part needs to know, not by fixed roles (like roles that copy your org chart).
- Give Claude general tools with simple interfaces, like a shell or a SQL database, instead of many small tools that overlap.
- Keep a narrow tool when it enforces a boundary, like what the agent is allowed to reach, or when testing shows it helps.

## Fix 5: Show Claude the real limits

No prompt for this one.

- If there's a token or time limit, show Claude the real one, and make it big enough for the job.
- Show it the clock, and tell it whether to finish fast or use what it has.
- A budget that fit an older model can be too small now: Opus 5.5 always uses its built-in thinking, which adds tokens.
- If Claude stops early, name the kinds of stops to avoid, but keep the approvals you need.
- Keep hard limits as a backstop, as long as they aren't too small for the task.

## What stays

- Your guardrails: permission checks, approvals, tests, and that one final check.
- The harness audit has a keep list it won't touch, and a rule like "ask before you delete anything" is a permission gate it never removes. The skill: https://github.com/anthropics/skills/tree/main/skills/claude-api
- A rule in your prompt on its own isn't a real lock. As Yoric put it on Hacker News, when Claude is forbidden from calling a tool, it will often write a script that works around the rule (https://news.ycombinator.com/item?id=50741700). Anything that must never happen needs a lock in your permissions or your code too.
