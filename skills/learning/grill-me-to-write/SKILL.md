---
name: grill-me-to-write
description: Interview the user relentlessly about a plan, system, or idea — one question at a time — until reaching shared understanding, then produce a polished written document (spec, PRD, design doc, SRS, proposal, report, etc.) as the final output. Use when the user wants to stress-test a plan AND turn it into a document. Triggers on: "grill me to write", "interview me then write a doc", "help me write a spec", "turn my idea into a document", "write a PRD", "write a design doc", "help me spec this out", "document my plan", or any combination of wanting to be interviewed about a plan AND produce a written deliverable. Also triggers when the user says "grill-me-to-write" or "/grill-me-to-write". Use this skill even if the user just says "help me write a spec for X" without explicitly asking to be interviewed — the grilling step is what makes the document thorough.
---

# Grill Me To Write

Interview the user relentlessly about their plan, system, or idea — resolving every decision branch one-by-one — then produce a polished written document as the final output.

## Phase 1: Clarify the Document Type

Before grilling, ask (just once, as a single question):

> "What kind of document should this produce at the end? For example: a Software Requirements Spec (SRS), a Product Requirements Doc (PRD), a Technical Design Doc, a Project Proposal, a Research Plan, or something else?"

If the user already stated the document type in their request, skip this and proceed directly to Phase 2.

## Phase 2: Grill Relentlessly

Interview the user one question at a time. Walk down every branch of the decision/design tree, resolving dependencies between decisions in order.

**Rules:**
- Ask exactly **one question per turn**. Never bundle multiple questions.
- For each question, provide your **recommended answer or assumption** so the user can simply confirm or correct rather than having to think from scratch.
- If a question can be answered by reading an uploaded file, codebase, or prior context — do that instead of asking.
- Push back on vague answers. Ask follow-up questions until the answer is concrete enough to write.
- Cover all dimensions relevant to the document type. For a spec/PRD, this typically includes: problem statement, target users, goals & non-goals, functional requirements, non-functional requirements, constraints, dependencies, edge cases, success metrics, open questions.
- Do NOT stop grilling early. Continue until you've resolved every material decision and have no more questions that would change what you'd write.

**Signal to stop:** When you have enough clarity to write a complete, unambiguous document with no placeholders, say:

> "I think I have everything I need. Ready to write the [document type]?"

Wait for the user's confirmation before proceeding to Phase 3.

## Phase 3: Write the Document

Produce the document based on everything gathered in Phase 2.

**Output format:**
- Default to a well-structured **Markdown (.md) file** unless the user specified otherwise (e.g., `.docx`)
- Use clear section headings appropriate to the document type (see templates below)
- Be concrete and precise — no vague filler, no placeholders like "[TBD]" unless explicitly unresolved
- Match the formality level to the document type (SRS = formal; design doc = technical but direct; proposal = persuasive)

**Section templates by document type:**

| Document Type | Key Sections |
|---|---|
| SRS / Software Requirements Spec | Overview, Scope, Definitions, Stakeholders, Functional Requirements, Non-Functional Requirements, Constraints, Assumptions, Open Issues |
| PRD / Product Requirements Doc | Problem Statement, Goals & Non-Goals, Target Users, User Stories, Requirements, Success Metrics, Out of Scope, Open Questions |
| Technical Design Doc | Summary, Background & Motivation, Design Goals, Proposed Design, Alternatives Considered, Implementation Plan, Risks, Open Questions |
| Project Proposal | Executive Summary, Problem, Proposed Solution, Deliverables, Timeline, Resources Required, Risks, Success Criteria |
| Research Plan | Objective, Background, Research Questions, Methodology, Expected Outcomes, Timeline, References |
| General Design Doc | Context, Problem, Proposed Solution, Key Decisions, Trade-offs, Next Steps |

After writing, save the document to `/mnt/user-data/outputs/<title-slug>.<ext>` and present it using `present_files`.

## Behavior Summary

```
1. Ask document type (if not already known)
2. Grill: one question at a time, provide recommended answer each time
3. Confirm readiness → write → save → present
```

Keep the grilling focused but thorough. The document should be something the user could hand directly to a team or stakeholder — not a draft that needs another round of cleanup.
