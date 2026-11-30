---
document_id: awp-skill-development-standard/skill-evaluation-review
language: en
publication: public
source_revision: 1
title: "Skill Evaluation and Third-Party Review"
prerequisites:
  - ../skill-core-development-standard.md
see_also:
  - skill-writing-patterns.md
---

# Skill Evaluation and Third-Party Review

> Read this when you test a Skill (new, changed, or after a model change), check whether it gets
> chosen, or bring someone else's Skill into your project. The shared rules are in
> `../skill-core-development-standard.md`.

## ① Position

This file covers how a Skill is judged: evaluation tasks, the with/without comparison, selection
tests, and the review a third-party Skill (or one an agent wrote) passes before it is used.

## ② Design Philosophy

| Principle | Why |
|-----------|-----|
| Judge what is delivered, not the path taken | Checking that certain steps ran in a certain order is rigid and brittle |
| Compare against no Skill | A Skill sits on top of a model; if the model passes without it, the Skill adds nothing |
| Treat outside code as untrusted until read | A Skill can make the model run any code and send any data |

## ③ Organization Framework

| Question | Section |
|----------|---------|
| What goes into `evals/` | ④.1 |
| How to run a comparison | ④.2 |
| Does the Skill get chosen | ④.3 |
| How to bring in a third-party Skill | ④.4 |

## ④ Section Details

### ④.1 Evaluation Tasks

| Rule | Why |
|------|-----|
| Keep at least three tasks taken from real use in `evals/`: the input, what to check, the pass line. Hold some out from tuning, and do not pick the held-out ones by hand | Hand-picked or leaked tasks make the comparison flatter the Skill |
| Write checks that can be seen and counted, judged with evidence. Taste (writing, design) goes to the owner or a blind judge | Two competent judges should reach the same verdict |
| Choose tasks a person also finds hard, for a reason you can name; do not only collect today's model failures | A set built on today's failures is useless after the next model |
| Store tasks only; results (date, model, verdict) go into the Skill's state folder | Results are run data |

### ④.2 The With/Without Comparison

Run it for a new Skill, a change in behavior, a model change, or a change in a tool or platform
the Skill depends on. Do not run it for rewording, moving content, added facts or fixed links.

| Rule | Why |
|------|-----|
| Measure the result without the Skill first, then with it (for a change: old version against new) | Without a baseline there is nothing to compare |
| Run both sides in equally clean sessions: empty working folder, no leftover outputs, no cached logins, no extra global instructions | A dirty environment distorts the baseline |
| Run each side about three times and look at the spread first; an improvement inside the spread does not count | One run includes luck |
| Judge the deliverable: are the files right, do the checks pass, would the owner accept it. The judge does not know which side had the Skill, and the judging model is not the model under test | Knowing biases the verdict; a model grading itself is lenient |
| Drop a check that both sides always pass | It cannot tell good from bad |
| Record time and how much was read, and read the transcript, not only the result | Equally good but twice as slow is a reason to change; circling on useless steps points to a vague or misapplied instruction |
| Run on every model and harness that will use the Skill, the weakest included | Effects change with the model |
| If it passes without the Skill, shrink the Skill or retire it | Capability Skills become unnecessary as models improve; Skills that encode your own way of working last longer |

### ④.3 Selection Tests

| Rule | Why |
|------|-----|
| Prepare three kinds of requests: should use the Skill, should not (mostly near-misses that share keywords), and ambiguous. Check that the harness picks it for the first and not for the second | A good Skill that is not chosen does nothing; a wide one steals triggers |
| When tuning a `description`, use about twenty requests, half each way, and hold some out | Checking only the tuned requests shows only that those sentences were fixed |
| After changing one Skill's `description`, rerun its neighbors' requests | Boundaries move on both sides |
| Once there are many Skills, distinct descriptions matter more than complete ones. When two compete for the same request, write the boundary into both | The harness picks from descriptions alone |

### ④.4 Third-Party Skills

| Rule | Why |
|------|-----|
| Fetch the Skill into a new, empty temporary folder, pinned to a commit or hash. Never install with a command that pulls the latest version automatically | You review one version; an unreviewed update must not slip in |
| Read every file, scripts included, and judge whether what it does matches its name and description. Look for outbound URLs, hard-coded credentials, and instructions telling the model to hide things or bypass safety rules | A Skill can run any code and send any data |
| A static scanner is only a first screen; reading is the review | Scanners miss intent and flag harmless text |
| Never execute fetched code during the review | Running it is the attack |
| Compare it with Skills you already have: will its `description` steal their triggers? | Two Skills for one job fight |
| Keep the upstream name and content unchanged; record source, commit, review date and verdict in one ledger file in your skills folder. Every upstream update is reviewed as a new install | You can trace what you run and match it to the source |
| A Skill written by an agent goes through the same review before it is used | Generated text can carry overreaching instructions too |

## ⑥ Checklist

- [ ] `evals/` holds at least three real tasks with checks and pass lines, some held out
- [ ] The comparison ran in clean sessions on both sides, the judge was blind, and the spread was checked
- [ ] Selection was tested with should, should-not and ambiguous requests
- [ ] Any third-party Skill was pinned, fully read, not executed, and recorded in the ledger
- [ ] Passed `../../awp-meta-authoring-standard/std-style-language-contract.md`: three-layer language contract / no jargon / formalized spoken wording / faithfulness, clarity, and grace
