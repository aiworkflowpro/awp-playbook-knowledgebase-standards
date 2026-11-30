---
document_id: awp-skill-development-standard/skill-composition-calling
language: en
publication: public
source_revision: 1
title: "Skill Composition: Several Approaches and Calling Other Skills"
prerequisites:
  - ../skill-core-development-standard.md
see_also:
  - ../skill-core-file-declaration.md
---

# Skill Composition: Several Approaches and Calling Other Skills

> Read this when a Skill has more than one way of doing its job, or when it relies on another
> Skill. A Skill that does neither can skip this file. The shared rules are in
> `../skill-core-development-standard.md`.

## ① Position

This file covers two things: how one Skill holds several approaches, and how Skills find, rely
on and call each other.

## ② Design Philosophy

| Principle | Why |
|-----------|-----|
| Do not split until you must | One more layer means one more choice and one more handoff |
| Depend only on the interface | Another Skill's private files change without notice; its "Inputs and outputs" section is its promise |
| Use what every harness can do | There is no standard "call a Skill" operation; reading the other Skill's `SKILL.md` and following it works everywhere |
| No cycles | A cycle never finishes |

## ③ Organization Framework

| Question | Section |
|----------|---------|
| One Skill, several approaches | ④.1 |
| How does a Skill find another | ④.2 |
| What may it rely on | ④.3 |
| How does it call it | ④.4 |
| When does part of a Skill become its own Skill, and the reverse | ④.5 |
| Where does content shared by several Skills live | ④.6 |

## ④ Section Details

### ④.1 Several Approaches in One Skill

| Rule | Why |
|------|-----|
| First try one reference file per approach, with `SKILL.md` saying which to read in which situation | The model reads only the one it needs |
| Only when each approach has its own sequence of steps that is run and accepted on its own, and they share material or profiles, give each approach its own sub-folder under `workflow/` with its own step table | Unrelated approaches are separate Skills |
| An approach that differs in one step is a branch of that step (`03a`, `03b`); one that differs only in style or variant is a parameter | Each level of difference has one home |
| Choose the approach from what the user wants delivered and what they already have. If one approach clearly fits, take it; if several fit, pick one and say why at delivery; ask only if the wanted deliverable itself is unclear | Choosing an approach is the agent's decision |

### ④.2 Finding Another Skill

| Rule | Why |
|------|-----|
| Harnesses choose loaded Skills by `description`. Skills that are not loaded are found through your project's skills table in `AGENTS.md` | A Skill no index points to is never found |
| While running, look up a Skill by the job you need done, not from memory | Names change; the index is current |

### ④.3 The Interface

| Rule | Why |
|------|-----|
| A Skill's interface is its "Inputs and outputs" section: what it takes, what it hands over, in which format and where | One place to rely on |
| Other Skills use only what that section lists; they never read its step files or private references | Its internals can change without breaking callers |
| Name each Skill you depend on in one place: where you call it, plus one line in "Inputs and outputs". Boundary sentences ("for X use that Skill") may name others freely | A rename then touches one place, and the call graph can be drawn |
| When a Skill changes its "Inputs and outputs", update every Skill that relies on it in the same change | A changed interface breaks callers silently |

### ④.4 Calling

| Mode | How | Where the called Skill writes |
|------|-----|-------------------------------|
| Hand-off | A finishes, delivers, and tells the user which Skill comes next; the user or an orchestrator starts B, which reads A's output | Each has its own run folder |
| Inline | In one of A's steps, the agent reads B's `SKILL.md`, follows it to the end, and returns to A | Inside A's run folder, in a sub-folder named after B |
| Delegated | A starts a subagent that first reads B's `SKILL.md`, does the work and reports back | Where A's task brief says |

| Rule | Why |
|------|-----|
| Use inline when the user wants to watch and steer each step; delegate when the work produces a lot of intermediate output and only a conclusion matters | Delegation keeps the main context clean but hides the process |
| Read B by its path; do not depend on B being loaded in the harness | Not every Skill is loaded everywhere |
| B's gates still apply. Permission given for A does not pass to B, except that "you decide" for one kind of thing carries over within the run (never for publishing or sending) | The user authorized a specific thing |
| The profile and output language pass down from A to B | One run has one identity |
| If B fails, A stops or follows the fallback written at that step; it does not silently switch to another Skill | Switching Skills is something the user should know |

### ④.5 Splitting and Merging

| Case | Do this |
|------|---------|
| An approach inside one Skill is needed by a second Skill | Move it out into its own Skill: give it a `SKILL.md` with frontmatter and "How to start", move its private references with it, and have the original Skill call it |
| A Skill serves only one other Skill and has no other caller | ⚪ Fold it back into that Skill as an approach |

Before merging several Skills into one, run each one's evaluation tasks against the merged
Skill; merges often break a flow that used to work.

### ④.6 Shared Content

| Rule | Why |
|------|-----|
| A method document used by several Skills has one copy: in one of them, listed under its "Inputs and outputs" as referable, or in a reference-only Skill. Others point to it | Copies drift apart |
| Shared processing goes into a shared script or your project's CLI | One implementation |
| Differences that come only from brand, channel or language go into profiles, not into copies of the Skill | One Skill, many profiles |

## ⑥ Checklist

- [ ] No approach was split into its own sub-folder without its own independently run sequence of steps
- [ ] Every Skill this one relies on is named where it is called and in "Inputs and outputs", and only listed outputs are used
- [ ] No cycle: no Skill calls back into one that called it
- [ ] Passed `../../awp-meta-authoring-standard/std-style-language-contract.md`: three-layer language contract / no jargon / formalized spoken wording / faithfulness, clarity, and grace
