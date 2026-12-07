Business Owner Hierarchy (BOH): Proposed Integration Approach within SDDL/Lumi

Status: Proposed — subject to source, processing, and consumer validation

1. Purpose and recommendation

BOH groups related commercial customer accounts using Customer 360 and CM11 mapping relationships. The initiative aims to preserve these groupings while introducing consistent BOH identifiers, historical traceability, and managed delivery to OneForce and approved downstream consumers.

The recommendation is to bring BOH processing into the existing SDDL/Lumi operating framework as a dedicated workflow. This workflow would reuse applicable data assets, orchestration, configuration, logging, validation, and deployment patterns.

BOH would remain logically distinct from the OneForce account hierarchy. The proposed monthly processing would also remain outside the daily account hierarchy execution chain, subject to confirmation of source availability and consumer freshness requirements.

The objective is a common management and support model for hierarchy-related processing, with the existing separate BOH execution and handoff steps retired after successful transition.

2. Problem being addressed

The existing BOH design identifies related accounts through direct and indirect relationships. However, regenerating BOH IDs across executions can give an unchanged customer grouping a different identifier. This makes historical comparison and downstream use of the ID difficult.

The integration must address three requirements:
- Identity continuity: preserve BOH IDs according to agreed rules when groupings continue across processing cycles.
- Consistent delivery: publish validated account-to-BOH membership with sufficient history to explain changes.
- Operational accountability: establish ownership for business rules, execution, recovery, and downstream consumption within the SDDL/Lumi operating model.
The initial scope preserves the documented BOH grouping semantics. Any change to grouping or identity-continuity rules requires explicit agreement.

3. Why a dedicated workflow within Lumi

The current design describes different processing patterns for account hierarchy and BOH:
Consideration	Account hierarchy	Proposed BOH processing
Business purpose	Represent CRM account and asset hierarchy relationships	Group accounts connected through qualifying customer relationships
Processing cadence	Daily, as described in the current document	Monthly, subject to source readiness and business confirmation
Processing responsibility	Maintain the account hierarchy	Derive BOH membership, reconcile persistent IDs, and retain history


A dedicated BOH workflow allows its processing and recovery to be managed without adding a monthly dependency to the daily account hierarchy chain.

This separation introduces a dependency-management responsibility: the workflow must use agreed source versions and make the BOH publication cycle visible to consumers. A daily account hierarchy refresh does not imply a daily BOH refresh.

A dedicated workflow alone does not deliver consolidation. The implementation must demonstrate reuse of applicable inputs and platform controls, assign operational ownership, and replace the existing BOH execution path.

4. Proposed processing and integration

The proposed processing flow is:
Validate source readiness and select input versions
                         ↓
Prepare qualifying account relationships
                         ↓
Derive BOH account groups using existing grouping rules
                         ↓
Reconcile IDs against the previous applicable committed state
                         ↓
Validate candidate membership, identity, and history
                         ↓
Publish the accepted BOH version for downstream consumption
The last successfully published BOH version should remain available if a new processing cycle fails validation.

The main integration points are:
Integration area	Proposed approach	Validation needed
Source data	Use Customer 360, CM11 mapping, and the applicable account population	Confirm source contracts, identifiers, completeness, and cycle alignment
Shared SDDL assets	Reuse existing account and relationship datasets where equivalent	Demonstrate that coverage and relationship meaning match the BOH requirements
Orchestration	Use established Lumi execution and dependency-management patterns	Confirm the readiness trigger; LinkHub remains a proposed mechanism
BOH computation	Preserve the existing direct and indirect account-grouping behavior	Validate the execution method against existing results and representative volumes
Persistence	Maintain BOH identity, membership snapshots, and transition history in the proposed SDDL data layer	Confirm the state-management and recovery design
Consumption	Expose validated BOH membership through an agreed serving interface	Confirm delivery, account-key mapping, versioning, and reconciliation with OneForce


BigQuery is the proposed SDDL storage and transformation environment described in the current design. The implementation of connected-component computation remains subject to technical validation; iterative SQL is a candidate rather than a committed algorithm.

The proposed serving view defines a data-access interface. The mechanism for transferring or synchronizing that data into OneForce remains to be agreed.

5. Identity continuity and publication controls

Each processing cycle would compare the derived BOH groups with the previous applicable committed state.

Unchanged groups retain their identifiers. New groups receive new identifiers. Membership updates, splits, and merges follow agreed continuity rules, with predecessor and successor relationships retained for investigation.

The implementation must:
- Keep persistent BOH identity separate from the temporary group identifier used during computation.
- Record membership changes even where the BOH ID remains unchanged.
- Prevent one persistent ID from identifying multiple distinct active groups.
- Preserve consistent IDs during retries.
- Prevent incomplete source data or failed processing from replacing the published BOH state.
The documented split tie-breaker and proposed alternative require resolution before implementation. Combined split-and-merge changes, retirement, reappearance, and historical corrections also require explicit handling.

BOH identity continuity does not, by itself, determine sales relationship ownership. Any resulting assignment changes must follow the agreed business process.

6. Decisions required before implementation
Decision	Required outcome	Proposed participants
Source and account identity	Confirm eligible population, source versions, normalized account key, and reusable SDDL datasets	Source owners and SDDL engineering
Workflow integration	Confirm monthly cadence, readiness trigger, and separation from the daily hierarchy chain	Lumi/SDDL engineering and consumer owners
Grouping implementation	Demonstrate matching membership results and acceptable runtime/resource usage	BOH engineering and Lumi platform team
Identity rules	Agree split/merge selection, tie-breaking, and remaining lifecycle cases	BOH business owner and engineering
Publication and consumption	Agree the OneForce delivery contract, version handling, and reconciliation	SDDL and OneForce owners
Accountability	Name owners for business rules, production support, exceptions, and consumer issues	Business and technology leads


These roles are proposed responsibilities; named ownership must be confirmed.

7. Delivery and transition
Stage	Deliverable	Completion evidence
Validate the baseline	Confirm current BOH behavior, source mappings, and applicable Lumi patterns	Agreed source contracts and representative reference outputs
Validate the execution approach	Evaluate BOH grouping within the supported Lumi environment	Equivalent group membership and measured runtime/resource usage
Implement identity and history	Add approved continuity rules, persistence, and publication controls	Correct results across representative monthly transitions and retries
Validate consumer integration	Exercise the agreed serving and OneForce delivery contract	Reconciled membership and publication versions
Transition to managed operation	Establish monitoring, recovery procedures, and support ownership	Accepted parallel-run results and operational readiness
Retire duplicate processing	Remove superseded execution and handoff steps	One agreed production path and confirmed consumer cutover


Detailed engineering estimates and dates follow validation of the outstanding decisions.
