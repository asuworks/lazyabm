# ABM Factory: Intermediate Representations Between Pipeline Stages

## Discussion Document for the Science Team

**Date:** 2026-03-10  
**Purpose:** Define and discuss the machine-readable interfaces between the four stages of the ABM development pipeline (Design → Build → Output → Document). These interfaces are the contracts that enable AI agents to operate at each stage while maintaining traceability and scientific rigor.

---

## 1. Why JSON Schema?

We recommend **JSON Schema** over XML Schema for these interfaces. The reasoning:

**Pragmatic factors:**
- JSON is the native format for LLM API inputs and outputs. Every stage in our pipeline involves an AI agent reading or writing these structures; JSON eliminates a serialization layer.
- JSON Schema has mature validation libraries in every language our models might be built in (Python via `jsonschema`, JavaScript, Java, etc.).
- JSON is more readable for domain scientists who aren't software engineers. The Schelling example below is 200 lines of JSON that a sociologist can read and critique directly.

**Structural factors:**
- JSON Schema supports `$ref` for composable, nested definitions (we use this for the hierarchical action type in process schedules).
- JSON Schema's `oneOf`, `anyOf`, and `enum` constructs map well to the kind of "this concept either applies or doesn't" structure that pervades ODD.
- JSON is trivially convertible to YAML (for human editing) or to Python dicts (for programmatic construction).

**What we'd lose vs. XML:** XML has stronger support for mixed content (prose interleaved with structured data), which matters for the final ODD document itself. Our recommendation is: **use JSON for the pipeline interfaces, generate the final ODD as Markdown/HTML/DOCX** from the accumulated JSON context. The structured data *feeds* the document; it doesn't *replace* it.

---

## 2. Architecture: ODD as the Governing Schema

The critical design insight: **ODD is not just the output of Stage 4—it is the schema that governs the entire pipeline.**

The ODD protocol defines 7 elements. Our three intermediate representations map to these elements as follows:

| ODD Element | Stage 1 (Design) | Stage 2 (Build) | Stage 3 (Output) | Stage 4 (Document) |
|---|---|---|---|---|
| 1. Purpose and patterns | **Defined** | Referenced | **Evaluated against** | Narrated |
| 2. Entities, state variables, scales | **Defined** | Referenced + code-mapped | Used (as output schema) | Narrated |
| 3. Process overview and scheduling | **Defined** | Referenced + code-mapped | Executed | Narrated |
| 4. Design concepts (11) | **Defined** | Referenced | Implicitly validated | Narrated |
| 5. Initialization | Sketched (build_hints) | **Defined** | Executed | Narrated |
| 6. Input data | Sketched (build_hints) | **Defined** | Consumed | Narrated |
| 7. Submodels | Referenced (submodel_ref) | **Fully specified** | Executed | Narrated |

Notice the pattern: Elements 1–4 (Overview + Design Concepts) are **owned by Stage 1**, Elements 5–7 (Details) are **owned by Stage 2**, and Stage 3 **validates the whole thing** against the patterns defined in Element 1. Stage 4 then narrates the accumulated chain into human-readable prose.

This maps directly to ODD's own hierarchy: Overview first, then Details. The design stage produces the overview; the build stage fills in the details; the output stage tests the whole model; the document stage synthesizes everything.

---

## 3. The Three Interface Schemas

### 3.1 Stage 1 → Stage 2: Design Specification (`stage1_design_output.schema.json`)

**What it captures:** Everything a builder needs to know to implement the model, without implementation details. This is the "what" without the "how."

**Key structural decisions:**

- **Purpose and patterns are first-class citizens.** Patterns have explicit `role` fields ("must-reproduce" vs. "diagnostic") and `testable_criterion` fields. This forces the designer to be precise about evaluation criteria *before* building anything—a key ODD principle that is often violated in practice.

- **Entities have rich state variable metadata.** Each state variable declares its type, range, whether it's dynamic, and its units. This serves double duty: it structures the design conversation (the AI agent can ask "is this variable dynamic or static?") and it generates the state variable table for the final ODD.

- **The process overview uses a recursive `action` type.** Actions can contain sub-actions, supporting the hierarchical schedule format that ODD recommends for complex models.

- **Design concepts are all required, even when they don't apply.** Each concept has an `applies: boolean` field. This forces explicit consideration of all 11 concepts—matching ODD's guidance that even unused concepts should be acknowledged. The AI agent can flag when a concept seems relevant but the scientist marked it as not applying.

- **The `design_decisions_log` tracks rationale and HITL mode.** Every significant decision records who made it (human, AI-proposed, or AI-decided) and why. This is essential for TRACE documentation and for auditing the AI's contributions.

- **`build_hints` are optional and non-binding.** The designer can suggest a platform or flag known challenges, but the builder isn't bound by these. This maintains the separation between "what the model should do" and "how it should be implemented."

### 3.2 Stage 2 → Stage 3: Build Artifact (`stage2_build_output.schema.json`)

**What it captures:** Everything needed to run the model and understand how it maps to the design.

**Key structural decisions:**

- **`design_ref` with explicit deviations.** The build must declare which design version it implements and list any deviations. This catches the common problem where implementation drifts from specification—the AI agent can flag deviations that weren't approved.

- **`code_structure` maps ODD elements to code.** Following Grimm et al. 2020 Section 4.6, the build records which file and line range implements each ODD element. This is the "lifeline" the paper recommends for when the written description is ambiguous.

- **Submodels have formal specifications.** Each submodel declares its `specification_type` (equation, pseudocode, algorithm, etc.) and provides the actual specification in a `specification` field. The specification must be "precise enough for reimplementation"—this is the ODD gold standard.

- **Parameters are a first-class table.** Following ODD guidance, each parameter records its meaning, units, type, default, range analyzed, and source. The `used_in_submodels` field creates bidirectional traceability between parameters and the submodels that use them.

- **Verification records are included.** The build artifact includes test results and submodel explorations, following the ODD recommendation to "fully implement, calibrate, test, and explore each submodel before putting it in the full ABM."

### 3.3 Stage 3 → Stage 4: Simulation Output (`stage3_output.schema.json`)

**What it captures:** What experiments were run, what was found, and how the model performed against its stated patterns.

**Key structural decisions:**

- **Experiments follow MIASE-like structure.** Each experiment has a question, a design (factors, responses, replications), run metadata, and results. This follows Grimm et al. 2020 Supplement S7's guidance on describing simulation experiments.

- **`pattern_evaluation` closes the loop back to Stage 1.** Each pattern from the design's `purpose_and_patterns` gets an explicit evaluation: reproduced, partially reproduced, not reproduced, inconclusive, or not tested. This is the formal mechanism by which the pipeline validates itself.

- **Run-level metadata enables reproducibility.** Each run records its random seed, factor values, and status. The AI agent for Stage 4 can use this to describe the experimental design precisely.

- **Sensitivity results inform the ODD.** The sensitivity analysis feeds directly into the documentation of which parameters matter and which are robust—information that's critical for the Submodels section of the ODD.

---

## 4. The Schelling Segregation Example

The `examples/` directory contains filled-in instances of all three schemas for the Schelling Segregation Model. We chose this model because:

1. It's known across social sciences, ecology, and computational modeling.
2. It's simple enough to read in full (the design spec is ~200 lines of JSON).
3. It has clear patterns to evaluate against.
4. It illustrates every ODD element without requiring domain-specific knowledge.

**What to look at first:** Start with `schelling_stage1_design.json`. Read the `purpose_and_patterns` section—this is where the model's scientific claims are formalized. Then scan the `entities` section and notice how state variables are described with enough precision to generate code. Finally, look at `design_decisions_log` to see how HITL modes are tracked.

Then look at `schelling_stage3_output.json`, specifically the `pattern_evaluation` section. Notice how each pattern from Stage 1 gets a verdict with evidence. This is the pipeline validating itself.

---

## 5. Discussion Questions for the Team

### 5.1 Granularity of the Design Concepts

The current schema requires all 11 design concepts to be addressed. For models from some domains, certain concepts (e.g., Learning, Collectives) almost never apply. Should we:

- **(a)** Keep the current approach (always require all 11, even if just to say "not applicable")?
- **(b)** Allow a domain-level configuration that pre-filters which concepts are relevant?
- **(c)** Have the AI agent infer which concepts apply from the design and only ask about those?

The ODD protocol strongly recommends (a), but it creates friction for scientists whose models are far from the ecological ABM tradition.

### 5.2 Level of Detail in Stage 1 vs. Stage 2

Where should the boundary be between "design" and "build"? Currently:
- Stage 1 names the submodels and says what they do in prose.
- Stage 2 provides the equations, pseudocode, and parameter values.

But some domain scientists think in equations from the start. Should Stage 1 allow optional formal specifications of submodels, or should we keep it strictly at the "what, not how" level?

### 5.3 How Much Should the AI Agent Infer?

At **advisory HITL mode**, the AI suggests and the scientist decides. But how far should the AI go in pre-populating these schemas? For example:
- Given a paper, can the AI propose the full `purpose_and_patterns` section?
- Given a verbal description, can the AI propose entity types and state variables?
- Should the AI flag when a scientist's design seems inconsistent (e.g., claiming emergence but imposing the result via a rule)?

The prompt hierarchy framework suggests these are Level 2 questions: the AI needs meta-knowledge about what makes a good design, not just domain knowledge.

### 5.4 Handling Domain-Specific Extensions

ODD allows adding design concepts not in the standard 11. Some domains have recurring concepts (e.g., "institutional rules" in social science, "trophic levels" in ecology). Should we:
- Allow domain-specific schema extensions via a plugin mechanism?
- Maintain a registry of common extensions?
- Keep the schema strict and handle extensions in free-text fields?

### 5.5 The Rationale Problem

ODD strongly recommends documenting rationale for every design decision. In our schema, `rationale` fields are optional throughout. In practice, rationale is what distinguishes a scientifically credible model from an arbitrary one. Should we:
- Make rationale fields required?
- Have the AI agent prompt for rationale whenever it's missing?
- Keep them optional but track "rationale coverage" as a quality metric?

---

## 6. Next Steps

1. **Review the schemas and the Schelling example.** Each team member should read the example from their domain's perspective: would this schema capture the essential structure of one of your models?

2. **Pick your reference models.** Each scientist should select 1-2 models from their domain that they know intimately. We'll use these for Phase 1 (manual walkthrough) of the development process.

3. **Try filling in a Stage 1 schema for your model.** Don't worry about getting it perfect—the goal is to find where the schema doesn't fit your domain. Note every place where you thought "I can't express this" or "this field doesn't make sense for my model."

4. **Bring your notes to the next working session.** We'll use the cross-domain friction points to refine the schemas before building any AI agents.

---

## Files in This Package

```
schemas/
  stage1_design_output.schema.json     — Design → Build interface
  stage2_build_output.schema.json      — Build → Output interface
  stage3_output.schema.json            — Output → Document interface

examples/
  schelling_stage1_design.json         — Schelling model: filled-in design spec
  schelling_stage2_build.json          — Schelling model: filled-in build artifact
  schelling_stage3_output.json         — Schelling model: filled-in output results
```
