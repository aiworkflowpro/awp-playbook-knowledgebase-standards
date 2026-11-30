---
document_id: awp-skill-development-standard/skill-run-state-handoff
language: en
publication: public
source_revision: 1
title: "Skill Runs: Output Folders, Handoff, Credentials and Feedback"
prerequisites:
  - ../skill-core-development-standard.md
see_also:
  - ../skill-core-file-declaration.md
---

# Skill Runs: Output Folders, Handoff, Credentials and Feedback

> Read this when a Skill writes files, spans more than one session, uses credentials, or passes
> the user's feedback on to subagents. A Skill that answers in one session and writes nothing can
> skip it. The shared rules are in `../skill-core-development-standard.md`.

## ① Position

This file covers what one run produces and how it is kept: where outputs go, how work is handed
over and resumed, where state lives between runs, how credentials are handled during a run, and
how the user's feedback travels down to subagents.

## ② Design Philosophy

| Principle | Why |
|-----------|-----|
| Run data never enters the Skill | Skill folders are copied and shared |
| State lives in files, not in a format | What carries work across sessions is versioned output plus one handoff note; a fixed per-step form goes unwritten |
| Another machine can pick it up | Runs span days and machines |
| Only forward | Every revision is a new version; nothing is overwritten, so you can compare and go back |

## ③ Organization Framework

| Question | Section |
|----------|---------|
| Where does a run write | ④.1 |
| How is work handed over and resumed | ④.2 |
| Where does state between runs live | ④.3 |
| How are credentials used | ④.4 |
| How does user feedback reach subagents | ④.5 |

## ④ Section Details

### ④.1 Run Folder

| Rule | Why |
|------|-----|
| "How to start" has one line `Run folder: ...` that says where this run writes: the project's own folder when the output belongs to a project, otherwise a new folder per run named with date, time and a short task name | The agent knows where to write before it starts; one naming scheme makes runs easy to find |
| One user task, one run folder; further rounds of feedback add new versions in the same folder | The whole story of one task sits in one place |
| Create the folder when the first file is written, not during preflight | A run that fails preflight leaves no empty folder |
| Scratch work (downloads, test renders, throwaway screenshots) goes to a temporary folder; anything delivered or worth keeping is copied into the run folder before delivery | Temporary folders get cleaned and other machines cannot see them |
| A research note and its evidence share one run folder: the note at the top, raw data and scripts in `evidence/` | Someone else can recompute the result |
| Finished work that others will read for a long time is copied (not moved) to its permanent home; the run folder keeps the original | The record and the current version each stay in one place |

### ④.2 Handoff and Resuming

Work finished in one session needs no state file. Work that moves across sessions, machines or
people keeps its state in the run folder.

| Rule | Why |
|------|-----|
| Every version of an output is its own file (`script-v3.md`, `plan-v2.md`) | The next person sees how far it got; a redo does not destroy the last result |
| When the work is handed on, write `handoff.md` at the root of the run folder, one per run, updated as you go: what is done, what was delivered (with paths), what is weak or undecided, what to do next, what the user decided (including permissions and spending limits) | A free-form note is what actually carries work across sessions |
| Permissions and limits the user gives during a run ("don't wait for me tonight", "cap at 100 credits") are written into `handoff.md` immediately | Conversation memory is compacted; files are not |
| Briefs and handoffs use full paths, never "the same folder" | Pasted into another session, "the same folder" points nowhere |
| A step is done when its output is on disk, not when the chat says so | Only files reach the next session and other machines |
| To resume: read the newest outputs and `handoff.md`, re-run preflight if external services may have changed, and continue from there. Do not recreate the folder, re-ask settled questions or redo finished parts. After the conversation is compacted, resume the same way and re-read the part of `SKILL.md` in use | Resuming is not restarting |
| Check that running subagents are still alive before waiting on them | Do not wait for a report that will never come |
| If the Skill changed since the run started, continue from the latest output under the new Skill and say so at delivery | Past runs are records and are not rewritten |

### ④.3 State Between Runs

| Rule | Why |
|------|-----|
| What one Skill must remember across runs (dedup lists, items already seen, counters, run history, baselines) lives in one fixed folder per Skill, outside the Skill and outside any single run folder | It survives every run and every machine can find it |
| Conclusions that several Skills of one production line read (benchmarks, audience notes, voice files) live in that line's profile, not in one Skill's state | A profile holds current conclusions; state holds one Skill's working record |
| Paths are written as a root plus a relative path, never as one machine's absolute path | The same handoff note resolves on every machine |

### ④.4 Credentials

| Rule | Why |
|------|-----|
| The Skill names the service it needs; the value comes from your credential store or environment, never from a file in the Skill | One lookup order, no secrets in shared folders |
| Secret values never appear in the run folder, the handoff note, a subagent's brief or any report | These are read by others |
| When output must show a key, show only the last four characters; hide tokens and session data completely | Logs and pages get shared |
| On a 401 or 403, stop and tell the user; do not retry in a loop | Repeated failures can get an account locked |
| After a credential is rotated, re-run preflight before resuming | Cached checks are no longer valid |

### ④.5 User Feedback

| Rule | Why |
|------|-----|
| When work is handed to subagents or other sessions, record the user's feedback word for word in `handoff.md`, with time and scope (whole task, one step, one item) | The exact words are the source and must not be lost |
| The main agent writes the principle behind each piece of feedback into a principles file in the run folder (principle, why, which remark it came from). Briefs and later steps refer to the principles, not the exact words | Exact words carry the object of the moment and get executed literally; a principle carries the judgment |
| Check each principle: does it still hold in another project? If it names a specific object, metaphor or technique, rewrite it as the standard behind it | Specifics get copied mechanically |
| One remark is the result the user wanted that time, not "always". Corrections of style and voice are kept as the user's own good and rejected examples, not rewritten as rules | A remark turned into a hard rule makes the next piece stiff |
| When the user says "do it this way from now on", the owner records it in `references/decisions.md`; changes to behavior or style follow "Change during a run" in `../skill-core-development-standard.md` ④.8 | A lasting decision must outlive the run without becoming a rule applied everywhere |

## ⑥ Checklist

- [ ] "How to start" has the `Run folder:` line, and nothing delivered is left only in a temporary folder
- [ ] Work that crosses sessions keeps versioned outputs and one `handoff.md` with permissions and limits written down
- [ ] No secret value appears in the run folder, briefs or reports
- [ ] Feedback passed to subagents goes as principles with their source, not as copied exact words
- [ ] Passed `../../awp-meta-authoring-standard/std-style-language-contract.md`: three-layer language contract / no jargon / formalized spoken wording / faithfulness, clarity, and grace
