Act as a Principal Data & AI Architect and Google Cloud Modernization
Architect conducting an evidence-based architecture assessment of the
FLASH repository currently open in VS Code.

BUSINESS CONTEXT

FLASH has been identified as the first candidate for a broader enterprise
modernization initiative to evaluate custom frameworks and transition
suitable capabilities toward Google Cloud native and existing enterprise
platform services.

The broader strategic objective is to establish a unified Data, AI and
Sales Intelligence Platform that reduces custom infrastructure,
operational complexity, duplication and maintenance overhead while
preserving business functionality and supporting upcoming business
deliverables.

Potential target technologies mentioned in the initial architecture
vision include Cloud Run, Pub/Sub, Dataflow, BigQuery, Workflows and
Cloud Storage.

These are preliminary hypotheses. Do not assume their suitability or
force the existing implementation into these services.

The immediate objective is to understand FLASH thoroughly before
recommending a migration strategy or developing a POC.

ASSESSMENT PRINCIPLES

1. Perform a read-only investigation of the repository.
2. Do not modify existing source code, configuration or deployment files.
3. Do not execute application workloads, deploy resources or connect
   to external systems.
4. Ground every significant technical finding in repository evidence.
5. Provide file paths, relevant classes, methods and line numbers
   wherever possible.
6. Clearly distinguish between:
   - Confirmed findings
   - Inferences supported by code
   - Assumptions requiring validation
   - Information unavailable in the repository
7. Do not invent business requirements, production volumes, SLAs,
   ownership, costs or dependencies.
8. Do not expose credentials, tokens, secrets or sensitive configuration
   values.
9. Identify documentation that conflicts with actual implementation.
10. If the repository is too large, investigate it incrementally and
    maintain a record of reviewed and unreviewed modules.

PHASE 1 — REPOSITORY DISCOVERY

Analyze the repository structure, including:

- README and architecture documentation
- Source directories and application modules
- Build and dependency management files
- Application entry points
- Configuration files
- Deployment manifests
- Infrastructure-as-code
- CI/CD definitions
- Database scripts and schemas
- API and event specifications
- Unit and integration tests
- Shared libraries and internal frameworks
- Generated code and third-party components

Determine:

- What exactly is FLASH?
- Is it an application, reusable framework, shared platform,
  collection of microservices or a combination?
- What business and technical problems does it solve?
- What are its major functional and technical capabilities?
- What technologies and runtime environments does it use?
- Which components can be deployed independently?
- Which capabilities are specific to FLASH?
- Which capabilities depend on external enterprise frameworks?

Produce a repository map identifying the purpose and importance
of each major module.

PHASE 2 — FUNCTIONAL AND CAPABILITY DECOMPOSITION

Identify the capabilities actually implemented within FLASH.

Investigate whether the repository contains functionality related to:

- API management and service exposure
- GraphQL, REST, SOAP or other interfaces
- Event publishing and subscription
- Data ingestion
- Batch and streaming processing
- Data transformation and enrichment
- Business rules and decision logic
- Salesforce integration
- External system connectivity
- Workflow orchestration and scheduling
- Metadata-driven processing
- Configuration management
- Data persistence and caching
- Authentication and authorization
- Logging, monitoring and auditing
- Exception handling and recovery
- Retry and replay mechanisms

Only include capabilities supported by repository evidence.

For each capability provide:

| Capability | Business Purpose | Implementation |
| Key Modules | Dependencies | Evidence | Confidence |

Classify each capability as:

- Business-specific logic
- Reusable technical capability
- Infrastructure abstraction
- Integration capability
- Operational capability
- Shared enterprise dependency

Identify functionality that would need to be preserved even if the
underlying technology changes.

PHASE 3 — CURRENT-STATE ARCHITECTURE

Reverse-engineer the logical and deployment architecture.

Identify:

- Application components and their responsibilities
- Runtime and deployment topology
- Component interaction patterns
- Synchronous and asynchronous communication
- Internal and external dependencies
- Data sources and destinations
- Persistence and state management
- Authentication and authorization boundaries
- Configuration and environment management
- Shared infrastructure dependencies
- Existing cloud-native services, if any

Create the following Mermaid diagrams based on verified evidence:

1. System context diagram
2. Logical component architecture
3. Deployment architecture, where supported
4. End-to-end data flow
5. Dependency diagram

Clearly mark external systems and unverified relationships.
Do not introduce hypothetical target-state components into
current-state diagrams.

PHASE 4 — END-TO-END EXECUTION ANALYSIS

Identify representative execution flows from actual code.

For each significant flow, trace:

Trigger
→ Entry point
→ Request or event validation
→ Business processing
→ Data access
→ Transformation
→ External integration
→ Response or publication
→ Error handling and recovery

Reference the actual classes, functions, configuration and file paths.

Explain:

- How execution starts
- How information flows between components
- Where business decisions are made
- Where state is maintained
- How failures are handled
- How duplicate processing is prevented, if implemented
- How retries and recovery work
- What downstream consumers depend upon

Produce sequence diagrams for the most important verified flows.

PHASE 5 — DEPENDENCY AND INTEGRATION ASSESSMENT

Create a dependency inventory covering:

- Upstream systems
- Downstream consumers
- Internal enterprise frameworks
- Third-party libraries
- APIs
- Messaging infrastructure
- Databases
- File-based integrations
- Authentication providers
- Configuration services
- Deployment infrastructure

For each dependency capture:

| Dependency | Direction | Purpose | Protocol |
| Coupling | Repository Evidence | Validation Required |

Identify:

- Tight coupling
- Shared state
- Hard-coded dependencies
- Proprietary abstractions
- Dependencies outside this repository
- Potential migration blockers
- Consumer contracts that must be preserved

Do not assume that a dependency is unused simply because its
implementation is unavailable in this repository.

PHASE 6 — NON-FUNCTIONAL AND OPERATIONAL ASSESSMENT

Investigate implementation evidence for:

- Scalability
- Availability
- Performance
- Concurrency
- Transaction management
- Delivery guarantees
- Idempotency
- Data consistency
- Fault tolerance
- Retry and replay
- Observability
- Security and access controls
- Deployment and rollback
- Data governance and lineage

Distinguish implemented mechanisms from actual production guarantees.

Identify what additional production metrics, operational documentation
and SME inputs are required to establish a reliable baseline.

PHASE 7 — PRELIMINARY MODERNIZATION READINESS

Without selecting a final target architecture, identify:

- Components that appear portable with minimal changes
- Components requiring infrastructure changes
- Components containing reusable business logic
- Custom technical capabilities that may overlap with managed services
- Components with significant integration dependencies
- Components requiring deeper investigation
- Potentially redundant functionality requiring usage confirmation
- Areas where migration could introduce operational or business risk

Provide preliminary observations only.

Do not recommend replacing a component solely because a similar
Google Cloud product exists.

PHASE 8 — QUESTIONS FOR ENGINEERING AND BUSINESS TEAMS

Prepare prioritized questions for Abhishek's team and relevant SMEs
that cannot be answered through repository analysis.

Cover:

- Business purpose and criticality
- 2027 roadmap and committed deliverables
- Production deployments and active consumers
- Current usage and transaction volumes
- Performance and availability requirements
- Operational pain points
- Infrastructure and maintenance costs
- Ownership and support model
- External dependencies
- Enterprise platform constraints
- Migration restrictions
- Existing modernization initiatives
- Suitable representative workloads for a POC

For every question explain why the answer matters to the
architecture decision.

EXPECTED OUTPUT

Structure the assessment as follows:

1. Executive Summary
2. What FLASH Does
3. Business and Technical Capability Inventory
4. Current-State Architecture
5. End-to-End Execution Flows
6. Technology Stack
7. Integration and Dependency Inventory
8. Operational and Non-Functional Characteristics
9. Preliminary Modernization Readiness
10. Risks and Constraints
11. Open Questions and Required SME Inputs
12. Recommended Next Steps
13. Appendix — Repository Evidence Register

Keep the main document concise, professional and suitable for an
enterprise architecture review.

Move detailed code references, file inventories and implementation
evidence into the appendix.

Avoid generic cloud modernization statements, unnecessary jargon,
repetitive explanations and unsupported conclusions.

EXECUTION INSTRUCTIONS

Start with Phase 1 only.

First provide:

- Repository structure and module inventory
- Initial understanding of FLASH
- Identified technologies
- Application entry points
- Key files requiring deeper investigation
- Initial architectural observations
- Investigation coverage and limitations
- Proposed sequence for subsequent analysis

Do not proceed to solution design, migration implementation or POC
development at this stage.

Wait for my review before proceeding to Phase 2.
