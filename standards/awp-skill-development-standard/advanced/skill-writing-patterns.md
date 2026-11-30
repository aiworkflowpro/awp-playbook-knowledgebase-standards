---
document_id: awp-skill-development-standard/skill-writing-patterns
language: en
publication: public
source_revision: 1
title: "Skill Writing Patterns (Reference)"
prerequisites:
  - ../skill-core-development-standard.md
see_also:
  - skill-evaluation-review.md
---

# Skill Writing Patterns (Reference)

> Reference, not binding. The rules are in `../skill-core-development-standard.md` and
> `../skill-core-file-declaration.md`; this file shows how to write a good body, how to convert an
> old Skill, and how to brief a subagent. Use what helps. The only test is whether the Skill
> delivers better work.

## ① Position

Worked examples and techniques for the body of a Skill. Nothing here is required.

## ② Design Philosophy

| Principle | Why |
|-----------|-----|
| Show, do not prescribe | A pattern helps when it fits the task and hurts when it is applied everywhere |
| Thin by default | Compact Skills help most; exhaustive ones barely help at all (see ④.1) |

## ③ Organization Framework

| Topic | Section |
|-------|---------|
| Why thin works | ④.1 |
| Before and after | ④.2 |
| A sample entry | ④.3 |
| Patterns by task | ④.4 |
| Converting an old Skill | ④.5 |
| Briefing subagents | ④.6 |
| Rare but real mistakes | ④.7 |

## ④ Section Details

### ④.1 Why Thin Works

| Finding | Source |
|---------|--------|
| By length of `SKILL.md`, compact and standard Skills raised pass rates by 19.0 and 21.5 points, detailed ones by 14.5, exhaustive ones by 0.7 | SkillsBench |
| Skills a model generated for itself did worse than no Skill; Skills curated by a person with real material helped | SkillsBench |
| Most efficiency losses caused by Skills are excess process: needless verification and heavy procedures | Agent Skills Can Be Harmful |
| A Skill written for an older model often over-specifies for a newer one and lowers output quality | Anthropic prompting guidance for current models |

### ④.2 Before and After

| Before | After | Why |
|--------|-------|-----|
| Every step opens with "Read the previous step's output first" | Delete it | The same line everywhere carries no information |
| "CRITICAL: the default is A4, NOT Letter" | "Pages default to A4. For Letter, set `page.size` in the config" | Keep the rule, drop the shouting, add what to do |
| "Run `git log` to find the commit, then `git checkout -b`, then `git cherry-pick`..." | "Apply this commit on a clean branch. Resolve conflicts by the original intent. If it will not apply cleanly, say why" | Goal and constraints survive a changed situation; scripted steps do not |
| "Call `render --count 4 --size 1080 --style flat`" | "Render stills with `render`; check its options when needed" | Copied parameters go stale |
| "Use model X-4.6 for screening" | "Screening is high volume and easy to judge, so use a cheap, fast model (`config.models.screen`)" | Model names change within months |
| "Strictly follow every rule below, never..." | "Paid voice-over runs once for the whole piece, after the owner says 'voice it'. Reason: it spends a large amount of credit at once and cannot be refunded" | A reason handles cases you did not write |
| A preflight step file with six sections that runs one check | One line in "How to start": run the preflight script and fix what it reports | The script checks and reports |

### ④.3 A Sample Entry

An illustration, not a template.

```markdown
---
name: awp-content-narration-writing
description: Writes narration for explainer and tutorial videos through to the final draft, including a teleprompter page. Use when the user says "write the narration", "voice-over script" or "teleprompter". To review an existing draft only, use a review Skill.
metadata:
  version: "1.0.0"
---

# Write Narration

## How to start

Run `scripts/preflight.py` and fix what it reports. Ask first whether the narration will be AI
voice or self-recorded; that decides the last stage.
Run folder: the video's project folder; without a project, a new folder per run named with the
date and the video title.

## What done looks like

The title's promise is kept from start to end; the backbone (stance, why of each step, closing
line) comes from the owner's own words; a session that did not write it has reviewed it.
Deliver at that point, no extra rounds.

## Judgment

Match the voice in the owner's profile (`profiles/<owner>/voice.md`) and the good passages they
wrote themselves, not a list of rules.

## Gotchas

- Paid voice-over charges per full script in one go and cannot be refunded.
- The reference search often returns nothing for a new channel; then search similar good scripts
  instead. An empty result is not an error.

## Steps

Topic and promise, material, interview, draft, review, polish, final, handoff. Skip what is
already in hand. Voice-over waits until the owner says "voice it", once for the whole script
(stricter than the general budget because one run spends a lot at once).

## References

| When | Read |
|------|------|
| Setting language and length | `references/language-and-length.md` |
| The owner records the voice themselves | `references/self-recorded.md` |
```

### ④.4 Patterns by Task

| Pattern | Use when |
|---------|----------|
| Steps and checklist | Steps depend on each other or carry checks that must not be skipped; for long ones, a checklist to tick |
| Self-check loop | Quality matters: do, check, fix, check again, move on only when it passes. If several rounds get no closer, stop and hand it to the user with what was tried |
| Plan, then execute | Batch or destructive work: write a plan file, validate it against the real data with a command, execute only after it passes; make validation errors specific |
| Output template | A fixed format is needed. Say "copy exactly" where it must match and "default format, adapt it" where it may change |
| Conditional branch | Cases must be told apart at the start: write the decision point first, then which section or file each case uses |
| First try failed | Tool Skills: a table of symptom, cause, next step. This is the part of a tool Skill that gets re-read most |

Give a default, not a menu:

```text
Bad:  You can extract text with A, B, C or D...
Good: Extract text with A. For scanned pages that need OCR, use D.
```

Write a reusable method, not one answer:

```text
Bad:  Join orders and customers on customer_id, filter region = 'EMEA', sum amount.
Good: 1. Read references/schema.yaml to find the relevant tables
      2. Join on the _id foreign-key convention
      3. Turn the conditions the user named into filters
      4. Aggregate numeric columns as needed and return a table
```

What to do when the first try fails:

```text
| Symptom                                   | Cause                           | Next step                           |
|-------------------------------------------|---------------------------------|-------------------------------------|
| connect says no browser found             | No account selected first       | Run accounts, then connect          |
| Upload exits after 30 s, file incomplete  | One-shot upload ignores big files | Use the resumable upload; check every 5 minutes |
```

How to treat what you hit:

| What happened | Do this | Why |
|---------------|---------|-----|
| A command fails with only "error" and the model keeps retrying | Change the command to report the cause and the next step | What code can prevent should not take the model's attention |
| An output went to the wrong folder once | Do not record it | A one-off slip |
| An API returns 200 on failure | Record it as a fact | The model cannot tell from the environment |
| "Remember to check spelling" | Do not record it | The model does it anyway |

### ④.5 Converting an Old Skill

Convert a Skill around the next run that really uses it.

| Step | What to do |
|------|------------|
| 1 | Read the entry, step files and required reading. List what must not be lost: the owner's stance, gates, rules born from incidents, real gotchas, entry commands, and where each was. Put rows of warnings through the gotcha test one by one |
| 2 | Put the rest through the three questions. Mark as removable what the model already knows, what repeats at every step, and what exists only to fill a section |
| 3 | Write the new entry and put each item in its place. Fold steps back into a few paragraphs; keep a step file only in the three cases of the main standard ④.6 |
| 4 | Replace copied parameters, model names, paths and brand names with what is fetched at run time |
| 5 | Check every item on the must-not-lose list is still there; run old and new once each on the same real task and compare |

Only delete, move and merge. If you want to add new method, stop and ask whether this Skill's
own experience produced it. If the comparison is lost, keep the original wording for that part
and record why in `references/decisions.md`. A long Skill full of real knowledge may stay long;
it just loses the shell.

### ④.6 Briefing Subagents

| Do | Why |
|----|-----|
| Write four things: the goal; what exists and what is ruled out; the boundary (what it decides, where it stops and asks); what to return and where. The return format says what was not done and where it got stuck | It knows only the brief; the return format is also its stop condition |
| Save the brief as a file before dispatching, with full paths | It can be traced and re-sent |
| Give the goal and the feel you want, with few constraints | Tight rules make every piece look the same |
| Point to the principles file, not the user's exact words | Exact words get executed literally |
| Check the evidence before adopting what comes back | Its mistakes come in the same confident tone as its findings |
| Do not dispatch what one session can finish | Several agents cost several times one |

### ④.7 Rare but Real Mistakes

| Mistake | Problem |
|---------|---------|
| Having the model invent a Skill from nothing | You get a generic procedure |
| Giving every Skill every section to look complete | The shell is complete, the content is not |
| Writing one task's details (a title, a date, the user's words) into the body | Wrong as soon as the task changes |
| One Skill holding a dozen unrelated jobs | It cannot be chosen accurately or read in full |
| Scripting a conversation ("ask exactly two questions, one at a time") | The model recites it without listening |
| Using words to guarantee what must always hold | Put it in code, or accept that it will sometimes fail |

## Sources

- SkillsBench: <https://arxiv.org/abs/2602.12670>
- Agent Skills Can Be Harmful: <https://arxiv.org/abs/2608.11888>
- Agent Skills best practices: <https://agentskills.io/skill-creation/best-practices>
- Anthropic, demystifying evals for AI agents: <https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents>
