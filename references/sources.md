# Sources and disagreements

Research snapshot 2026-08-14. Read this when you need to attribute a rule, weigh two sources
against each other, or go deeper than SKILL.md.

## Contents

- Official Anthropic sources
- Community sources
- Where the sources disagree
- Installable alternatives to this skill

## Official Anthropic sources

- Skill authoring best practices (the canonical hygiene document):
  https://platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices
  Degrees of freedom, "the context window is a public good", "Claude is already very smart",
  third-person descriptions, gerund naming, sub-500-line bodies, references one level deep,
  TOCs in long reference files, no time-keyed content, consistent terminology, feedback loops,
  plan-validate-execute, script rules (solve don't defer, no voodoo constants), eval-first
  development, the Claude A / Claude B loop, testing across model tiers, and the explicit
  anti-pattern list.
- Agent Skills overview (loading levels, ~100 tokens metadata, limits):
  https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview
- Claude Code skills doc (frontmatter extensions: disable-model-invocation, user-invocable,
  allowed-tools, context: fork, paths, dynamic injection; the 1536-char listing truncation and
  1%-of-context listing budget; fresh-session baseline advice):
  https://code.claude.com/docs/en/skills
- Engineering blog, "Equipping agents for the real world with Agent Skills" (progressive
  disclosure rationale, scripts as deterministic tools, treat installing a skill like
  installing software):
  https://www.anthropic.com/engineering/equipping-agents-for-the-real-world-with-agent-skills
- skill-creator announcement, "Test, measure and refine agent skills" (capability-uplift vs
  encoded-preference framing; evals tell you when a model upgrade obsoletes a skill):
  https://claude.com/blog/improving-skill-creator-test-measure-and-refine-agent-skills
- anthropics/skills repo, especially skills/skill-creator (eval loop: with/without-skill
  benchmark runs, blind A/B comparison, description tuning via should/should-not-trigger hit
  rates; "pushy descriptions" advice; "all when-to-use info goes in the description, not the
  body"; explain-the-why over all-caps MUSTs):
  https://github.com/anthropics/skills
- Portable spec: https://agentskills.io/specification

## Community sources

- Simon Willison, "Claude Skills are awesome, maybe a bigger deal than MCP" (mental model and
  token economics of skills vs MCP): https://simonwillison.net/2025/Oct/16/claude-skills/
  and "Agent Skills" on the open standard: https://simonwillison.net/2025/Dec/19/agent-skills/
- Jesse Vincent (obra), "Skills for Claude!": https://blog.fsck.com/2025/10/16/skills-for-claude/
  Source of two tested findings adopted in SKILL.md: descriptions must carry triggering
  conditions rather than a process summary (agents follow the summary and skip the body), and
  skills need failing-test-first development (RED-GREEN-REFACTOR with pressure scenarios run
  by fresh subagents).
- Matt Pocock, writing-for-agents skill:
  https://github.com/mattpocock/skills/tree/main/skills/productivity/writing-for-agents
  Source of the pruning vocabulary (no-ops, caches, sediment, duplication, sprawl), context
  load vs cognitive load, context pointers, the branching test for disclosure, positive
  targets over negation, and completion criteria (clarity + demand).
- Quinton Wall, "Best practices to make Claude Code skills token-efficient" (measured: trimming
  descriptions saved ~20% standing cost; moving detail to references cut per-trigger cost
  32-60%; deleting a skill that duplicated the harness saved 835 tokens; net 27% cheaper and
  46% faster on an identical task):
  https://www.quintonwall.com/writing/best-practices-to-make-claude-code-skills-token-efficient
- Justin Johnson, "Pruning Your AI Agent Skills Library" (library grew 33 -> 87 skills in three
  months; six meeting skills with 70%+ overlap consolidated to three; quarterly audits; found
  aggressive MUST/NEVER phrasing reduced predictability):
  https://ai.rundatarun.io/ai-development-agents/pruning-your-ai-agent-skills-library
- Dik Rana, "Agent Evals: A Test Suite for Your Claude Code Setup" (deterministic trigger
  precision/recall over labeled prompts in clean sessions; descriptions that summarize behavior
  instead of listing conditions scored ~50%):
  https://dikrana.dev/blog/claude-code-agent-evals/
- Alexander Opalic, "Claude Code Customization" (the CLAUDE.md vs command vs skill vs subagent
  placement matrix; CLAUDE.md context drift in long sessions):
  https://alexop.dev/posts/claude-code-customization-guide-claudemd-skills-subagents/
- Istvan Hoka, "Turning Codebase Antipatterns into Claude Skills" ("an over-zealous skill is
  worse than no skill at all: define what NOT to apply it to"):
  https://ihoka.me/blog/2026/03/06/turning-antipatterns-into-claude-skills.html
- impactaky, "Why Intended Skills Don't Fire" (the skeptic's report: overlapping trigger
  vocabulary caused the wrong skill to fire; fell back to explicit invocation):
  https://medium.com/@taki4416/why-intended-skills-dont-fire-an-anti-pattern-in-claude-code-skill-a8c5230a9a5e
- responseawareness, "Scaling Claude Code Skills Without Burning Context" (the metadata-tax
  math: ~100 tokens per skill, every prompt):
  https://responseawareness.substack.com/p/scaling-claude-code-skills-without

## Where the sources disagree

SKILL.md takes a position on each of these; the disagreement is recorded here so the position
can be revisited.

- Prohibition style. superpowers writing-skills bulletproofs guardrail skills with hard
  prohibitions and rationalization tables; Johnson measured MUST/NEVER phrasing reducing
  predictability; Pocock argues negation makes the forbidden behavior more available; Anthropic
  sits between (explain why; escalate to MUST only when restructuring fails). Position taken:
  positive targets and explained reasoning by default, hard prohibitions reserved for expensive
  guardrail failures.
- Description content. Anthropic: what it does AND when to use it. obra: when-to-use only,
  never a process summary, because agents obey the summary and skip the body. Position taken:
  cover what it is and when to reach for it, never how it proceeds; obra's finding is tested
  and the failure mode is real.
- Whether a skill-writing skill is needed at all. Anthropic's docs say no (the model knows the
  format natively); obra and Pocock both ship one, arguing the hard parts (trigger wording,
  testing, pruning) are exactly what naive generation gets wrong. This skill exists, so the
  position is obvious, but the docs' point stands for format mechanics: the value here is the
  hygiene judgment, not the YAML shape.
- Scaling mechanism past a few dozen skills. Mainstream: curate and consolidate. Pocock: move
  rarely-auto-fired skills to disable-model-invocation and add a router skill. Experimental
  minority: semantic retrieval over skill metadata. Position taken: curate first, demote to
  user-invoked second.

## Installable alternatives to this skill

Evaluated 2026-08-14; all actively maintained then. This skill synthesizes rather than
installs them because they disagree on the points above and each carries weight this machine
does not need.

- anthropics skill-creator (official; interactive creation plus the automated eval loop; the
  right tool when building a skill with measurement, complementary to this one):
  /plugin install skill-creator@claude-plugins-official
  https://github.com/anthropics/skills/tree/main/skills/skill-creator
- obra/superpowers writing-skills (most substantive community authoring skill; TDD-for-docs
  methodology; heavy prohibition style; its process demands baseline subagent tests for every
  skill): https://github.com/obra/superpowers/blob/main/skills/writing-skills/SKILL.md
- mattpocock writing-for-agents (most conceptually rigorous; treats skills as one case of
  documents agents consume; no test harness):
  https://github.com/mattpocock/skills/tree/main/skills/productivity/writing-for-agents
