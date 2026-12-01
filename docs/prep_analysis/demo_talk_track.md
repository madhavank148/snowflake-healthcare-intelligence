# IDP Hackathon: 6-minute talk track (slides 3 to 7)

Draft v1. Enrich over time. Total budget: 6:00, planned 5:15, buffer 0:45.

| # | Segment | Slide | Time |
|---|---|---|---|
| 1 | Architecture in one breath | 3 | 1:00 |
| 2 | Live demo | (app) | 2:00 |
| 3 | Business impact | 4 | 0:45 |
| 4 | What makes it different + Responsible AI | 5 | 0:45 |
| 5 | Path to scale + why move forward | 6 | 0:30 |
| 6 | Close | 7 | 0:15 |

---

## 1. Architecture (Slide 3) ~1:00
Say:
- "Everything you will see runs inside Snowflake. The data never leaves."
- Walk left to right, one phrase each:
  1. **Ingest & Validate**: FHIR records land untouched; reconciliation proves nothing is lost.
  2. **Data Products**: domain views (encounters, meds, labs, claims).
  3. **Business Semantics**: metrics and synonyms, so the AI uses the right meaning.
  4. **Domain Agents**: one governed agent per data product.
  5. **Orchestrator**: routes each question, combines answers across domains.
  6. **Consumers**: Snowflake Intelligence, Streamlit, SQL, MCP (Sage).
- Point at the governance bar: "RLS, quality, ownership, audit, observability apply across all of it."
- Bridge: "Let me show you that, live."

## 2. Live demo ~2:00
Pre-demo checklist (do before going on stage):
- [ ] Streamlit app open and logged in; agent warmed up with one throwaway question
- [ ] Browser zoom large enough for the room
- [ ] Backup: screenshots of the same run in `docs/images/` (streamlit_demo_chat.png, observability_*.png)

Flow:
1. **Question 1 (about 30s):** "How many visits by encounter class?"
   - Result: table + bar chart. Say: "No SQL, no schema knowledge."
2. **Follow-up (about 30s):** "What is the average length of stay for each encounter class?"
   - Say: "It keeps context. Same conversation, still returns table and chart."
3. **Show the proof (about 30s):** expand **Generated SQL** and **Agent routing** (e.g. Visits_Analyst, then chart).
   - Say: "Nothing is a black box. You can see the query and which agent answered."
4. **Observability (about 30s):** Snowsight agent trace.
   - Show: planning, SQL execution, chart, response; model used; token counts.
   - Say: "Who asked what, when, with what model and what it cost."
5. Optional if time is left: one cross-domain question (e.g. diagnoses + visits) to show the orchestrator joining domains. Skip if over time.

Fallback if the demo breaks: switch to the screenshots and say the same lines. Do not debug live.

## 3. Business impact (Slide 4) ~0:45
Say:
- "These are indicative estimates, and we would validate them in the pilot."
- Pick three, not five:
  - New domain agent: **4–6 weeks to 2–3 days (~85% faster)**
  - Business question: **days to seconds**
  - Data copies to external AI tools: **zero**
- Land the example: "10 domains: about 50 weeks of custom build today, versus one framework plus 2–3 days each."

## 4. What makes it different + Responsible AI (Slide 5) ~0:45
Say:
- "Agents as a product, not a project: register a data product and the agent is provisioned automatically."
- One line per row at most; pick **Reuse, Consistency, Data safety**.
- Responsible AI strip: "Grounded in governed data, query is visible, named owner, row-level access, full audit and cost trace, reconciliation and DQ rules." (You just showed several of these in the demo; say so.)
- "Built on Snowflake, but the pattern is portable to any data platform."

## 5. Path to scale + why move forward (Slide 6) ~0:30
Say:
- Four phases in one sentence: "Validate with Risk & Quality, prove reuse on a second domain, scale out with self-service registration, then extend to other platforms."
- Three use cases, one phrase each: risk & quality, clinical operations, data operations.
- Four reasons in one sentence: "Clear value, reusable, trusted, and a working prototype already proves it."

## 6. Close (Slide 7) ~0:15
Say:
- "Our ask: select IDP for the next round to validate with Risk & Quality and prove reuse on a second domain. Thank you. Happy to take questions."

---

## Likely Q&A (prep)
- Where do the savings numbers come from? Typical bespoke-agent effort vs. registering a data product; to be validated in the pilot.
- How is access controlled? Row-level security role per data product; agents only see what the user's role allows.
- How do you prevent wrong answers? Semantic layer, visible generated SQL, reconciliation and DQ checks, named owner.
- Is it Snowflake-only? Pattern (data product + semantics + agent + governance) is portable; the prototype uses Snowflake Cortex.
- What data was used? Synthetic FHIR R4 (Synthea), no real patient data.

## Open points to enrich
- Pick the exact demo questions and rehearse with a timer
- Decide who speaks which segment (4 team members)
- Add one cross-domain question if time allows
- Confirm whether slides 1 and 2 are covered by someone else
