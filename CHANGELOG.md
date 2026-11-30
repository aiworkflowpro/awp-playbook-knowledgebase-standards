# Changelog

All notable changes that affect people using this repository are recorded here.
The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and the
project uses [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.0.0] - 2026-10-19

First public release, tagged `v1.0.0` together with the video tag
`video-knowledgebase-standards`.

### Added

- `standards/`: three standard packages you install into your own project, the meta-standard
  (`awp-meta-authoring-standard`), the prompt standard (`awp-prompt-writing-standard`) and the
  Skill standard (`awp-skill-development-standard`, seven files: a main standard, a file-layout
  standard and four supporting files).
- `template/AGENTS.snippet.md`: a section for your `AGENTS.md` that tells your agent which
  standard to read for which task.
- `prompts/`: every prompt typed on screen, word for word, each with a version for your own
  project. Control runs (prompts 05 and 12) start in an empty folder next to your project so the
  installed standards cannot leak into them.
- `examples/cognitive-discipline/`: the cognitive discipline standard shown on screen and its test.
- `examples/prompt-comparison/`: the A/B run from the video, an eight-part prompt against a
  prompt without the standard, with the audit rubric (expected scores 13/30 and 28/30).
- `examples/channel-trailer-skill/`: the `awp-content-trailer-generating` Skill, configured
  through `config/default.yaml`. Without a video generator it runs in prompts-only mode and stops
  at shot prompts; every run writes to a new `{channel}-{date}-{time}` folder.
- Quick Start and a manual install that are safe to run again: an existing `CLAUDE.md` gets
  `@AGENTS.md` as its first line and an existing `## Standards` section is not duplicated.
- `AGENTS.md` as the single instruction file for agents; `CLAUDE.md` and `GEMINI.md` import it.
- `playbook.yaml` with video, chapter and series metadata.

### Changed

- 2026-11-30: the Skill standard was rewritten for current models. A Skill now holds only what
  the model cannot know (method, gotchas, where to stop for the user), with a fixed place for
  everything; steps live in `SKILL.md` by default, and a stage gets its own step file only when
  it is handed to subagents, resumed on its own, or too long for the entry. Rules that must
  always hold go into scripts and command defaults. Gates sit only before spending, publishing
  or sending, irreversible actions and delivery. New supporting files cover calling other
  Skills, run folders and handoff, evaluation with and without the Skill, third-party review and
  writing patterns; the thirteen earlier supporting files were removed.
- `examples/channel-trailer-skill/` and `prompts/` are unchanged: they are the outputs and the
  words of the recorded run, made with the earlier version of the Skill standard shown in the
  video. Prompt 19 asks for nine step files and a confirmation gate at step 02; the standard
  treats such an explicit request as the user's choice, while its default is a single
  `SKILL.md`.
