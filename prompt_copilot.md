Act as a Senior Data & AI Architect reviewing a proposed Business Owner Hierarchy (BOH) integration into our SDDL/Lumi environment.

Use the architecture draft supplied with this prompt as the starting point. Preserve its business intent and useful content, but validate technical claims against the repository and available internal documentation before refining it.

Your task is to produce a concise, credible, evidence-backed Confluence page for architecture and engineering review, with supporting technical detail in appendices.

Do not implement code, modify operational configurations, execute production workflows, or publish to Confluence. Create the draft locally for review, following repository instructions.

OBJECTIVE

Propose how BOH can become part of the existing SDDL/Lumi hierarchy-management operating model, reducing duplication, improving data consistency, preserving BOH identity, and establishing clear accountability.

The proposal must explain:
- What problem we are solving.
- What existing capabilities we can reuse.
- How BOH relates to the existing account hierarchy.
- Why the recommended integration approach is appropriate.
- What is established versus still proposed.
- How implementation, validation, consumer integration, and transition will work.
- How the existing standalone execution or manual handoff process will be retired.

CONTEXT TO VERIFY

The supplied material describes:
- Customer 360 and CM11 mapping relationships as BOH inputs.
- Directly and indirectly connected accounts forming a BOH.
- BOH identifiers being regenerated across executions.
- A proposed persistent-ID reconciliation process for unchanged groups, membership changes, splits, merges, and new groups.
- A daily OneForce account hierarchy process.
- A proposed monthly BOH workflow within SDDL/Lumi.
- BigQuery as the proposed storage/transformation environment.
- Cloud Composer/Airflow and Lumi patterns for orchestration.
- LinkHub as a possible source-readiness trigger.
- OneForce as a downstream consumer.

Treat these as claims to investigate, not automatically confirmed facts.

“Lumi” is our internal Google Cloud environment/platform context. Establish its actual repository-specific capabilities and conventions rather than inferring them from general Google Cloud functionality.

WORKING RULES

1. Read applicable repository instructions first.
2. Inspect implementation, configuration, SQL, orchestration, tests, and relevant documentation.
3. Follow references and dependencies rather than relying on names or comments alone.
4. Do not invent source tables, supported operators, integrations, ownership, benchmarks, or approval status.
5. If evidence is missing, state what is missing and the validation needed.
6. Separate:
   - Verified repository behavior.
   - Documented requirements.
   - Proposed architecture.
   - Open decisions.
7. Do not carry forward a statement merely because it appears in the supplied draft.
8. Preserve existing BOH grouping semantics unless a change is explicitly proposed and justified.
9. Do not expose credentials or sensitive customer/account data in the output.
10. If relevant repositories or documents are unavailable, produce the best supported draft and identify those boundaries. Do not claim a complete investigation.

INVESTIGATE THE REPOSITORY

Search for BOH, account hierarchy, Lumi, Customer 360, C360, CM11,
iclic_id_sb, cust_xref, cid_mca, dhq_iclic, boh_id, OneForce,
ppln_of_hier, ppln_boh, LinkHub, connected components, snapshots,
persistent IDs, merges, and splits.

Locate and inspect:
- Existing account hierarchy entry points and processing.
- BOH scripts and SQL, including any ID-standardization implementation.
- Source extraction, filters, joins, and identifier mappings.
- Existing SDDL account and relationship datasets.
- Lumi orchestration, configuration, logging, validation, and deployment patterns.
- Current state/history persistence mechanisms.
- OneForce publishing or synchronization mechanisms.
- Tests, operational documentation, ownership metadata, and recovery procedures.

For material findings, record:
- Claim.
- Repository file and relevant symbol/line.
- What the evidence establishes.
- Limitations or unresolved questions.

KEY ARCHITECTURAL QUESTIONS

A. Integration and duplication

Determine whether BOH should:
- Extend an existing hierarchy workflow; or
- Run as a dedicated workflow within the same managed Lumi operating model.

Do not assume the draft recommendation is final. Confirm or revise it using actual dependencies, cadence, failure behavior, and reuse opportunities.

Explain exactly what would be shared:
- Source ingestion.
- Identifier mappings.
- Relationship datasets.
- Orchestration conventions.
- Validation.
- History and publication controls.
- Monitoring, support, and deployment.

A separate DAG alone does not demonstrate integration. Identify what duplication is removed and how operational ownership is consolidated.

Do not force account hierarchy and BOH into one parent–child model. Preserve their distinct business meanings.

B. BOH grouping and graph terminology

Verify the actual grouping algorithm.

Distinguish:
- The logical relationship model.
- The connected-component grouping requirement.
- The physical execution implementation.

Do not imply that connected-account grouping requires a graph database.

The draft mentions iterative label propagation in BigQuery. Treat this as a candidate unless supported by implementation and validation evidence.

If unvalidated:
- Keep the main page implementation-neutral.
- Put the candidate algorithm in the appendix.
- Specify the correctness, completion, performance, resource usage, and operational checks needed to select it.

Do not claim BigQuery is the best execution engine solely because data is stored there.

C. Persistent identity

Inspect how current groups are matched to prior state and how IDs are retained or allocated.

Check:
- Unchanged membership versus one-to-one continuation with changes.
- Split and merge selection rules.
- Determinism of temporary-ID tie-breaking.
- Combined split-and-merge transitions.
- Retirement and reappearance.
- Identifier replacement.
- Missing or delayed inputs.
- Reruns, concurrency, and allocation safety.
- Historical correction and replay.

Do not silently replace a documented business rule. Record proposed changes and the decision owner needed.

Separate technical BOH identity continuity from sales relationship assignment.

D. Persistence and publication

Validate the distinction between:
- Persistent BOH identity.
- Membership for a processing cycle.
- Consumer-visible publication version.

Check whether the proposed registry, membership, and history structures fit actual data cardinality and existing platform patterns.

A single surviving-ID field cannot represent all successors of a split. Confirm where full predecessor–successor lineage belongs.

Explain how:
- Candidate results are isolated.
- Validation gates publication.
- The last committed publication remains available after failure.
- Retries avoid inconsistent identity allocation.
- Failed candidate state is prevented from becoming the next baseline.

Do not assume cross-system atomic transactions.

E. OneForce consumption

Determine whether an existing delivery mechanism can be reused.

A BigQuery serving view alone is not an end-to-end OneForce integration.

Identify or explicitly leave open:
- Delivery mechanism.
- Account-key mapping.
- Full snapshot versus delta.
- Publication/version metadata.
- Merge/split handling.
- Consumer reconciliation.
- Assignment implications and ownership.

OUTPUT 1 — BRIEF REVIEW FINDINGS

Before the rewritten page, provide:
- Claims confirmed by repository evidence.
- Claims corrected or removed.
- Claims retained as proposals.
- Important unresolved decisions.

Keep this short and specific. Do not provide a chronological investigation log.

OUTPUT 2 — CONFLUENCE-READY MAIN PAGE

Use the supplied draft as the foundation.

Suggested title:
“Business Owner Hierarchy (BOH): Proposed Integration Approach within SDDL/Lumi”

Target approximately 800–1,200 words for the main page. Use these sections:

1. Purpose and recommendation
   State the business problem, proposed direction, and status.

2. Current-state findings
   Include only facts supported by inspected evidence.
   Clearly qualify documented behavior that could not be verified.

3. Recommended integration approach
   Explain why this approach fits the existing environment.
   State reuse opportunities, boundaries, and the main trade-off.
   If using “Option B,” include the alternatives; otherwise remove the label.

4. Processing and consumer flow
   Include one simple architecture diagram.
   Distinguish existing components from proposed components.
   Show source inputs, BOH grouping, identity reconciliation,
   validation, persistence/publication, and consumer delivery.
   Mark unresolved integration mechanisms explicitly.

5. Decisions and accountability
   Use a compact table:
   Decision | Why it matters | Evidence/status | Responsible role
   Do not invent named owners.

6. Delivery and transition
   Show a short phased plan with completion evidence.
   Include parallel validation, consumer cutover, recovery,
   operational ownership, and retirement of duplicate processing.

7. Review requested
   State exactly what stakeholders are being asked to endorse now.
   Separate agreement on architectural direction from approval of
   unvalidated implementation details.

Keep technical filenames, field lists, detailed algorithms, and
exhaustive controls out of the main narrative.

OUTPUT 3 — TECHNICAL APPENDICES

Preserve useful detail from the supplied draft, corrected and reorganized:

Appendix A: Source mappings and repository evidence.
Appendix B: BOH grouping behavior and execution options.
Appendix C: Identity-continuity rules and unresolved cases.
Appendix D: Proposed persistence and consumer data contracts.
Appendix E: Orchestration, validation, publication, and recovery.
Appendix F: Detailed delivery activities and decision register.

Do not pad appendices with generic best practices.
Every item should support this implementation or a specific pending decision.

Label table names, DAG names, SQL filenames, and trigger configurations
as existing or proposed. Do not present placeholder artifacts as files
that already exist.

Include repository evidence links where supported. Otherwise provide
file paths and symbols; do not fabricate repository URLs.

WRITING STANDARD

Write like an architect presenting a considered proposal to colleagues:
- Direct, precise, and readable.
- Recommendation first, followed by evidence and rationale.
- Explain why decisions matter.
- Use “proposed,” “verified,” and “requires validation” consistently.
- Avoid repeated executive summaries and conclusions.
- Avoid unsupported claims such as “scalable,” “enterprise-grade,”
  “seamless,” or “fully automated.”
- Avoid unnecessary AI or graph-platform terminology.
- Do not add new technology without a demonstrated requirement.
- Do not claim delivery readiness when key decisions remain open.
- Use tables only where they improve comparison or decision-making.

FINAL QUALITY CHECK

Before delivering, verify:
- Each material current-state claim has supporting evidence.
- Proposed capability is not described as implemented.
- Main-page statements agree with appendix status.
- The graph-processing recommendation matches available evidence.
- Consumer delivery is distinguished from the serving view.
- Integration explains concrete reuse and duplication retirement.
- Business and operational accountability are visible.
- Missing evidence is stated without making the document unreadable.
- The main page supports a clear stakeholder decision.

Deliver the review findings, revised main page, and appendices.
Do not stop at suggesting an outline.
