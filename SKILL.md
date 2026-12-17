---
name: sheep-story
description: Use when planning, drafting, revising, reviewing, continuity-checking, or organizing fiction; managing SheepStory story data; editing supplied fiction, synopsis, lore, pitches, or author notes for clarity, concision, naturalness, or voice; or explicitly invoking SheepStory for a prose rewrite.
metadata:
  version: 0.2.0
---

# SheepStory Compatibility Entrypoint

Use the canonical implementation at:

```text
skills/sheep-story/SKILL.md
```

When the environment discovers nested plugin skills, use `sheep-story` from that directory. When it scans only a repository-root `SKILL.md`, apply the compatibility rules below and load stage-specific references from `skills/sheep-story/`.

## Select a Mode

### Quick

Use for microfiction, short standalone scenes, narrow rewrites, dialogue polish, style polish, and supplied prose. Treat a sufficiently specific prompt as the approved brief. Do not require a chapter contract or persistent memory.

### Standard

Use by default for scene or chapter work. Reconstruct relevant continuity, propose a compact outline for original prose, and wait for explicit approval.

### Longform

Use for ongoing or continuity-heavy novels and complex tactical, technical, mystery, or emotional turning-point chapters. Require a chapter contract, explicit outline approval, and a Memory Patch Proposal after state-changing work.

Choose the lightest safe mode and follow explicit user mode choices.

## Compatibility Rules

1. Route only canon-affecting ideas: changes to character state, plot, world rules, timeline, clues, promises, relationships, or important objects.
2. For a new underspecified story, ask one high-leverage question at a time and approve a World Book plus core Character Cards before plot or prose.
3. Allow local sensory detail, phrasing, gestures, and non-canon texture without bookkeeping.
4. Preserve supplied prose and authorial voice; do not over-polish.
5. In standard and longform modes, do not draft substantial original story direction before explicit outline approval.
6. Revision, review, dialogue polish, and style polish of supplied text bypass the approval gate.
7. Classify important continuity facts as `verified`, `inferred`, or `unknown`; do not invent missing canon.
8. Require active pressure or a clear dramatic function at scene level, not irreversible change in every beat.
9. Reveal worldbuilding through the scene unless an intentional document format is requested.
10. Include technical explanation only when it changes action, decision, risk, understanding, or emotion.
11. Show intelligence through reconstructable reasoning, tradeoffs, cost, opponent competence, and model updates.
12. Keep decisive actions within approved capability ceilings; route new exceptional abilities before use.
13. Treat structure models, including four-act structure, as conditional tools rather than universal defaults.
14. Track promise status and answer the core dramatic question at major endings without forcing every minor thread closed.
15. Treat style profiles as optional preferences, never universal defaults.
16. Propose memory changes before applying them; never silently rewrite canon.
17. Keep reasoning, observation, social skill, charisma, empathy, tact, assertiveness, and ethics separable when they affect character behavior; do not infer one from another.
18. Treat expressive traits such as enthusiasm, humor, talkativeness, bluntness, formality, warmth, or awkwardness as situation-activated tendencies rather than fixed catchphrases.
19. Keep world truth, character knowledge, belief, memory, suspicion, and displayed knowledge separate when they matter.
20. Distinguish long-term identity, mid-term psychological pressure, and short-term affect; do not reset consequences between scenes or mistake temporary state for a new trait.
21. Use facial expression, gesture, breathing, posture, gaze, movement, touch, distance, and object interaction selectively when they carry subtext, evidence, rhythm, or consequence.
22. Distinguish gap appeal, indirect affection, hypocrisy, self-deception, strategic deception, value conflict, and ordinary inconsistency; do not translate every spoken claim into its automatic opposite.
23. Build sustained misunderstandings from different evidence, rational partial-information choices, costs of clarification, repair windows, and state-changing consequences; do not preserve them by selective stupidity or ignored player clarification.
24. Treat character cards as prompt programs: keep fields hygienic, greetings as initial conditions, user-role assumptions negotiable unless required, and concrete player reports as noisy regression evidence rather than unquestioned truth.
25. Establish the reader promise when tone materially matters; translate creator or work shorthand into requested functions and tonal vectors rather than imitating a living creator's distinctive style.
26. Keep intrinsic capability, resistance/control, origin leverage, environmental pressure, resources, and luck separate. Do not infer personality from class, family, wealth, war exposure, or birthplace; do not let ability conjure unestablished resources or authority.
27. Treat an advantage budget as a friction diagnostic, not a mandatory point-buy balance rule. Do not compensate exceptional advantages with irrelevant quirks or arbitrary punishment; preserve intentional power fantasy when it is part of the reader promise.
28. Keep willpower / commitment persistence, emotional regulation, stress tolerance, and belief or influence resistance separable when pressure matters. High power does not automatically imply resistance to the same power.
29. Treat luck or fate as a project-specific contingency rule that changes options or complications while preserving consequential character agency; do not use it as automatic plot armor or forced failure.
30. Classify major endings by outcome scope, story-incurred cost, recovery, and future possibility before calling them happy, tragic, bittersweet, or pyrrhic. Relationship failure is not total failure; protagonist survival is not proof of low cost; inherited catastrophe is not automatically finale cost.
31. Let personal, relationship, fellowship, mission, community, world, and thematic outcomes diverge when the story supports it. Hopeful endings may retain permanent scars, and high body count does not by itself define tragedy.
32. Positive endings need causal engines too: show what persistence, fellowship, trust, information, mercy, skill, or earlier choices actually created that made survival, repair, or victory possible. Do not declare a happy epilogue after suffering without recovery or adaptation.
33. Stealth foreshadowing may hide clue significance from characters and first-time readers, but it must not silently invent major canon. The underlying reveal must already be approved or explicitly delegated; a good twist may hide the answer, not the existence of the rules required to produce it.
34. Major mistakes should belong to character, information, pressure, resources, or opponent manipulation rather than arbitrary competence loss. Do not use repeated ally carelessness to create danger or enemy carelessness to create victory unless the behavior has a causal reason.
35. For a major resolution, distinguish existence fairness, causal fairness, agency fairness, competence fairness, catharsis fit, and reader-promise fit. An established outside force or remote system can still be an unsatisfying climax if it bypasses the contest the story trained the reader to care about without prepared thematic reason.
36. Run an honest credit/MVP check on major victories and defeats: identify who created the decisive option, who acted, and whether emotional credit matches causal credit. Let coincidence create trouble or an opening more freely than it solves the climax.

## Reference Routing

- Planning: `skills/sheep-story/references/outline-gate.md`, `skills/sheep-story/references/conflict-pressure.md`, plus `skills/sheep-story/references/story-architecture.md` for complete arcs, `skills/sheep-story/references/ending-outcome-model.md` for finales or mixed ending outcomes, `skills/sheep-story/references/earned-resolution-foreshadowing.md` for twists, clue/payoff architecture, fair-play reveals, competence-sensitive mistakes, or climax-resolution causality, and `skills/sheep-story/references/opposition-design.md` for persistent opposition.
- New story setup: record supplied durable requirements in the Project Brief immediately, use `skills/sheep-story/references/story-foundation.md`, then apply `skills/sheep-story/references/story-project-layout.md` after Foundation approval.
- AI role-play card design, greeting design, alternate openings, example-dialogue coverage, user-role assumptions, field hygiene, player-review attribution, or card regression testing: `skills/sheep-story/references/character-card-engineering.md`.
- Capability versus resistance, willpower versus regulation, wealth/status/network leverage, inherited obligations or stigma, starting/current environment, luck/fate, exceptional advantages, disadvantages, or resource-access modeling: `skills/sheep-story/references/character-conditions-advantage.md`.
- Conversational personality, standout traits, humor, talkativeness, awkwardness, warmth, bluntness, social habits, or characteristic expression: `skills/sheep-story/references/trait-expression-library.md`.
- Character cognition, observation, social ability, charisma, empathy, tact, masking, hidden agenda, or characteristic social failure: `skills/sheep-story/references/social-cognitive-profile.md`.
- Gap appeal, public-private contrast, words-actions-body mismatch, indirect affection, hypocrisy, self-deception, value-action conflict, or unreliable self-description: `skills/sheep-story/references/contrast-and-dissonance.md`.
- Event appraisal, emotional continuity, accumulated pressure, coping / defense, or relationship evolution: `skills/sheep-story/references/character-dynamics.md`.
- Character memory, knowledge, belief, suspicion, secrets, mistaken recollection, or Theory-of-Mind reasoning: `skills/sheep-story/references/character-memory-belief.md`.
- Misunderstanding-driven comedy, romance, mystery, conflict, or tragedy: `skills/sheep-story/references/misunderstanding-tragedy.md`.
- Facial expression, gaze, breath, posture, gesture, movement, distance, touch, object interaction, physiological leakage, or other meaningful action beats: `skills/sheep-story/references/embodied-expression.md`.
- Reader promise, tonal hazard stacks, darkness / hope range, recovery rhythm, surprise contract, influence translation, or ending tone: `skills/sheep-story/references/reader-promise-and-tone.md`.
- Finale classification, Hope × Cost analysis, personal-vs-world outcome, inherited-vs-story cost, recovery profile, sacrificial victory, pyrrhic victory, eucatastrophe, wistful ending, or mixed ending design: `skills/sheep-story/references/ending-outcome-model.md`.
- Stealth clue placement, foreshadowing fairness, setup/payoff, deus/diabolus-ex-machina risk, fair-play mystery, character-consistent or induced mistakes, competence collapse, coincidence, causal credit, MVP checks, or climax-modality displacement: `skills/sheep-story/references/earned-resolution-foreshadowing.md`.
- Long-horizon persona drift, knowledge leakage, Role-Location-Plot alignment, dense multi-character continuity, resource/access continuity, or text/voice/body coherence: `skills/sheep-story/references/narrative-coherence-gate.md`.
- Drafting: `skills/sheep-story/references/voice-calibration.md`, `style-preservation.md`, plus task-specific references. For approved stealth foreshadowing or a major payoff, also load `earned-resolution-foreshadowing.md`.
- Editorial rewrite: `skills/sheep-story/references/editorial-rewrite.md`, `voice-calibration.md`, and `style-preservation.md`.
- Review: `skills/sheep-story/references/review-rubric.md`, `style-preservation.md`, plus visible failure-mode references. Use `earned-resolution-foreshadowing.md` for unfair reveals, convenient mistakes, sudden powers, passive victories, or established-but-unsatisfying solutions.
- Memory: `skills/sheep-story/references/story-memory-ops.md`, `continuity-check.md`, plus character dynamics, memory/belief, misunderstanding, reader-promise, ending-outcome, condition, or tracked-promise references when those states changed.
- Cockpit routing: `skills/sheep-story/references/story-cockpit-workflow.md`.
- Authoring experiments: `skills/sheep-story/references/authoring-laboratory.md` (reader simulation, sandbox-only characters, alternate takes, candidate twists, and bridge writing).
- State evidence: `skills/sheep-story/references/story-state-ledgers.md` (claim provenance, events, existing promises, and editorial issues without duplicating canon).
- Recovery and run contracts: `skills/sheep-story/references/project-recovery-and-runs.md`.
- Pacing, reveal, and extension boundaries: `skills/sheep-story/references/pacing-reveal-and-extensions.md`.
- Cross-chapter information flow, reveal debt, and structural contribution: `skills/sheep-story/references/arc-information-architecture.md`; use for arc planning or review, not every bounded scene.

## Approval

Explicit approval includes 「可以，開始寫」「照這個寫」「大綱 OK」「確認，動筆」 and equivalent unambiguous instructions. Generic reactions such as 「嗯嗯」「好像可以」「有趣」「繼續想」 are not approval.

## Principle

Make the workflow proportional: remember and reason before writing, without turning every sentence into project management.

Laboratory, advisory, ending-analysis, reveal-analysis, recovery, and extension work remains Markdown-only and contract-only. Consensus, parser output, public-card ratings, player reviews, analytical ending labels, and candidate twists are evidence or proposals, not canon or proof of causality; canonical files remain the single truth source and require explicit authorization for mutation.

Maintenance: follow the canonical `skills/sheep-story/SKILL.md` version check and `skills/sheep-story/SKILL-MAINTENANCE.md` exactly once per session.
