---
document_id: awp-skill-development-standard/skill-core-file-declaration
language: en
publication: public
source_revision: 3
title: "SKILL.md File Standard"
purpose: What goes where inside a Skill folder, how things are named, and how SKILL.md is written
category: Standard
prerequisites: []
see_also:
  - skill-core-development-standard.md
---

# SKILL.md File Standard

> What goes where inside a Skill folder, how things are named, and how `SKILL.md` is written.
> What a Skill should say, where it stops for you and how it is tested are in
> `skill-core-development-standard.md`; this file only covers the files.

## ① Position

This file governs the layout of one Skill folder: the folders and files it may contain, their
names, the frontmatter of `SKILL.md`, the sections of its body, and the step table used when a
stage is split into its own file. A Skill with only `SKILL.md` needs only ④.2 to ④.4.

The format is the open Agent Skills format: a folder with a `SKILL.md` whose frontmatter has a
`name` and a `description`. Everything below adds only what that format leaves open.

## ② Design Philosophy

| Principle | Why |
|-----------|-----|
| One place and one name for each thing; a place exists only when it is used | People, agents and tools know where to look; empty folders and empty sections are noise |
| One kind of thing per place | What is read to learn, what is copied, what is tuned and what is run each have their own folder, so the agent knows how to treat a file from where it sits |
| Load in layers | At startup the harness reads only `name` and `description`; `SKILL.md` is read when the work starts; reference and step files only when needed. Context is shared with everything else the agent does |

## ③ Organization Framework

| Question | Section |
|----------|---------|
| What may a Skill folder contain | ④.1 Folder layout |
| How are Skills and files named | ④.2 Naming |
| What goes in the frontmatter; how to write `description` | ④.3 Frontmatter |
| Which sections does the body have, in which order | ④.4 Entry sections |
| What if a stage is split into its own file | ④.5 Step table and step files |
| Where do settings, references, templates, profiles and evaluation tasks go | ④.6 Supporting folders |
| When does a Skill carry scripts | ④.7 Scripts |
| What never goes into a Skill folder | ④.8 What stays out |

## ④ Section Details

### ④.1 Folder Layout

```text
{skill-name}/              <- folder name = name in SKILL.md
  SKILL.md                 <- the only entry
  references/              <- read to learn or to judge: methods, criteria, samples, decisions.md
  assets/                  <- copied or filled in: templates, prompts to fill, data
  workflow/                <- optional: step files, only when a stage is split out (④.5)
  scripts/                 <- optional: code only this Skill needs (④.7)
  config/default.yaml      <- optional: tunable values
  profiles/_example/       <- optional: a sample profile, when the Skill reads one
  evals/                   <- evaluation tasks
```

| Rule | Why |
|------|-----|
| The root holds only `SKILL.md`, the folders above and an optional `LICENSE`. ❌ No `AGENTS.md`, `CLAUDE.md` or `README.md` at the root | Files that a harness loads automatically become a second entry, and two entries contradict each other |
| A folder exists only when something is in it | An empty folder says nothing |
| `references/` and `assets/` may have one level of subfolders, no deeper | Easy to browse without nesting |
| Every path inside the Skill uses ASCII and forward slashes | It has to work on every system and harness |

### ④.2 Naming

| Object | Rule | Why |
|--------|------|-----|
| Skill name | Lowercase letters, digits and single hyphens, 1 to 64 characters, not starting or ending with a hyphen; equal to the folder name. Your own Skills use four parts: `{prefix}-{domain}-{target}-{action}`, for example `awp-content-trailer-generating` (prefix `awp`, domain `content`, target `trailer`, action `generating`). No version numbers, project names or vague words (`helper`, `utils`) | Harnesses find Skills by name; a predictable name shows owner and job at a glance |
| Third-party Skill | Keep the upstream name | So updates can be matched to the source |
| Upload-restricted names | Skills meant for claude.ai or an API do not use `anthropic` or `claude` in the name | Those platforms reject reserved words |
| Step file | `stepNN-{action}.md`: two digits, a lowercase letter for alternative branches (`03a`, `03b`), the action in kebab case | The step table and readers rely on the number |
| Other files | Lowercase kebab case that says what is inside (`quality-criteria.md`, not `doc2.md`); grouped by topic, not by sequence | The model decides whether to open a file from its name |

### ④.3 Frontmatter

```yaml
---
name: awp-content-trailer-generating
description: Builds a 30-second channel trailer from a channel name, from brand facts to shot prompts. Use when the user says "make a channel trailer", "trailer for my channel" or "promo video". Can stop at shot prompts when no video generator is set up. For a full-length video use a video production Skill instead.
metadata:
  version: "1.0.0"
---
```

| Field | Required | Rule |
|-------|----------|------|
| `name` | Yes | ④.2 |
| `description` | Yes | At most 1024 characters, no `<` or `>`. How to write it: the table below |
| `metadata.version` | Yes for your own Skills | A quoted SemVer string, the Skill's only version record; raise it with every content change |
| `license`, `compatibility` | ⚪ | Open-standard fields. `compatibility` (at most 500 characters) states what the Skill needs to run, such as "needs uv and ffmpeg" |
| `allowed-tools` | ⚪ | Lists only the commands that truly need to run without confirmation, down to the subcommand. It only skips confirmation; it is not a security boundary |
| Harness-specific fields | ⚪ | Allowed, but the Skill must still work without them |

| `description` rule | Why |
|--------------------|-----|
| First sentence: the main use and the three to five ways users most often ask for it. Then the capabilities users will name on their own. Last, the boundary with similar Skills and where to go instead | The harness picks a Skill from this text alone; it is a trigger, not a summary. When the list of Skills is long, descriptions get cut and the first sentence survives |
| Trigger words live only here. When a request was missed, describe the class of request; do not paste in the missed sentence | The body is read only after the Skill is chosen; a pasted sentence fixes that one sentence |
| Everything the Skill does is visible here | The user sees only the name and description |

### ④.4 Entry Sections

The body of `SKILL.md` uses these level-two headings, in this order. Only "How to start" is
required; the others appear when they have something to say.

| Section | What goes in | When |
|---------|--------------|------|
| `## When to use` | Finer boundaries that matter once the Skill is open: when to stop here and use which other Skill | Many boundaries |
| `## How to start` | What to do first; the line `Run folder: ...` saying where this run's outputs go (`Run folder: none` if it writes no files); how to choose among approaches | Always |
| `## What done looks like` | The goal, completion criteria that can be checked, where to stop and deliver; one or two short samples | The goal takes more than one sentence |
| `## Judgment` | How the owner judges this kind of work and what they have rejected; which profile file to read for what varies by brand | The model's default judgment differs from the owner's |
| `## Gotchas` | Facts learned by one mistake, each with its reason | There are any |
| `## Steps` | Order and gates: a few paragraphs, or the step table (④.5) | There is an order |
| `## Inputs and outputs` | The external interface: what it takes and hands over, in what format, where. Other Skills may rely only on this section | It hands over files or other Skills depend on it |
| `## Commands and scripts` | The commands it uses (names only); each file in `scripts/` with what it does | It calls commands or ships scripts |
| `## References` | One reference file per line, with when to read it | There are reference files |

| Rule | Why |
|------|-----|
| The body stays under 500 lines and about 5,000 tokens; the most important things come first | After a long conversation is compacted, harnesses keep only the start of a loaded Skill; a short entry is cheap to re-read when resuming |
| `SKILL.md` is an overview and a table of contents. Detail goes into `references/`, and every pointer says when to read it ("if the API returns anything but 200, read `references/api-errors.md`") | "See references/" says nothing; an unread file costs no context |
| Every reference file is linked directly from the file that loads it (`SKILL.md` or a step file), one level deep | Files reached by a second hop are often read only at the top |
| A section not in the table goes after "How to start" and before "Steps" | The fixed sections stay in the same place in every Skill |
| No change log, dates or users' exact words in the body | History lives in version control; decisions go into `references/decisions.md` |

### ④.5 Step Table and Step Files

Steps live in `SKILL.md` by default (`skill-core-development-standard.md` ④.6 gives the three
cases for splitting a stage out). Once a stage has its own file, `SKILL.md` carries a step table:

```markdown
| Step | Name | File | Needs user |
|---|---|---|---|
| 01 | Intake | `workflow/step01-intake.md` | Brand notes |
| 06 | Publish | `workflow/step06-publish.md` | **Says "publish"** |
```

| Rule | Why |
|------|-----|
| Four columns in this order; one table lists every step file, and the row order is the run order. Every row has a file and every file has a row | The order and the gates are written in exactly one place |
| "Needs user" is empty when the step does not stop. When it stops, it says what the user decides; bold means the user must see the output | The gates are visible in one column |
| A step that stops has a `## User confirmation` section: what to show, what to decide, what happens if the user is away | A gate must be spelled out where it happens |
| `workflow/` holds only step files | Methods and templates belong in `references/` and `assets/` |
| A step file starts with "If you have not read `../SKILL.md`, read it first", then uses only the sections it needs, in this order: Read first, Goal, Input, Method, Done when, User confirmation, Fallback, Handoff. Most need only Method and Done when | Agents reach step files by search; empty sections are noise |

### ④.6 Supporting Folders

| Folder or file | Rule | Why |
|----------------|------|-----|
| `config/default.yaml` | The single file for tunable values: concurrency, batch size, thresholds, rounds, timeouts, model aliases. No secrets, run data, absolute paths, methods or long prompts. The body names the key (`config.retry.max`), not the value. Precedence: what the user says now > profile > `config/default.yaml` > the tool's own default | Changing a machine, a quota or a model touches one file |
| `references/` | Read to learn or judge, samples and counterexamples included. Files over 100 lines start with a table of contents. Split by topic so a question loads only its topic. MCP tools are named in full (`server:tool`) | Samples in a "copy" folder get copied; a table of contents lets the model jump |
| `references/decisions.md` | Long-term decisions: the decision, why, date, who decided | Checked before every change |
| `assets/` | Templates and data that are copied or filled in | Read and copy are different acts |
| `profiles/_example/` | Present only when the Skill reads a profile; same shape as a real one, all paths relative. Real profiles live outside the Skill | A clean machine can still run the Skill by copying the sample |
| `evals/` | Evaluation tasks: input, what to check, the pass line. No results. Details: `advanced/skill-evaluation-review.md` | Results are run data |

### ④.7 Scripts

| Rule | Why |
|------|-----|
| Before writing a script, check whether an existing command does the job. Processing several Skills need goes into your project's CLI or a shared script; `scripts/` holds only what this Skill alone needs | One copy cannot drift |
| Every file in `scripts/` is listed under "Commands and scripts" with what it does and whether it is run or read | Running a script costs no context; reading it does |
| Scripts take no input interactively, can be re-run safely, print one line of JSON, and report success through the exit code. Dependencies are declared inline (for Python, PEP 723) | Subagents and unattended runs cannot answer prompts |
| No secrets or absolute paths in scripts | The folder is shared |

### ④.8 What Stays Out

| Item | Where it goes | Why |
|------|---------------|-----|
| Secrets, tokens, logins | Your credential store or environment variables | Skill folders are copied and published |
| Real profiles | `profiles/` outside the Skill | Same |
| Run outputs, logs, progress, state across runs | The run folder and the state folder (`advanced/skill-run-state-handoff.md`) | Same |
| Virtual environments, `node_modules`, caches | Nowhere; they are rebuilt | They are machine-specific |
| Large media, models | Cloud storage | Version control cannot hold them |
| Change logs | Version control | The version is `metadata.version` |
| Personal data | Nowhere | The Skill may be shared |

## ⑥ Checklist

- [ ] `name` equals the folder name and follows ④.2; `description` follows ④.3 and is under 1024 characters with no angle brackets
- [ ] The root holds only `SKILL.md`, used folders from ④.1 and an optional `LICENSE`
- [ ] "How to start" exists and has the `Run folder:` line; other sections follow the order in ④.4
- [ ] `SKILL.md` is under 500 lines; every reference file is linked from the file that loads it, with when to read it
- [ ] If there are step files: the step table matches `workflow/` one to one, and every step that stops has "User confirmation"
- [ ] Every script is listed under "Commands and scripts"; no secrets, absolute paths or caches anywhere in the folder
- [ ] Passed `../awp-meta-authoring-standard/std-style-language-contract.md`: three-layer language contract / no jargon / formalized spoken wording / faithfulness, clarity, and grace
