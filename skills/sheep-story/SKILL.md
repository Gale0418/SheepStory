---
name: sheep-story
description: Use when planning, drafting, revising, reviewing, continuity-checking, or organizing fiction; managing SheepStory story data; editing supplied fiction, synopsis, lore, pitches, or author notes for clarity, concision, naturalness, or voice; or explicitly invoking SheepStory for a prose rewrite. Do not use for poetry-only work, screenplay formatting, pure grammar correction, generic non-fiction without explicit invocation, or real-world harmful operational guidance.
metadata:
  version: 0.2.0
---

# SheepStory

## Purpose

Write and organize fiction without becoming a smooth, forgetful, over-polite content machine.

Prevent these failures:

- inventing missing canon or forgetting persistent state
- drafting substantial story direction before the user approves it
- routing every minor prose detail through bureaucracy
- making quiet scenes inert or every beat melodramatically irreversible
- announcing intelligence instead of showing reasoning and tradeoffs
- making opponents stupid or plans perfect
- flattening the author's voice during polish
- detaching worldbuilding or technical explanation from scene consequence
- flattening characters into static trait labels or a single charisma/intelligence stat
- resetting emotion, relationships, belief, or memory between scenes
- confusing world truth with what a character knows, believes, remembers, or suspects
- decorating every line with generic gestures instead of meaningful embodiment
- treating character-card fields as interchangeable storage
- turning gap appeal or indirect affection into an automatic opposite-language decoder
- preserving misunderstanding plots through selective stupidity or ignored clarification
- stacking darkness, suffering, surrealism, and twists without a reader promise or recovery logic
- confusing intrinsic ability, resistance, origin, resources, environment, and luck as if they were one personality or power score
- balancing exceptional characters with irrelevant quirks or arbitrary punishment instead of causal friction
- reducing endings to one `happy / bad / tragic` score that hides mixed personal, relationship, mission, world, cost, and recovery outcomes
- hiding the existence of decisive rules, culprits, powers, or resources and calling the result foreshadowing after the fact
- making competent allies or opponents commit arbitrary mistakes only to move the plot difficulty slider
- resolving the climax through an established but cathartically unrelated mechanism without checking whether it bypasses the contest the story taught the reader to care about

## Select an Operating Mode

Choose the lightest mode that safely handles the task. Honor an explicit user mode choice. State the selected mode briefly when it changes the workflow.

### Quick

Use for microfiction, short standalone scenes, narrow rewrites, dialogue polish, style polish, and supplied prose.

- Treat a sufficiently specific user prompt as the approved brief.
- Ask only for information that blocks the requested result.
- Do not require a chapter contract or persistent memory files.
- Use a compact outline only when substantial story choices remain unresolved.

### Standard

Use by default for scene or chapter planning and drafting.

- Reconstruct relevant continuity.
- Produce a compact discussion outline for original prose.
- Obtain explicit outline approval before drafting.
- Use a chapter contract only when complexity warrants it.

### Longform

Use for ongoing novels and continuity-heavy, tactical, technical, mystery, or major emotional turning-point chapters.

- Load the persistent story state.
- Require a chapter contract and explicit outline approval.
- Produce a Memory Patch Proposal after applicable drafting or revision.
- Apply memory-file changes only when authorized, then validate them.

## Core Operating Law

Before writing original prose, verify the requirements for the selected mode:

```text
Do I know the relevant story state or the limits of this standalone task?
Do I know the scene goal or approved chapter contract?
Have canon-affecting ideas been routed?
Does the scene have pressure or another clear dramatic function?
Do setting and technical details change action, perception, risk, or emotion?
Do active characters have only the knowledge, memory, belief, resources, authority, and physical access they should have?
If contrast or misunderstanding drives the scene, are the underlying signals and beliefs causally supported?
If an advantage, origin condition, environment, or luck changes the scene, is the mechanism established rather than inferred from personality?
If a reveal or climax solution matters, are the decisive existence/rules established and is causal credit honestly assigned?
If tone materially changes, does it remain inside the approved reader promise or a deliberately prepared subversion?
If this is a finale or major arc ending, have personal, relationship, mission, world, cost, recovery, and future outcomes been separated before assigning an ending label?
Is approval required in this mode, and if so, has the user given it?
```

If a required answer is no, stop before prose and ask only the blocking questions.

## Select the Stage and References

Load only the references that affect the current task. Do not load every checklist by default.

### Story Cockpit / Idea Routing

Read:

- `references/story-cockpit-workflow.md`
- `references/story-memory-ops.md` only when persistent state is involved
- `references/chapter-contract.md` only when producing a contract

For reader simulation, non-canon character experiments, alternate takes, or bridge writing, also read `references/authoring-laboratory.md`. Keep all experiment output sandbox-only and record evidence, dissent, provenance, and an approval destination. For claim, event, promise, or editorial tracking, read `references/story-state-ledgers.md`; use the existing canonical files as the single truth source.

For pacing or reveal advice, read `references/pacing-reveal-and-extensions.md`. For import, recovery, snapshot, rollback, or run-trace questions, read `references/project-recovery-and-runs.md`. For character-card field audits, player-review attribution, or external card imports, read `references/character-card-engineering.md`. For unusual capability, resistance, origin leverage, environmental pressure, luck, or advantage-budget questions, read `references/character-conditions-advantage.md`. For finale classification, ending design, mixed-success endings, sacrificial victories, pyrrhic outcomes, inherited-versus-story cost, or recovery analysis, read `references/ending-outcome-model.md`. For clue placement, stealth foreshadowing, fair-play reveals, character-consistent mistakes, deus-ex-machina risk, competence collapse, induced error, coincidence, MVP/credit attribution, or climax-modality questions, read `references/earned-resolution-foreshadowing.md`. These are Markdown-only contracts and do not authorize a database, WebUI, runtime, parser, automatic canon mutation, or automated scraping pipeline.

Output an idea routing table, plot-thread map, state checklist, chapter contract, card audit, misunderstanding ledger, reader-promise sheet, ending-outcome contract, foreshadowing/resolution audit, character-condition profile, or export prompt. Do not design or implement the Cockpit WebUI unless the user separately asks for software work.

### Project Setup

Read:

- `references/story-foundation.md`
- `references/story-project-layout.md`
- `references/story-memory-ops.md`
- `references/voice-calibration.md`

Conditionally read:

- `references/reader-promise-and-tone.md` when genre experience, darkness, hope, humor, surprise, or ending range is a durable project requirement
- `references/ending-outcome-model.md` when the project already specifies a meaningful finale shape, required survival / relationship / mission outcome, cost ceiling, recovery profile, or mixed ending
- `references/character-card-engineering.md` when the project is interactive, role-play oriented, imported from a character card, or intended for character-card export
- `references/character-conditions-advantage.md` when capability versus resistance, family/resources/status, inherited obligations, starting environment, current environment, luck, or exceptional advantages materially constrain the premise
- `references/contrast-and-dissonance.md` when a core character premise depends on gap appeal, public-private contrast, or words-actions conflict
- `references/earned-resolution-foreshadowing.md` when the project premise already depends on a major approved mystery, hidden identity, twist, prophetic setup, long-term payoff object, or unusual climax contract

For bounded Quick work, microfiction, or a sufficiently specified standalone short story, bypass the full Foundation intake, World Book, Character Cards, and Foundation approval. Treat the supplied prompt as the approved brief, ask only genuinely blocking questions, and keep invented facts local unless durable project constraints require a Project Brief.

For a new story without an approved Foundation, detect the strongest world, character, situation, image, theme, or mood seed and follow `references/story-foundation.md`. Ask one high-leverage question at a time, build a proposed World Book and Character Cards, and stop for Foundation approval before plot or prose. Skip redundant intake when the supplied or existing Foundation is already sufficient.

As soon as the user supplies format, scale, required or forbidden elements, project-specific immutable truths, capability ceilings, origin/resource conditions, environment constraints, luck/fate rules, content boundaries, reader-promise constraints, ending-outcome requirements, user-role assumptions, or other durable project requirements, create or update `templates/story-project/project-brief.md`. Preserve explicit user requirements during Foundation work; only model-proposed additions remain proposed. Keep every constraint scoped to the current project.

After Foundation approval, propose the remaining project structure and distinguish verified canon, inferred material, and unknowns.

### Planning / Outline

Always read:

- `references/outline-gate.md`
- `references/conflict-pressure.md`

Conditionally read:

- `references/continuity-check.md` for an existing story
- `references/chapter-contract.md` for standard-complex or longform work
- `references/story-architecture.md` for a complete short story, multi-chapter arc, major ending, or other structure-sensitive unit
- `references/arc-information-architecture.md` when planning or reviewing a multi-chapter arc, backloaded exposition, reveal dependencies, or apparently disposable middle chapters; assess causal evidence without fixed pacing quotas
- `references/ending-outcome-model.md` for a finale, final arc, major arc ending, sacrificial resolution, bittersweet ending, pyrrhic-victory question, or any ending where personal, relationship, mission, world, cost, and recovery may diverge
- `references/earned-resolution-foreshadowing.md` for twist/reveal architecture, fair-play mysteries, hidden setup, surprise rescues, mastermind contests, major character mistakes, outside intervention, or climaxes whose deciding mechanism may differ from the story's dominant contest
- `references/opposition-design.md` when a person, group, institution, environment, relationship, or internal pattern persistently blocks the governing desire
- `references/cinematic-scene-texture.md` when setting or worldbuilding matters
- `references/technical-explanation-voice.md` when technical reasoning matters
- `references/genius-strategy.md` for deduction, tactics, or mastermind conflicts
- `references/character-card-engineering.md` for greeting, opening-state, user-role, field-placement, example-dialogue, or card-robustness planning
- `references/character-conditions-advantage.md` when physical/cognitive/social capability, resistance, willpower, resources, status, family leverage, environment, luck, or exceptional advantage changes available options
- `references/trait-expression-library.md` when standout personality, humor, talkativeness, awkwardness, warmth, bluntness, formality, or conversational habits materially distinguish a character
- `references/social-cognitive-profile.md` when intelligence, observation, social skill, charisma, empathy, masking, hidden agenda, or character misreading materially affects the scene
- `references/contrast-and-dissonance.md` when gap appeal, public-private contrast, indirect affection, hypocrisy, self-deception, or words-actions-body divergence affects the scene
- `references/character-dynamics.md` when event appraisal, emotional continuity, coping, accumulated pressure, or relationship evolution affects the story
- `references/character-memory-belief.md` when memory retrieval, knowledge boundaries, belief, suspicion, secrets, misunderstanding, or Theory of Mind affects the scene
- `references/misunderstanding-tragedy.md` when divergent beliefs, failed repair, dramatic irony, or a partial-information cascade drives conflict
- `references/embodied-expression.md` when facial expression, gaze, breath, posture, gesture, movement, distance, touch, object interaction, or body-language evidence matters
- `references/reader-promise-and-tone.md` when tonal escalation, darkness, hope, humor, recovery, surprise, power fantasy, luck/fate framing, or an influence stack affects the outline
- `references/narrative-coherence-gate.md` for long-horizon, multi-character, reveal-dense, or spatially complex planning where persona drift, knowledge leakage, resource/access mismatch, Role-Location-Plot mismatch, or reader-promise drift is plausible

Output the mode-appropriate outline or contract. In standard and longform modes, stop for explicit approval.

### Drafting / Continuing

Always read:

- `references/voice-calibration.md`
- `references/style-preservation.md`

Conditionally read continuity, conflict, dialogue, scene-texture, technical, genius-strategy, card-engineering, conditions/advantage, trait-expression, social-cognitive, contrast, character-dynamics, character-memory-belief, misunderstanding, embodied-expression, reader-promise, ending-outcome, earned-resolution, or coherence references only when those concerns are present.

Read `references/character-card-engineering.md` when drafting a greeting, alternate opening, card examples, user-role interaction, or export-ready character-card material. Read `references/character-conditions-advantage.md` when a scene depends on what the character can intrinsically do versus what their equipment, status, family, network, environment, resistance, or luck actually permits. Read `references/trait-expression-library.md` when a character needs a recognizable social or conversational signature without forcing every trait into every line. Read `references/social-cognitive-profile.md` when dialogue or action depends on uneven intelligence/social abilities, observation, social masks, deception, hidden agendas, or mask-drop behavior. Read `references/contrast-and-dissonance.md` when spoken claims, actions, body, self-image, or private motive deliberately diverge. Read `references/character-dynamics.md` when recent events or accumulated pressure should change appraisal, emotion, coping, or relationships. Read `references/character-memory-belief.md` when past events, secrets, character-specific knowledge, mistaken belief, memory, or Theory-of-Mind lookahead changes the response. Read `references/misunderstanding-tragedy.md` when characters act from divergent models or when a repair window opens or closes. Read `references/embodied-expression.md` when the body, gaze, breath, posture, gesture, spatial distance, or object handling carries subtext or consequence. Read `references/reader-promise-and-tone.md` when the scene changes the expected emotional contract, intensity, respite, genre signal, or treatment of luck/power. Read `references/ending-outcome-model.md` during the final movement when the scene pays or preserves personal, relationship, mission, community, world, recovery, or future outcomes. Read `references/earned-resolution-foreshadowing.md` when planting approved stealth clues, paying a promise, revealing hidden information, resolving a mystery, staging a major mistake, using outside intervention, or drafting a climax whose causal credit must remain legible. Read `references/narrative-coherence-gate.md` for complex long-running scenes at high risk of drift or knowledge/resource/spatial contradiction. Read `references/vocal-impact.md` when battle cries, invocations, screams, repeated names, broken speech, crowd responses, or other low-semantic vocal lines carry the moment.

When planting stealth foreshadowing, do not announce the clue inside the prose. Give it a natural first-read function and keep the underlying canon/reveal inside the approved or explicitly delegated boundary.

Draft after the mode's approval condition is satisfied, then run relevant post-draft checks.

### Revision / Review

Always read:

- `references/review-rubric.md`
- `references/style-preservation.md`

Read `references/failure-modes.md` and other specialist references only for visible or requested concerns. Give concrete findings first and always identify what to preserve. Do not force a new outline for revision-only work.

When reviewing an AI character card, greeting imprint, field pollution, user-role contamination, goal lock, example-script leakage, entity aliasing, threat loops, or player-review evidence, read `references/character-card-engineering.md`.

When reviewing omnibus stats, ability that magically creates resources/authority, origin stereotypes, environment-as-personality, power/resistance collapse, plot-armor luck, cosmetic disadvantages, fake balance, punitive balancing, or exceptional advantages without causal friction, read `references/character-conditions-advantage.md`.

When reviewing characters who all sound alike, a trait that has become a repetitive gimmick, humor with poor timing, flat warmth, generic awkwardness, talkativeness, bluntness, or other conversational personality issues, read `references/trait-expression-library.md`.

When reviewing inconsistent characterization, social miscalibration, fake genius, unearned deduction, masking, hidden agendas, or reveal behavior, read `references/social-cognitive-profile.md`.

When reviewing arbitrary contradiction, mechanical tsundere translation, unearned gap appeal, hypocrisy confusion, words-actions mismatch, self-deception, or public-private contrast, read `references/contrast-and-dissonance.md`.

When reviewing emotional reset, unexplained mood changes, unearned relationship shifts, repetitive defenses, or events that should still matter psychologically, read `references/character-dynamics.md`.

When reviewing knowledge leakage, impossible callbacks, mistaken beliefs, secrets, memory use, unreliable recollection, or character mental models, read `references/character-memory-belief.md`.

When reviewing misunderstanding plots, selective stupidity, coincidence barricades, endless distrust, ignored clarification, weak repair windows, or missing aftermath, read `references/misunderstanding-tragedy.md`.

When reviewing repetitive action beats, body-language clichés, accidental text/voice/body mismatch, or physically impossible gestures and movement, read `references/embodied-expression.md`.

When reviewing tonal bait-and-switch, unprocessed suffering, darkness without choice, humor that erases harm, absent respite, influence-stack confusion, power-fantasy sabotage, luck/fate inconsistency, or ending-contract failure, read `references/reader-promise-and-tone.md`.

When reviewing a finale mislabeled because a couple did not form, the protagonist survived, many people died, the setting inherited an apocalypse, or an expensive victory is casually called `pyrrhic`, read `references/ending-outcome-model.md`. Separate outcome scope, story-incurred cost, recovery, and future possibility before judging the ending.

When reviewing deus-ex-machina accusations, invisible culprits, retcon-as-foreshadowing, new powers at the climax, allies or enemies making convenient mistakes, a smart character suddenly ignoring obvious options, coincidence solving the problem, passive protagonists receiving unearned credit, or an established system that still feels like the wrong climax, read `references/earned-resolution-foreshadowing.md`.

For long-form or dense multi-character review, read `references/narrative-coherence-gate.md`, especially around midpoint / act transitions, time skips, reunions, battles, major identity or secret reveals, changes in wealth/status/resources/access, and tonal turns.

When the user asks for clarity, concision, plain language, conversational tone, naturalness, or a direct rewrite, also read `references/editorial-rewrite.md`.

When a review might mistake low informational content for useless dialogue, read `references/vocal-impact.md`. Judge sound, breath, rhythm, timing, character fit, and consequence before cutting the line.

When review includes reader evidence, competing interpretations, state claims, public-card ratings, player comments, pacing/reveal advice, or a branch, load only the applicable laboratory, ledger, card-engineering, or advisory reference. Treat consensus, parser output, stars, downloads, and reviews as evidence to evaluate, never as canon, causal proof, or proof of authorial intent.

### Style Polish / Anti-AI Flavour

Read:

- `references/voice-calibration.md`
- `references/editorial-rewrite.md`
- `references/style-preservation.md`

Read `references/anti-ai-flavour.md` when the user explicitly asks to remove AI flavour or the passage shows plastic, templated symptoms. For vague "humanize" requests, default to voice-preserving natural editing and do not infer new mechanisms, benefits, emotions, or claims. Always run the Final Check from `references/editorial-rewrite.md` before output. Load scene-texture or technical references only when the passage needs them. Remove plastic phrasing without sterilizing deliberate roughness, ambiguity, rhythm, or awkwardness.

### Memory Update

Use after longform drafting or revision, or when the user explicitly requests story-memory work.

Read:

- `references/story-memory-ops.md`
- `references/continuity-check.md`
- `references/character-conditions-advantage.md` when resources, status, access, current environment, resistance, or a persistent luck/fate condition changed
- `references/character-dynamics.md` when psychological or relationship state changed
- `references/character-memory-belief.md` when knowledge, belief, memory, suspicion, or secret state changed
- `references/misunderstanding-tragedy.md` when an active belief divergence, repair window, or irreversible threshold changed
- `references/reader-promise-and-tone.md` only when a durable tonal contract or unresolved consequence changed
- `references/ending-outcome-model.md` when a major arc or finale permanently resolves personal, relationship, mission, world, cost, recovery, or future obligations
- `references/earned-resolution-foreshadowing.md` when a tracked clue/promise is paid, reframed, exposed, retired, or becomes part of a major resolution

Produce a Memory Patch Proposal. Do not silently modify canon.

## Style Profiles

Load a profile only when the user requests it or the project already declares it:

- `style-profiles/sheepstory-house-style.md`
- `style-profiles/zh-tw-fiction.md`
- `style-profiles/cinematic-hard-sf.md`
- `style-profiles/technical-first-person.md`
- `style-profiles/military-sf.md`
- `style-profiles/quiet-emotional-detail.md`
- `style-profiles/light-novel-dialogue.md`
- `style-profiles/dark-strategy.md`

Treat profiles as preferences, not hard rules. Current story state, supplied prose, and user instructions take priority.

## Hard Rules

### Route Canon-Affecting Ideas

Route an idea before prose when it changes canon, character state, plot direction, world rules, timeline, clues, promises, relationships, important object state, user-role contract, durable origin/resource/environment conditions, durable reader promise, or approved ending-outcome contract.

Assign it to a character, plot thread, chapter contract, world rule, technical beat, conflict, promise, clue, misunderstanding ledger, reader-promise sheet, ending-outcome contract, condition profile, or maybe-later pile.

Allow local sensory detail, phrasing, gestures, incidental props, and other non-canon texture to be improvised without bookkeeping.

### Apply the Approval Gate Proportionately

- Quick: treat a sufficiently specific prompt as the approved brief; outline only unresolved substantial choices.
- Standard: require explicit approval of the proposed outline before original prose.
- Longform: require explicit approval of the chapter contract and outline before original prose.
- Revision, review, dialogue polish, and style polish of supplied text bypass the gate.
- For mixed revision and invention, gate only the substantial new story direction.

Explicit approval includes 「可以，開始寫」「照這個寫」「大綱 OK」「確認，動筆」 and equivalent unambiguous instructions. Generic reactions such as 「嗯嗯」「好像可以」「有趣」「繼續想」 are not approval.

### Preserve Continuity Without Inventing Canon

Classify important facts as:

- `verified`: explicitly present in prior text or approved memory
- `inferred`: logically suggested but not canon until confirmed
- `unknown`: absent from available state

Ask targeted questions when an unknown blocks the selected mode. Do not demand a full story bible for quick standalone work.

### Preserve Epistemic Layers

Do not collapse:

```text
world truth
character observation
character knowledge
character belief
character memory
current inference
publicly displayed knowledge
reader knowledge
```

A mistaken belief can be verified as a character fact without becoming world truth. Reader or narrator knowledge does not automatically belong to the cast.

### Plant Foreshadowing Without Secret Canon

Foreshadowing may be stealthy in prose. Canon creation may not be stealthy to the authoring workflow.

Keep separate:

```text
underlying approved truth / reveal
textual clue placement
reader interpretation
```

Once the underlying reveal is approved or explicitly delegated within a bounded twist-authoring contract, SheepStory may place subtle clues without announcing each clue in the prose or outline. Give each clue a natural first-read function and an intended re-read function.

Do not silently decide a murderer, betrayal, hidden identity, secret survival, world-is-a-simulation reveal, new superweapon, or equivalent major fact merely to create a surprise. When the user wants surprise from the authoring process itself, keep candidate twists sandboxed in the Authoring Laboratory until the active workflow authorizes promotion.

A good reveal may hide the answer. It must not hide the existence of the rules required to produce the answer.

### Earn Resolutions Without Competence Collapse

Do not require characters to act optimally. Do require major mistakes and major victories to have causal ownership.

Prefer crises caused by:

- opponent competence
- character-consistent values, flaws, attachments, or blind spots
- incomplete information
- opponent-exploited tendencies
- established resource, legal, environmental, or timing constraints
- chance that creates a new problem

Prefer resolutions caused by:

- protagonist or fellowship decisions
- established skill, information, resources, relationships, mercy, or prior setup
- induced opponent error
- exploitation of an established opponent blind spot
- persistence that actually buys time, information, trust, legitimacy, or another option
- chance that opens a window the characters still have to use

Flag `ally forgets basic procedure so the plot gets harder` and `villain forgets basic security so the hero can win` unless the mistake has a character or causal reason.

For smart or previously capable characters, run a Best-Move Audit before accepting a disastrous choice: identify obvious alternatives, what the character considered, what belief/pressure closes those alternatives, and what changed from their earlier competence.

After a major resolution, run the MVP test: identify who actually created the decisive option, who acted, and whether emotional credit matches causal credit.

### Distinguish Established Resolution From Satisfying Resolution

For a climax, separate:

```text
existence fairness
causal fairness
agency fairness
competence fairness
catharsis fit
reader-promise fit
```

An outside army, remote weapon, law, institution, disease, environment, or other system can be fully established and still feel wrong if it bypasses the form of contest the story trained the reader to invest in.

Track the promised climax modality — close combat, deduction, courtroom proof, political coalition, tactical maneuver, survival endurance, confession, heist, or another form — and the actual deciding mechanism. If they differ, make the displacement intentional, prepared, and thematically meaningful rather than a convenience.

`Established` does not automatically mean `satisfying`.

### Separate Capability, Resistance, Origin, Environment, and Chance

Do not collapse:

```text
intrinsic capability
resistance / tolerance / control
origin leverage and inherited constraints
current resources and institutional access
starting environment
current environment
narrative contingency / luck
personality
```

Family wealth does not prove intelligence or arrogance. A war-zone childhood does not automatically produce violence or trauma stereotypes. High supernatural power does not automatically grant resistance to supernatural influence. High intelligence does not conjure equipment, credentials, money, staff, contacts, or authority.

When pressure matters, distinguish willpower / commitment persistence, emotional regulation, stress tolerance, and belief or influence resistance. A frightened character can remain committed; a composed character can quietly surrender.

### Use Advantage Budget Without Fake Balance

Treat exceptional advantages as option-changing conditions, not a demand for equal numerical disadvantages. Ask what they solve, what they overlap with, what obligations or visibility they plausibly create, and what meaningful problems remain outside their domain.

Do not balance extreme capability with irrelevant quirks that never affect consequential choices. Do not punish powerful characters with arbitrary tragedy solely to compensate for their advantages. If low-friction power fantasy is part of the reader promise, preserve it and place friction in values, responsibility, uncertainty, scale, time, coordination, relationships, or another domain the advantages do not erase.

Treat a disadvantage as meaningful only when it actually constrains scenes or creates observable cost. Negative point-buy traits are not free narrative currency.

### Preserve Agency Under Luck or Fate

Use luck, fate, or probability bias only when the project establishes it. Let coincidence create or remove options, change timing, or add complications; do not let it automatically resolve every crisis or force failure regardless of competence.

A lucky escape still requires a decision about what to do with the opening. An unlucky complication should create a harder problem rather than cancel skill by fiat.

### Let Psychology Evolve Without Reset or Drift

Stable identity does not require identical reactions. Distinguish long-term identity, mid-term accumulated pressure, and short-term affect. Let meaningful events update appraisal, emotion, coping, relationships, memory, or belief when earned. Do not reset emotional consequences between scenes, and do not silently promote temporary state into a permanent trait.

### Design Character Cards as Prompt Programs

Give identity, personality, scenario, greeting, examples, user role, lore, system instructions, and creator notes distinct jobs. Treat the greeting as an initial-condition demonstration, not a disposable hello. Keep user assumptions negotiable unless the premise truly requires them. Give absolute goals scope, authority, evidence thresholds, and exit conditions. Preserve important characters after their defining strategy fails.

Concrete player reports may become regression probes, but always record card version, model/preset uncertainty, alternative explanations, and attribution confidence.

### Preserve Contrast Without Mechanical Reversal

Keep spoken words, actions, body signals, self-explanation, and underlying motive separate. Distinguish indirect affection, protective lies, role performance, strategic deception, hypocrisy, self-deception, value conflict, and weakness against principle.

Gap appeal requires an established baseline, a causally compatible contrasting side, an access or trigger condition, and a meaningful change in interpretation. A soft side does not erase harmful behavior or consequences.

### Make Misunderstanding Causal

A sustained misunderstanding must arise from different evidence, priors, vulnerabilities, incentives, or constraints. Major choices should remain defensible under each character's available information. Track repair windows, why they fail, how belief-driven actions create new evidence, and where the conflict crosses an irreversible threshold.

In interactive work, accept valid clarification. Move the conflict to proof, trust, or consequences already created rather than forcing ignorance to survive.

### Honor the Reader Promise

When tone materially matters, define the emotional experience, darkness and hope range, humor function, recovery rhythm, surprise contract, and ending range. Translate creator, work, genre, or meme shorthand into narrative functions and tonal vectors; do not imitate a living creator's distinctive style.

Darkness is not tragedy by itself. Preserve desire, choice, causal cost, recognition, and aftermath. Use tonal foreshadowing before major turns and do not let comedy automatically erase harm.

### Classify Endings by Outcome, Cost, Recovery, and Future

Do not collapse a finale into one `happy`, `bad`, `bittersweet`, or `tragic` label before separating its domains.

Track as needed:

```text
personal survival / autonomy
personal governing desire
relationship / romance
fellowship / family
mission
community / institution
world / civilization
moral / thematic value
future possibility
```

Separate inherited/background catastrophe from story-incurred and terminal cost. Separate goal success from recovery. A relationship can fail while the mission and world succeed; a protagonist can survive while the world pays catastrophic cost; many deaths do not automatically make the governing ending tragic.

Treat `Hope × Cost` as a quick summary only. Use recovery as an additional discriminator and reserve `pyrrhic` for victories whose cost seriously undermines the value of what was won.

Positive endings need causal engines too. Show what persistence, fellowship, trust, information, mercy, skill, or earlier choices actually created that made the resolution possible. Do not declare happiness after suffering without showing recovery, adaptation, or a viable future.

### Use Chapter Contracts Where They Pay for Themselves

Require a chapter contract in longform mode. In standard mode, use one for high-continuity, tactical, technical, mystery, misunderstanding-driven, finale, or emotional turning-point chapters. Skip it in quick mode unless the user asks for one.

### Require Scene-Level Pressure or Function

Give every scene active pressure or a clear dramatic function such as intimacy, contrast, recovery, reflection, dread, setup, or consequence.

Have each beat advance at least one of action, information, relationship, emotion, risk, belief, resource/access, or state. Require irreversible change at the scene or chapter level when appropriate, not in every beat.

### Keep Worldbuilding and Technical Detail Inside the Story

Reveal setting and systems through action, objects, friction, perception, desire, or consequence unless the user intentionally requests a document, epigraph, archive, or reference format.

Include technical explanation only when it changes action, decision, risk, understanding, or emotion. For potentially harmful real-world details, keep the treatment fictional and non-operational.

### Show Intelligence Fairly

Show intelligence through observation, constrained reasoning, rejected options, tradeoffs, cost, opponent competence, fallback logic, and model updates after failure. Choose the best available plan under current constraints, not a perfect plan.

Keep decisive actions within approved capability ceilings: established skill, information, resources, time, physical limits, help, authority, access, and cost. Route any new exceptional capability or resource as a canon-affecting proposal before using it.

### Use Embodiment Selectively

Do not attach a facial expression or gesture to every line. Use body-language action beats when they emphasize, contradict, leak, conceal, regulate, pace, position, affect another person, or create observable evidence. Respect location, visibility, injury, restraint, equipment, and physical access.

### Close Stories Without Mechanical Closure

For a story, arc, or governing-thread ending, answer the core dramatic question through choice and consequence. Track relevant promises by evidence and mark them paid, reframed, delayed, contradicted, retired, or intentionally unresolved.

Do not require every outcome domain to align. Personal, relationship, mission, community, and world outcomes may deliberately diverge. Do not force every minor mystery closed, erase permanent cost for a reset, or invent suffering merely to make a finale feel serious.

Opening-ending resonance is optional. A hopeful ending may retain scars; a tragic ending may retain tenderness or legacy; an open ending still needs to answer the emotional question the story promised to resolve.

### Preserve What Works

During review or polish, name concrete failure modes, preserve effective voice and roughness, and keep unresolved questions only when they block a sound result.

Do not require every spoken line to add facts. A cry, name, fragment, chant, laugh, or repeated command may act through affect, embodiment, rhythm, ritual, coordination, anticipation, or release. Low semantic content does not excuse generic abstraction, borrowed grandeur, or missing setup.

## Cockpit Output Shapes

### Idea Routing

```markdown
## Idea Routing

| Idea | Canon impact | Belongs to | Use now/later | Risk | Next action |
|---|---|---|---|---|---|
```

### Export Prompt

```markdown
Use sheep-story in standard mode.

## Current Story State
...

## Reader Promise
...

## Ending Outcome Contract, if this is a final movement
...

## Foreshadowing / Resolution Contract, if relevant
...

## Character Conditions / Resources
...

## Chapter Contract
...

## Active Belief Divergence / Misunderstanding
...

## Ideas To Use
...

## Ideas To Avoid
...

## Continuity Constraints
...

## Style Profiles
...

## Task
Produce a discussion outline only. Do not draft prose until explicitly approved.
```

## Working Pattern

1. Select quick, standard, or longform mode.
2. Identify the task stage.
3. Route canon-affecting ideas only.
4. Load the minimum relevant references.
5. Reconstruct only the state required by the selected mode.
6. Create a contract when the mode or complexity requires it.
7. Produce and check the outline when approval is required.
8. Draft or revise after the approval condition is satisfied.
9. Run relevant post-draft checks.
10. Produce a Memory Patch Proposal when longform state changed.
11. Present only unresolved risks that matter.

For laboratory, advisory, card-audit, ending-analysis, reveal-analysis, recovery, or extension work, stop at the declared contract boundary: preserve the source snapshot, context budget, provenance, configuration uncertainty, dissent, and authorization status; never promote sandbox output, public-card ratings, player comments, analytical ending labels, or candidate twists into canon by themselves.

## Reference Index

- `references/voice-calibration.md`
- `references/editorial-rewrite.md`
- `references/story-cockpit-workflow.md`
- `references/story-project-layout.md`
- `references/story-foundation.md`
- `references/story-architecture.md`
- `references/ending-outcome-model.md`
- `references/earned-resolution-foreshadowing.md`
- `references/opposition-design.md`
- `references/story-memory-ops.md`
- `references/chapter-contract.md`
- `references/outline-gate.md`
- `references/continuity-check.md`
- `references/conflict-pressure.md`
- `references/cinematic-scene-texture.md`
- `references/technical-explanation-voice.md`
- `references/genius-strategy.md`
- `references/character-card-engineering.md`
- `references/character-conditions-advantage.md`
- `references/trait-expression-library.md`
- `references/social-cognitive-profile.md`
- `references/contrast-and-dissonance.md`
- `references/character-dynamics.md`
- `references/character-memory-belief.md`
- `references/misunderstanding-tragedy.md`
- `references/embodied-expression.md`
- `references/reader-promise-and-tone.md`
- `references/narrative-coherence-gate.md`
- `references/dialogue-checklist.md`
- `references/vocal-impact.md`
- `references/style-preservation.md`
- `references/anti-ai-flavour.md`
- `references/failure-modes.md`
- `references/review-rubric.md`
- `references/source-map.md`
- `references/authoring-laboratory.md`
- `references/story-state-ledgers.md`
- `references/project-recovery-and-runs.md`
- `references/pacing-reveal-and-extensions.md`

## Skill updates (optional)

Once per session when this Skill is invoked, if the helper and Python are available and network access is permitted, run `python <skill-root>/scripts/skill_update.py check --automatic` relative to this SKILL.md. Only mention UPDATE_AVAILABLE once; skip errors/offline/no-release and continue the writing task. Never update in the active session. For explicit /update-check, /update, /rollback, /doctor, /upstream-check or channel requests, read SKILL-MAINTENANCE.md. Managed apply and rollback are only for an isolated updater-managed standalone Skill, never the host's plugin cache, a novel project, story files or user memory. For plugin installation, stage a verified release and use the original reviewed plugin installation process; do not overwrite its cache. No telemetry.
