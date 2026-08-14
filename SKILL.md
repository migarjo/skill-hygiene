---
name: skill-hygiene
description: >-
  Principles for writing and maintaining agent skills (SKILL.md plus bundled references,
  scripts, and assets). Use when creating a new skill, reviewing or editing an existing one,
  writing or tuning a skill description that under- or over-triggers, deciding what belongs in
  SKILL.md versus reference files, auditing a skills library for overlap, sprawl, or staleness,
  or choosing whether guidance belongs in a skill, CLAUDE.md, a slash command, a subagent, or a
  hook. Not for ordinary project docs, READMEs, or code comments.
---

# Skill hygiene

Synthesized (2026-08) from Anthropic's skill-authoring guidance, the official skill-creator,
obra's superpowers writing-skills, Matt Pocock's writing-for-agents, and measured community
experience. Bibliography and the points where those sources disagree: references/sources.md.

## Anatomy and hard limits

A skill is a directory whose entrypoint is SKILL.md; everything else is optional:

    skill-name/
      SKILL.md        required: YAML frontmatter + instructions
      references/     docs loaded into context only when needed
      scripts/        code the agent executes; contents never enter context
      assets/         files copied into output (templates, boilerplate)

Frontmatter limits: name is at most 64 chars, lowercase letters, digits, and hyphens only, and
may not contain "anthropic" or "claude". description is at most 1024 chars, non-empty, no XML
tags. The portable field set is exactly name, description, license, compatibility, metadata,
allowed-tools; any other key breaks packaging or upload outside Claude Code. Claude Code adds
extras worth knowing: disable-model-invocation (user-only invocation; the description leaves
context entirely), user-invocable: false (model-only background knowledge), allowed-tools, and
context: fork (run in a subagent).

Name skills with gerunds or tight noun phrases (processing-pdfs, skill-hygiene). Avoid vague
names (helper, utils, tools) and overly generic ones (data, files).

## Loading levels and budgets

1. Metadata (name + description): always in the system prompt, roughly 100 tokens per skill,
   every session, whether or not the skill fires. A 50-skill library costs about 5k tokens per
   prompt just to exist. Prune descriptions hardest; everyone pays them always.
2. SKILL.md body: loaded when the skill triggers, then resident for the rest of the session.
   Keep it under 500 lines as a ceiling; community budgets are far tighter (under 200 words for
   frequently-loaded skills, under 500 for the rest). Write standing instructions, not one-time
   steps.
3. Bundled resources: zero cost until read or run, so capacity here is effectively unbounded.

Progressive disclosure: SKILL.md is a table of contents with the procedural core inline and
everything else pushed down. The branching test decides placement: inline what every use of the
skill needs; push behind a pointer what only some branches reach. Keep reference files one
level deep from SKILL.md (deep chains get partial head-style reads), link each one directly
with guidance on when to read it, and give any reference file over ~100 lines a table of
contents so a partial read still reveals scope. Make execution intent explicit: "Run x.py to
extract fields" (execute) vs "See x.py for the algorithm" (read).

## The description is the trigger spec

Discovery runs entirely on name + description; the body is invisible until after the decision.

- State when to use it, in the vocabulary a user would actually type: concrete tasks, symptoms,
  file names, command names, error strings. "Helps with documents" is the canonical dead skill.
- Third person always; first or second person breaks discovery.
- Do not summarize the workflow in the description. Tested finding: agents follow a workflow
  summary in the description instead of reading the body, and skip documented steps. Say what
  it covers and when to reach for it, not how it proceeds.
- Include the negative boundary when neighbors exist: "Not for X", "For Y use skill-z instead".
  An over-zealous skill is worse than no skill; disjoint trigger sets between sibling skills
  matter more than any one description's polish.
- Skills currently under-trigger more than over-trigger, so lean slightly pushy, and remember
  trivial one-step requests may not trigger a matching skill at all.
- Put the key use case first: listings are truncated under context pressure.

## Conciseness is correctness

Assume the model is already smart. Every line must change behavior relative to no line; a line
that does not is a no-op paying rent forever. When editing, hunt these by name:

- No-ops: instructions the model already follows by default. Test each sentence: does it change
  behavior? If not, delete it (the "what is a PDF" paragraph).
- Caches: restatements of the environment (package.json scripts, --help output, harness docs).
  They go stale silently; document only what lookup cannot recover, i.e. conventions, reasons,
  gotchas.
- Duplication: the same meaning in two places costs maintenance and inflates its apparent
  importance.
- Sediment: stale layers that accumulate because adding feels safe and removing feels risky.
- Sprawl: too long even though every line is live; fix with disclosure, not deletion.

## Voice and degrees of freedom

Match specificity to fragility. Many valid approaches: prose heuristics (high freedom). One
preferred pattern: template or pseudocode with parameters (medium). Fragile operation where
consistency is critical: exact script, "run exactly this" (low).

Write in the imperative. Prefer explaining why over stacking hard prohibitions: all-caps MUST,
ALWAYS, and NEVER are a yellow flag, and measured experience says they reduce predictability
rather than raise it. Prefer positive targets over negation: steering by prohibition drags the
forbidden behavior into context and makes it more available, not less ("write one-line
comments", not "don't write lengthy comments"). Reserve hard prohibitions for guardrail skills
where the failure is expensive and the temptation to rationalize is real.

## Body content rules

- One default, not a menu. Give a single recommended tool or path plus an escape hatch, not
  "you can use A, or B, or C".
- Concrete input/output examples beat abstract description, same as ordinary prompting.
- No time-keyed instructions ("before August 2025 use the old API"). Document the current
  method only; park deprecated material in a clearly-labeled old-patterns section if history
  genuinely helps.
- Pick one term per concept and stick to it throughout.
- Feedback loops raise output quality more than added prose: run validator -> fix -> repeat,
  with verbose, specific validator errors so the agent can self-correct. For batch or
  destructive work, have the agent produce a machine-checkable plan file, validate it, then
  execute.
- For complex workflows, give a checklist the agent copies into its response and checks off.
- Scripts solve, don't defer: handle their own error cases rather than failing back to the
  agent. No unexplained constants; if you cannot justify the timeout value in a comment, the
  agent cannot either. Never assume packages are installed. If test transcripts show the agent
  writing the same helper repeatedly, bundle it in scripts/.

## Test like code

An untested skill is a guess. The evidence standard: if you never watched an agent fail
without the skill, you do not know the skill teaches the right thing.

- Before writing much, collect real failures: run the task without the skill and keep the
  transcript. Write the minimal skill that fixes those failures; re-run; compare.
- Always test in fresh sessions. Leftover authoring context masks gaps in the written text.
- Test triggering separately from output quality. For triggering, draft should-trigger and
  should-not-trigger prompts; good negatives are near-misses sharing keywords with the skill,
  not obviously irrelevant asks.
- Read transcripts, not just outputs: watch which files the agent reads, promote a reference it
  always needs into SKILL.md, and cut or better-signpost one it never opens.
- Test with every model tier that will run it; what works for a large model may need more
  detail for a small one.
- For an automated loop (with/without benchmarking, description tuning), install Anthropic's
  skill-creator plugin: /plugin install skill-creator@claude-plugins-official.

## Maintenance

Skills rot silently: a degraded skill does not error, it produces slightly worse output.

- Version-control the skills directory.
- Edits do not hot-reload; skills are read at session start, so test changes in a new session.
- Audit periodically: flag overlapping trigger sets (near-duplicate skills are the top sprawl
  finding), skills unused for months, and cache content that drifted from the environment.
  Consolidate near-duplicates into one skill with a parameter; archive rather than delete.
- When a model upgrade lands, re-run the baseline: a skill that existed to patch a capability
  gap may now be a no-op and should go.

## Placement: is a skill even the right home?

- CLAUDE.md / memory: short, always-true conventions. Paid every turn and deprioritized in long
  sessions, so keep it small.
- Skill (model-invoked): a reusable capability the agent should discover on its own, with
  supporting files or scripts.
- Skill with disable-model-invocation (slash command): a workflow always started deliberately,
  especially side-effectful ones (deploy, commit); zero standing context cost.
- Subagent: work whose intermediate output would flood the caller's context.
- Hook: anything that must happen deterministically every time. Instructions cannot guarantee
  behavior; hooks can.
- Nothing: if the environment already answers it (a README, --help, the code), write nothing.
