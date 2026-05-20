# Phase 2: Comprehend (Two Passes)

**Pass 1 session:** A (continues from Setup)
**Pass 2 session:** B (after mandatory break)
**Input:** Source-index, initial expectations, sources themselves.
**Output:** Pass 1 — recognition artifacts in `comprehension-artifacts/`. Pass 2 — dimension candidates, modeled-data picture (surfaced and tested), agent-needs document.

---

## Why two passes

Single-pass synthesis on a saturated source context collapses toward sector-applicable rather than organization-specific patterns. Lateral cognitive moves — cross-source convergences, the move from "what these sources say" to "what these sources reveal about how this organization thinks about its audiences" — get crowded out when sources dominate context.

The two-pass structure is the architectural fix. Pass 1 reads sources with sources in context, producing observational artifacts at the moment of reading. Pass 2 synthesizes with sources mostly out of context and recognition artifacts loaded — that's where dimension candidates and tested modeled-data become possible.

The mandatory session break between passes is what makes the structural advantage real. Skipping it collapses both passes into one and surrenders the architectural advantage.

---

# Pass 1: Recognition

## Step 1: Per-source notes

For each source listed in `source-index.md`, read it fully and produce a per-source note in `comprehension-artifacts/[source-slug].md`. Use [../../templates/per-source-note.md](../../templates/per-source-note.md) as the scaffold.

**Required fields:**

1. **Source title and class** (copy from source-index).
2. **Audience-relevant content extracted.** What does this source say or imply about the organization's audiences? Use direct paraphrase, not transformation. (Pass 2 is where transformation happens.)
3. **Distinctive vocabulary.** Phrases or terms the source uses that name audience cuts or audience behaviors. Capture verbatim — vocabulary is a strong signal of how the source thinks about audience.
4. **Distinctive evasions.** What this source notably does *not* say or does *not* name. If a peer dossier discusses every audience type but never mentions younger donors, that absence is data.
5. **Surprises.** Things in the source that contradicted your initial expectations (from `initial-expectations.md`). Name the expectation and what the source actually showed.
6. **Conflicts.** Things in the source that contradict other sources read so far. Name both.
7. **Gaps.** What you expected to find in this source but didn't.

**Write per-source notes at the moment of reading.** Do not batch them. The observational fields lose fidelity if delayed.

---

## Step 2: Signal log

Maintain a running file `comprehension-artifacts/signal-log.md` as you work through Pass 1. Use [../../templates/signal-log.md](../../templates/signal-log.md).

Whenever a pattern becomes visible across two or more sources, write it down. The signal log is rough — it's the build agent's working notes. Patterns that recur get refined in Pass 2; patterns that turned out to be single-source noise get dropped.

Format:
```markdown
## [Pattern name in source vocabulary if possible]

- **First observed:** [Source X]
- **Recurring in:** [Source Y, Source Z]
- **What the pattern is:** [one sentence]
- **Why it might matter:** [one sentence on audience-relevance]
- **Open question:** [if any]
```

---

## Step 3: Expectations-vs-findings reflection

Once all sources have per-source notes, return to `initial-expectations.md` and write a reflection at the bottom under `## Reflection (post Pass 1)`. For each initial expectation:

- **Confirmed:** Sources confirmed this. Note the supporting sources.
- **Refuted:** Sources contradicted this. Note the contradicting sources and what they showed instead.
- **Refined:** Sources adjusted the picture. State the refined version.
- **Untested:** No sources addressed this expectation. Note whether the absence is a real gap or whether the question was misdirected.

Then write: "Things I expected to find but didn't." This is the negative space — expectations that no source addressed. Some are gaps in research coverage; others are signs the expectation was wrong; others are organizational findings (the organization doesn't think about this dimension at all, and that's data).

---

## Step 4: Conflicts log

Create `comprehension-artifacts/conflicts.md`. List every cross-source conflict surfaced during Pass 1.

Format:
```markdown
## Conflict: [short name]

- **Sources in conflict:** [Source X says A; Source Y says B]
- **Audience-relevance:** [why this matters for audience dimensions]
- **Resolution candidate:** [if obvious]
- **Status:** [open / proposed resolution]
```

Conflicts go to the user for resolution, but not yet. Pass 2 may resolve some conflicts by reframing the dimension. The Phase 3 design step surfaces the remaining ones.

---

## GATE: Pass 1 complete

Before ending Session A, write the following statements to `process-log.md`:

- "Per-source notes complete: [N] sources, [N] artifacts in `comprehension-artifacts/`."
- "Signal log entries: [N] patterns logged."
- "Expectations reflection complete: [N] confirmed, [N] refuted, [N] refined, [N] untested, [N] things expected but not found."
- "Open conflicts logged: [N]."

Update `build-state.md`:
- Phase: 2 (Comprehend), Pass 1 complete
- Next: Pass 2 (after mandatory session break)
- Next phase file: this file, continuing from "Pass 2: Synthesis"

**STOP.** End Session A. The session break is mandatory. Do not continue into Pass 2 in the same session.

---

# Pass 2: Synthesis

**Begin in a new session.** Read `build-state.md` to confirm Pass 1 is complete. Re-read [../ARCHITECTURE.md](../ARCHITECTURE.md).

Sources are now mostly out of context. Recognition artifacts (per-source notes, signal log, expectations reflection, conflicts) are loaded. This is where dimension candidates and tested modeled-data become visible.

---

## Step 5: Surface the modeled-data picture

For each audience the organization addresses, produce a modeled-data picture. Use [../../templates/modeled-data-picture.md](../../templates/modeled-data-picture.md) as scaffold. Save to `comprehension-artifacts/modeled-data-[audience].md`.

**Required fields:**

1. **Audience identified.** "First-time individual donors evaluating climate giving." "Institutional foundation program officers in the conservation space." Describe by decision orientation, not biography.
2. **Motivations the model attributes to this audience.** What does the model believe moves them?
3. **Decision triggers.** What kinds of moments or information shift them?
4. **Common framings that resonate.** What framings does the model believe land?
5. **Common framings that repel.** What framings does the model believe cause withdrawal?
6. **Trust signals.** What kinds of evidence or framing build trust?
7. **Distrust signals.** What kinds of evidence or framing erode trust?
8. **Current moment.** What does the model believe this audience is currently navigating — sector dynamics, cultural moment, recent events?
9. **Identifiable references.** Where the model can name specific sources (published research, recurring journalism, polling, sector reports), list them with links where possible. Mark claims without identifiable sources as "model inference from aggregated training data."

**The modeled-data picture is treated as a source document being produced.** You are producing a Class D source for testing. Do not skip the references step — F0 sourcing discipline requires it.

---

## Step 6: Test the modeled-data picture against client/competitive sources

For each claim in the modeled-data picture, mark its status against Pass 1's recognition artifacts:

- **Confirmed:** Per-source notes or signal log support this claim. Module-eligible.
- **Refuted:** Per-source notes or signal log contradict this claim. Module-ineligible — note the conflict in the modeled-data document.
- **Refined:** Per-source notes adjust the claim. Write the refined version. Module-eligible.
- **Untested:** Recognition artifacts don't address the claim. Stays in process log; not module-eligible unless the cell that needs it ends up "modeled-only" (see ARCHITECTURE.md).

Mark each claim in `comprehension-artifacts/modeled-data-[audience].md` with its status. The marked file becomes the input to Phase 3 and Phase 4 for that audience.

---

## Step 7: Dimension candidates

The signal log identified cross-source patterns. The modeled-data picture identified motivations, decision triggers, and framings. Pass 2's synthesis step is to propose dimension candidates — cuts of the audience space that the sources together suggest are decision-meaningful for this organization.

**Process:**

1. Re-read the audience question (in `process-log.md`).
2. Re-read the signal log and the tested modeled-data pictures.
3. List dimension candidates. A dimension candidate is a cut of the audience space — e.g., "engagement stage," "decision authority," "channel," "motivation orientation." For each:
   - Name the cut
   - List 3–7 values along the cut (e.g., engagement stage: discovery / consideration / active / sustaining / lapsed)
   - Cite which signal log entries and which tested modeled-data claims support the cut
   - Note which suggested-default pair (if any) it overlaps with — see [ARCHITECTURE.md, Suggested Default Dimensions](../ARCHITECTURE.md#suggested-default-dimensions)

Aim for 3–6 dimension candidates. The Design phase will narrow to two (or two related 2D matrices).

Save dimension candidates to `comprehension-artifacts/dimension-candidates.md`.

---

## Step 8: Agent-needs document

What will the downstream library agent need to do with these audience profiles? List the kinds of generation tasks the library will be supporting:

- Long-form content (articles, reports, case studies)?
- Short-form content (social, email subject lines, ad copy)?
- Strategy documents (proposals, decks, briefs)?
- Conversational (chat, Q&A, response drafting)?
- Internal-facing or external-facing?

For each kind of task, name what the agent will need from an audience profile to do that task well. This shapes Phase 4 — sub-profile modules are written to serve the agent-needs, not to be exhaustive descriptions.

Save to `comprehension-artifacts/agent-needs.md`.

---

## GATE: Pass 2 complete

Before proceeding to Phase 3, write the following statements to `process-log.md`:

- "Modeled-data pictures produced and tested: [N] audiences, [N] confirmed claims, [N] refuted, [N] refined, [N] untested."
- "Dimension candidates: [N], with citations to signal log and tested modeled-data."
- "Agent-needs document complete: [list the kinds of tasks the library will support]."
- "Remaining open conflicts from Pass 1: [N]."

Update `build-state.md`:
- Phase: 2 (Comprehend), Pass 2 complete
- Next: Phase 3 (Design)
- Next phase file: `references/phases/PHASE_3_DESIGN.md`

**Continue into Phase 3 in the same session (Session B).** Pass 2 and Design belong together because dimension candidates feed directly into matrix construction.
