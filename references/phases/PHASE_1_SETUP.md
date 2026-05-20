# Phase 1: Setup

**Session:** A (Setup + Comprehend Pass 1)
**Input:** User-supplied source path, output path, audience question, library handoff context.
**Output:** `source-index.md`, `process-log.md`, `build-state.md`, initial expectations document.

---

## Read first

Before doing any setup work, read [../ARCHITECTURE.md](../ARCHITECTURE.md) if you have not already. The source class taxonomy, runtime perspective, and audience question scoping are all referenced below.

---

## Step 1: Confirm the audience question

The audience question is what the organization would use these profiles to *decide*. It scopes dimension selection. If the user did not provide it at startup, ask now.

Acceptable forms:
- A decision: "How should our content shift between first-time prospects and active donors?"
- A distinction the organization is trying to act on: "What separates the funders who renew from the ones who lapse?"
- A capability the artifact should enable: "We need to write differently for our two main partner types."

Not acceptable forms:
- "Tell us about our audience." (Too generic to scope dimensions.)
- "Who is our audience?" (Description-shaped, not decision-shaped.)

If the user offers a description-shaped question, reframe it: "What would your team be using that audience picture to decide differently?"

Write the audience question, verbatim, into `process-log.md` under `## Audience Question`.

---

## Step 2: Load and classify sources

Read every file in `<SOURCE_PATH>`. For each source, classify into one of the four source classes (see [ARCHITECTURE.md, Source Classes](../ARCHITECTURE.md#source-classes)):

- **Class A:** Direct audience research (interviews, surveys, ethnographic notes)
- **Class B:** Competitive/sector research (peer dossiers, sector synthesis memos)
- **Class C:** Internal strategy and program documents (theory of change, strategic plans, brand guidelines)
- **Class D:** *Reserved.* Class D (LLM-modeled audience knowledge) is generated in Phase 2 Pass 2, not loaded here. Phase 1 inventories only file-based sources.

**Source ambiguity:** Some sources straddle classes (a peer-org case study written by the client may carry both Class B competitive analysis and Class C internal framing). Classify by primary character and note the secondary class in the source-index entry.

**Write `source-index.md`** with one entry per source:

```markdown
## [Source title]

- **Path:** [relative path from SOURCE_PATH]
- **Class:** [A / B / C, plus secondary if applicable]
- **Date / vintage:** [when this source was produced, if knowable]
- **Audience-relevant content:** [one sentence — what part of this source contributes to audience understanding]
- **Read status:** [pending / read / re-read]
```

The source-index is the reading checklist for Pass 1.

---

## Step 3: Write initial expectations

Before reading any source for substance, write what you (the build agent) expect to find about the audiences this organization addresses. This becomes the expectations-vs-findings baseline that Pass 1 tests against.

**For each audience the organization appears to address** (inferred from source titles, the audience question, and the library handoff context), write 2–4 expectations of the form:

> "I expect to find that [audience] is [motivated by / sensitive to / shaped by / distinguishing on] X."

These are predictions, not assertions. They will be confirmed, refuted, or refined during Pass 1.

Save expectations to `<OUTPUT_PATH>/initial-expectations.md`.

**Why this is required:** Without initial expectations, Pass 1 produces unstructured observation. Expectations create a frame against which surprises and confirmations become visible. The expectations-vs-findings artifact in Pass 1 is one of the most useful comprehension outputs — and it depends on this step.

---

## Step 4: Initialize working files

Create the following files in `<OUTPUT_PATH>`:

- **`build-state.md`** — Session resume state. Use [../../templates/build-state.md](../../templates/build-state.md) as scaffold.
- **`process-log.md`** — Running reasoning log. Use [../../templates/process-log.md](../../templates/process-log.md) as scaffold.
- **`comprehension-artifacts/`** — Empty directory; per-source notes go here in Phase 2 Pass 1.

Populate `build-state.md` with:
- Phase: 1 (Setup)
- Status: complete after this step
- Audience question (one line)
- Source count by class
- Next phase: 2 (Comprehend Pass 1)
- Next phase file: `references/phases/PHASE_2_COMPREHEND.md`

---

## Step 5: Note the library handoff context

If the user named an existing context library at startup ("this will feed into the library we built for [organization]") or said one is being built in parallel, note it in `process-log.md` under `## Library Handoff Context`. The build skill's Comprehend phase will read the matrix and modules; knowing the target library lets you avoid producing artifact shapes the library skill can't consume cleanly.

If no library is named, the artifact is built to the default handoff shape described in [ARCHITECTURE.md](../ARCHITECTURE.md#downstream-handoff-to-building-context-libraries).

---

## GATE: Phase 1 complete

Before proceeding to Phase 2 Pass 1, write the following statements to `process-log.md`:

- "Audience question: [verbatim from user]."
- "Sources loaded and classified: [N] total — [N_A] Class A, [N_B] Class B, [N_C] Class C."
- "Initial expectations written: [N] expectations covering [N] audiences."
- "Library handoff: [named library / no library / library being built in parallel]."

Update `build-state.md` to mark Phase 1 complete.

**Phase 1 stays in Session A** — continue directly into Phase 2 Pass 1.
