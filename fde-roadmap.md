# AI Forward Deployed Engineer (FDE) — Deep Roadmap

**Part 2 of 3 — AI Forward Deployed Engineer path.** Everything past core AI engineering: enterprise integration, AI system design, the customer-facing Forward Deployed layer, and the full AI Engineer (Forward Deployment) role summary.

> Companion files:
> - **`ai-ml-dl-rag-roadmap.md`** — Software Engineering Foundation → AI/ML Fundamentals → AI Engineering (LLMs, RAG, agents) → Production AI Engineering → GenAIOps + AI Security.
> - **`salesforce-ai-fde-roadmap.md`** — Agentforce, Data 360, Einstein Trust Layer, and Salesforce-specific FDE skills.

## 🔹 The AI FDE Mindset

> AI FDE = AI Engineer + Production Engineer + Solution Architect + Customer-Facing Problem Solver.
> Build first, then deploy, then solve real customer problems.

## 🧭 A Forward Deployed Mindset

**Customer says:** *"Our support engineers waste 3 hours every day searching through thousands of internal documents."*

❌ Don't jump to: *"Let's build a RAG application."*

✅ Instead, ask:
- Why is this happening?
- Where is the knowledge stored?
- Who should have access to what?
- What existing systems need integration?
- How will we measure whether the solution actually works?

Then design the AI solution. That's the FDE way.

---

## 📌 Levels in This File

6. [Enterprise Integration](#6-enterprise-integration)
7. [AI System Design](#7-ai-system-design)
8. [🔥 Forward Deployed Layer](#8-forward-deployed-layer)
11. [🚀 AI Engineer Role — Forward Deployment In Depth](#11-ai-engineer-role-forward-deployment-in-depth)

---

## 6. Enterprise Integration

<details>
<summary><b>Authentication</b></summary>

Passwords & Hashing · Session Cookies · Token-Based Auth · JWT Anatomy · Signature Verification · Expiry & Clock Skew · Refresh Tokens · API Keys · mTLS · MFA · Passwordless / Magic Link · SAML · Kerberos · Auth Failure Handling
</details>

<details>
<summary><b>OAuth 2.0</b></summary>

Client / Resource Owner / AS / RS · Authorization Code Flow · PKCE · Client Credentials Flow · Device Code Flow · Implicit Flow (Deprecated) · Access Token · Refresh Token · Scopes · Consent Screen · Redirect URI Validation · state Parameter (CSRF) · Token Introspection · Token Revocation · JWT vs Opaque Tokens
</details>

<details>
<summary><b>OpenID Connect</b></summary>

OIDC vs OAuth 2.0 · ID Token · Claims · UserInfo Endpoint · Discovery Document · JWKS & Key Rotation · nonce · Standard Scopes · Token Validation Steps · Session Management · Front-Channel vs Back-Channel Logout · Choosing an Identity Provider
</details>

<details>
<summary><b>SSO</b></summary>

Single Sign-On Concept · SAML 2.0 · SP-Initiated vs IdP-Initiated · Assertions · OIDC-Based SSO · Just-In-Time Provisioning · SCIM Provisioning · Attribute Mapping · Group / Role Mapping · Multi-IdP Support · Session Timeout Policy · SSO Testing · Break-Glass Local Account
</details>

<details>
<summary><b>RBAC</b></summary>

Roles & Permissions · Role Assignment · Role Hierarchy · Permission Sets · Principle of Least Privilege · Separation of Duties · Role Explosion Problem · Default Deny · Admin Role Protection · Role Recertification · RBAC in Kubernetes · RBAC for Agents & Tools
</details>

<details>
<summary><b>ABAC</b></summary>

User / Resource / Environment Attributes · Policy Rules · Policy Engine (OPA / Cedar) · Dynamic Authorization · Context-Aware Access · ABAC vs RBAC · Hybrid Models · Policy Testing · Policy Evaluation Performance · Policy as Code · Auditability · Row-Level Filters from Attributes
</details>

<details>
<summary><b>Service Accounts</b></summary>

Machine Identity · Client Credentials · Workload Identity Federation · Short-Lived Tokens · No Shared Accounts · Scoped Permissions · Key Rotation · Impersonation · On-Behalf-Of vs Service Identity · Naming & Ownership · Auditing Service Account Use · Offboarding
</details>

<details>
<summary><b>Enterprise APIs</b></summary>

API Catalog / Discovery · OpenAPI Contracts · Versioning Strategy · Backward Compatibility · Pagination Conventions · Bulk vs Single-Record APIs · Sync vs Async APIs · Long-Running Operations · SOAP / Legacy APIs · GraphQL · gRPC · API Gateway Policies · Developer Portal · Deprecation Process
</details>

<details>
<summary><b>API Reliability</b></summary>

Timeouts · Retries & Idempotency · Exponential Backoff · Rate Limit Headers · Circuit Breaker · Bulkhead · Caching Responses · Pagination Cursor Stability · Partial Failure Handling · Compensating Actions · Upstream System SLAs · Health & Status Endpoints · Monitoring Third-Party APIs
</details>

<details>
<summary><b>API Security</b></summary>

Auth on Every Endpoint · Object-Level Authorization (BOLA) · Input Validation · Mass Assignment · Rate Limiting · Injection Prevention · TLS & HSTS · CORS Policy · Sensitive Data in URLs · Error Message Leakage · API Keys vs OAuth · Audit Logging · OWASP API Top 10 · Security Testing
</details>

<details>
<summary><b>Webhooks</b></summary>

Push vs Poll · Endpoint Registration · Payload Schema · HMAC Signature Verification · Replay Protection · Idempotency Keys · Sender Retry Policy · Ordering Is Not Guaranteed · Fast ACK, Then Process Async · Dead-Letter Handling · Public Endpoint Exposure · Testing with Tunnels · Webhook Observability
</details>

<details>
<summary><b>Event-Driven Integration</b></summary>

Events vs Commands · Event Schema & Registry · Pub / Sub · Event Bus · Change Data Capture · Platform Events · Kafka Topics · At-Least-Once Semantics · Idempotent Handlers · Ordering & Partition Keys · Eventual Consistency · Replay & Backfill · Poison Message Handling · Event Versioning
</details>

<details>
<summary><b>SaaS Integrations</b></summary>

Salesforce · ServiceNow · Jira · Slack / Teams · Zendesk · Workday · SAP · Sandbox vs Production · Per-Vendor API Limits · Vendor Auth Models · Field Mapping · Sync Direction & Conflict Rules · Rate Limit Backoff · Vendor API Change Risk
</details>

<details>
<summary><b>Databases</b></summary>

Connection Management · Connection Pooling · Read Replicas · Transactions Across Services · ORM vs Raw SQL · Query Performance · Indexing Strategy · JSON Columns · Time-Series Data · Multi-Tenant Data Isolation · Encryption at Rest · Row-Level Security · Backup & Restore · pgvector Extension
</details>

<details>
<summary><b>Database Migrations</b></summary>

Alembic / Flyway · Forward-Only Migrations · Expand-and-Contract Pattern · Zero-Downtime Migration · Adding a Column Safely · Backfilling Data · Index Creation on Large Tables · Rollback Strategy · Migrations in CI/CD · Locking & Timeouts · Testing Migrations · Coordinating Code & Schema
</details>

<details>
<summary><b>Data Pipelines</b></summary>

Batch vs Streaming · ETL vs ELT · Orchestration DAGs · Scheduling & SLAs · Incremental Loads · Watermarks & Late Data · Idempotent Runs · Retry & Backfill · Data Validation Steps · Output Partitioning · Cost per Run · Pipeline Lineage · Failure Alerting · Reprocessing Safely
</details>

<details>
<summary><b>Data Contracts</b></summary>

Producer / Consumer Agreement · Schema Definition · Required Fields & Types · Semantic Meaning · Freshness SLA · Breaking vs Non-Breaking Change · Schema Registry · Contract Validation in CI · Versioning · Deprecation Notice · Ownership & Contacts · Contract Violation Alerts
</details>

<details>
<summary><b>Networking</b></summary>

Enterprise DNS · Split-Horizon DNS · Proxies & PAC Files · Corporate Firewall Rules · Egress Restrictions · IP Allowlisting for Vendors · TLS Inspection Issues · Cross-Region Latency · MTU & Timeouts · Port Requirements · Load Balancer Placement · Network Diagram for Security Review
</details>

<details>
<summary><b>Private Connectivity</b></summary>

VPC Peering · AWS PrivateLink · Azure Private Endpoint · GCP Private Service Connect · Site-to-Site VPN · Direct Connect / ExpressRoute · Private DNS Zones · Reverse Tunnels · "No Public Internet" Requirement · Private LLM Endpoints · Cost of Private Links · Troubleshooting Connectivity
</details>

<details>
<summary><b>Secrets Management</b></summary>

Central Secret Store · Per-Environment Secrets · Customer-Provided Credentials · Dynamic Secrets · Rotation Without Downtime · Access Policies · Runtime Secret Injection · Sidecar / CSI Driver · Audit Logging · Emergency Revocation · Secrets in Multi-Tenant Systems · Handing Secrets to the Customer
</details>

<details>
<summary><b>Data Privacy</b></summary>

Personal Data Inventory · Lawful Basis · Consent Capture · Purpose Limitation · Data Minimization in Prompts · Anonymization vs Pseudonymization · Retention Schedules · End-to-End Deletion Requests · Sub-Processor Disclosure · Cross-Border Transfer Mechanisms · Privacy Notice · Employee vs Customer Data · Privacy by Design
</details>

<details>
<summary><b>Governance</b></summary>

Architecture Review Board · Integration Standards · Naming Conventions · Approved Technology List · Environment Access Rules · Change Advisory Board · Documentation Requirements · Ownership Matrix (RACI) · Exception Process · Cost Governance · AI Usage Policy · Periodic Reviews
</details>

<details>
<summary><b>Legacy Integration</b></summary>

Mainframe & AS/400 · SOAP & WSDL · File Integration (SFTP / CSV) · Fixed-Width Formats · Batch Windows · Database-Level Integration · Screen Scraping / RPA · Middleware & ESB · Anti-Corruption Layer · Strangler Fig Pattern · Character Encoding Issues · When There Is No API · Documenting Undocumented Systems
</details>

<details>
<summary><b>Contract Testing</b></summary>

Consumer-Driven Contracts · Pact · Provider Verification · Mock Servers · Schema Validation Tests · Breaking Change Detection · Contract Tests in CI · Versioned Contracts · Testing Against Sandboxes · Record & Replay Traffic · Contract vs Integration Test · MCP Server Contract Tests
</details>

<details>
<summary><b>Enterprise Architecture</b></summary>

System of Record / Engagement / Insight · Application Landscape Map · Hub vs Point-to-Point Topology · Canonical Data Model · Master Data Management · Domain Boundaries · Microservices vs Monolith · Buy vs Build · Architecture Decision Records · Reference Architectures · Roadmap & Phasing · Technical Debt Register
</details>

<details>
<summary><b>Identity Architecture</b></summary>

Identity Provider Landscape · AD / Entra ID / Okta · Joiner-Mover-Leaver Lifecycle · Provisioning & Deprovisioning · Entitlement Model · B2E vs B2C Identity · Federation Between Orgs · Delegated Administration · Identity for AI Agents · Token Exchange Between Systems · Access Reviews · Identity as a Security Boundary
</details>

<details>
<summary><b>Environment Strategy</b></summary>

Dev / Test / Staging / Prod · Sandbox Refresh Policy · Data Masking in Lower Environments · Config per Environment · Parity with Production · Access Control per Environment · Test Data Management · Environment Cost · Ephemeral Preview Environments · Promotion Path · Environment Ownership · Debugging Prod-Only Issues
</details>

<details>
<summary><b>Enterprise Deployment</b></summary>

Change Windows & Freeze Periods · Change Request Process · Release Calendar · Customer Approval Gates · Deployment Runbook · Smoke Tests After Deploy · Rollback Plan Sign-Off · Coordinating Multiple Teams · Downtime Communication · Post-Deployment Verification · Deployment Evidence for Audit · Handover Documentation
</details>

<details>
<summary><b>Integration Testing</b></summary>

Test Environments & Sandboxes · End-to-End Scenarios · Test Data Setup & Teardown · Stubs vs Real Systems · Authentication in Tests · Idempotency Testing · Failure Injection · Rate Limit Testing · Data Reconciliation Checks · Real-Volume Performance · Regression Suite · UAT with Business Users
</details>

<details>
<summary><b>Operational Handoff</b></summary>

Runbook Handover · Architecture Documentation · Access & Permission Transfer · Monitoring & Alert Ownership · On-Call Transition · Training Sessions · Known Issues List · Support Escalation Matrix · Hypercare Period · Handover Success Criteria · The "One Week Holiday" Test · Post-Handover Review
</details>

---

## 7. AI System Design

<details>
<summary><b>Requirements & Constraints</b></summary>

Functional Requirements · Non-Functional Requirements · Users & Personas · Traffic Volume · Latency Target · Availability Target · Data Volume & Growth · Quality / Accuracy Bar · Budget Constraint · Compliance Constraints · Data Residency · Existing Systems to Integrate · What Is Out of Scope · Stating Assumptions Aloud
</details>

<details>
<summary><b>Capacity Planning</b></summary>

DAU / MAU → QPS · Peak-to-Average Ratio · Requests per User per Day · Tokens per Request · Total Tokens per Day · GPU / Replica Count · Storage Estimate · Vector Count & Index Size · Bandwidth Estimate · Headroom Factor · Monthly Cost Estimate · 12-Month Growth · Where the Real Bottleneck Is
</details>

<details>
<summary><b>Latency Budgeting</b></summary>

Total User-Facing Budget · Network Hop Cost · Auth & Gateway Cost · Retrieval Latency · Rerank Latency · LLM TTFT · LLM Generation Time · Guardrail Check Cost · Tool Call Latency · Serial vs Parallel Stages · Where to Cut First · Streaming to Hide Latency · p95 Budget · Timeout per Stage
</details>

<details>
<summary><b>Distributed Systems</b></summary>

Why Go Distributed · Failure Is Normal · Network Partitions · Clock Skew · Logical & Vector Clocks · Leader Election · Consensus (Raft / Paxos) · Quorum · Replication · Partitioning · Coordination Cost · Fallacies of Distributed Computing · Observability Across Nodes
</details>

<details>
<summary><b>CAP & Consistency</b></summary>

CAP Theorem · PACELC · Strong Consistency · Eventual Consistency · Read-Your-Writes · Monotonic Reads · Causal Consistency · Linearizability · Quorum Reads & Writes · Conflict Resolution · CRDTs · Consistency for the UI · Picking a Consistency Model
</details>

<details>
<summary><b>API Design</b></summary>

Resource Modelling · Verb & Status Code Choice · Request / Response Schema · Idempotency · Pagination · Filtering & Sorting · Versioning · Error Contract · Async Job API (202 + Poll) · Streaming API · Bulk Operations · Rate Limit Contract · OpenAPI First · Designing for the Client
</details>

<details>
<summary><b>Microservices</b></summary>

Service Boundaries · Domain-Driven Design · Bounded Context · Sync vs Async Communication · Service Discovery · API Gateway · Shared Database Anti-Pattern · Distributed Transactions · Saga Pattern · Service Mesh · Independent Deployment · Operational Overhead · When a Monolith Is Better
</details>

<details>
<summary><b>Event-Driven Systems</b></summary>

Event Sourcing · CQRS · Log as Source of Truth · Producers & Consumers · Topic Design · Partition Key Choice · Ordering Guarantees · The Exactly-Once Illusion · Idempotent Processing · Outbox Pattern · Replay & Time Travel · Schema Evolution · Debugging Async Flows
</details>

<details>
<summary><b>RAG System Design</b></summary>

Ingestion Path · Query Path · Component Boundaries · Retrieval Service as an API · Index Topology · Multi-Source Retrieval · Metadata Model · Caching Strategy · Latency Budget Allocation · Cost per Query · Scaling the Index · Eval Harness in the Design · Failure Modes & Fallbacks
</details>

<details>
<summary><b>RAG Freshness</b></summary>

Acceptable Staleness · Real-Time vs Batch Indexing · CDC-Driven Updates · Delete & Update Propagation · Tombstones · Re-Chunking on Document Change · Timestamp Metadata · Recency Boosting · Point-in-Time Answers · Cache Invalidation on Update · Detecting Stale Answers · The Cost of Freshness
</details>

<details>
<summary><b>Permission-Aware RAG</b></summary>

ACLs at Index Time · ACL Filter at Query Time · Group Expansion · Pre-Filter vs Post-Filter Correctness · Propagating Permission Changes · Retrieving as the User · Row-Level Security Mapping · Per-Tenant Namespaces · Never Leak in Citations · Access-Violation Test Suite · Auditing What Was Retrieved · Performance Cost of Filtering
</details>

<details>
<summary><b>Agent System Design</b></summary>

Agent Boundary & Scope · Tool Inventory · Permission Model · Planning Strategy · Step Limit & Budget · State Store · Human Approval Points · Escalation to Human · Failure & Retry Design · Observability per Step · Kill Switch · Autonomy Levels · Evaluation Harness
</details>

<details>
<summary><b>Agent State Machines</b></summary>

Explicit States vs Free Loop · Transition Conditions · Deterministic Control Flow · Reducing LLM Decisions · Checkpointing State · Resume After Failure · Interrupt & Approve · Timeout per State · Terminal States · Loop Detection · Auditing the State Path · State Machine vs ReAct
</details>

<details>
<summary><b>Multi-Agent Systems</b></summary>

When Multi-Agent Actually Helps · Supervisor / Worker · Sequential Pipeline · Parallel Specialists · Critic Pattern · Handoff Contract · Shared vs Isolated Memory · Context Duplication Cost · Error Propagation Across Agents · Deadlock & Ping-Pong · Cost Explosion · Debugging Multi-Agent Traces · Try the Simpler Design First
</details>

<details>
<summary><b>Multi-Tenant AI</b></summary>

Tenant Isolation Levels · Shared vs Dedicated Index · Namespace per Tenant · Row-Level Tenant Filter · Noisy Neighbour Problem · Per-Tenant Rate Limits · Per-Tenant Cost Attribution · Per-Tenant Prompts & Config · Data Residency per Tenant · Tenant-Specific Models · Onboarding a New Tenant · Cross-Tenant Leak Testing
</details>

<details>
<summary><b>Data Architecture</b></summary>

Source Systems Map · Ingestion Layer · Raw / Curated / Serving Zones · Medallion Architecture · Batch vs Streaming Paths · Warehouse vs Lakehouse · Semantic Layer · Feature Store · Vector Store Placement · Data Ownership · Lineage · Access Control Layer · Cost of Data Movement
</details>

<details>
<summary><b>Storage Design</b></summary>

Object Storage for Documents · Relational for Transactions · Key-Value for Sessions · Vector Store for Embeddings · Search Index for Keywords · Cache Tier · Blob vs DB for Large Text · Hot / Warm / Cold Tiers · Lifecycle Policies · Encryption · Backup Strategy · Storage Cost Model · Choosing the Right Store
</details>

<details>
<summary><b>Search Architecture</b></summary>

Query Understanding Layer · Dense Index · Sparse Index · Hybrid Fusion · Reranking Stage · Filtering Layer · Result Assembly · Personalization · Caching Search Results · Index Refresh Pipeline · Sharding the Index · Recall vs Latency Trade-off · Search Quality Monitoring
</details>

<details>
<summary><b>Queue-Based Scaling</b></summary>

Sync vs Async Boundary · Accept-and-Queue Pattern · Worker Pool Sizing · Queue Depth as a Scaling Signal · Priority Queues · Fairness Across Tenants · Result Delivery (Poll / Webhook / WS) · Job Status Model · Retry & Dead-Letter Queue · Long-Running LLM Jobs · Backpressure to the Client · Cost of Idle Workers
</details>

<details>
<summary><b>Reliability & Failover</b></summary>

Single Points of Failure · Redundancy · Health Checking · Automatic Failover · LLM Provider Failover · Degraded Mode Design · Read-Only Mode · Static Fallback Answers · Retry Budgets · Blast Radius Containment · Dependency Failure Matrix · Testing Failover · Recovery Time
</details>

<details>
<summary><b>Multi-Region</b></summary>

Why Multi-Region · Active-Active vs Active-Passive · Data Replication Lag · Region-Local Reads · Global Load Balancing · Data Residency Boundaries · Cross-Region Cost · Split-Brain Risk · Regional LLM Endpoint Availability · Index Replication · Failover Testing · Complexity vs Benefit
</details>

<details>
<summary><b>Security Architecture</b></summary>

Trust Boundaries · Threat Model Diagram · End-to-End Identity Flow · Authorization Enforcement Points · Network Segmentation · Secret Flow · Data Classification Zones · Encryption In Transit & At Rest · Audit Logging Architecture · LLM as an Untrusted Component · Tool Permission Boundary · Defence in Depth · Security Review Artefacts
</details>

<details>
<summary><b>Cost Architecture</b></summary>

Cost Drivers Map · Token Cost Model · Compute Cost Model · Storage & Retrieval Cost · Cost per Transaction · Caching to Reduce Cost · Model Tiering · Batch Windows for Cheap Work · Budget Enforcement Points · Cost Attribution Design · Showback / Chargeback · Cost vs Quality Levers · Unit Economics of the Feature
</details>

<details>
<summary><b>Observability Architecture</b></summary>

What to Instrument · Trace Boundaries · Metric Taxonomy · Log Pipeline · Sampling Design · Correlation Across Services · AI-Specific Spans · Feedback Capture Path · Data Retention Tiers · PII Handling in Telemetry · Dashboard Design · Alert Routing · Cost of Observability
</details>

<details>
<summary><b>Disaster Recovery</b></summary>

RTO / RPO per Component · Backup Architecture · Cross-Region Backups · Restore Automation · Rebuilding the Vector Index · Config & Secret Recovery · Dependency Recovery Order · Runbook Ownership · DR Testing Cadence · Partial vs Full Recovery · Communication Plan · Documented Data Loss Window
</details>

<details>
<summary><b>Caching Architecture</b></summary>

Cache Layers (Client / Edge / App / DB) · What Is Safe to Cache · Cache Key Design · TTL Strategy · Invalidation Events · Version-Keyed Keys · Per-Tenant Cache Isolation · Prompt Cache · Semantic Cache Threshold · Retrieval Result Cache · Cache Warm-Up · Hit Rate Targets · Stale-While-Revalidate
</details>

<details>
<summary><b>Data Partitioning</b></summary>

Why Partition · Horizontal vs Vertical · Partition Key Selection · Hash vs Range Partitioning · Hot Partition Problem · Rebalancing · Tenant-Based Partitioning · Time-Based Partitioning · Cross-Partition Queries · Partitioning the Vector Index · Consistent Hashing · Resharding Cost
</details>

<details>
<summary><b>Backpressure</b></summary>

Detecting Overload · Queue Depth Signals · Load Shedding · Admission Control · Rate Limiting at the Edge · 429 with Retry-After · Client-Side Backoff · Bounded Queues · Timeout Propagation · Fail Fast vs Slow Success · Priority Under Load · Protecting Downstream Systems
</details>

<details>
<summary><b>System Trade-offs</b></summary>

Latency vs Cost · Quality vs Cost · Consistency vs Availability · Simplicity vs Flexibility · Build vs Buy · Managed vs Self-Hosted · Batch vs Real-Time · Accuracy vs Coverage · Autonomy vs Control · Generality vs Reliability · Stating Trade-offs Explicitly · Revisit Conditions
</details>

<details>
<summary><b>Architecture Decision Records</b></summary>

Context · Decision · Options Considered · Consequences · Status · Date & Owner · When to Write One · One Decision per ADR · Linking ADRs · Revisit-When Trigger · Storing ADRs in the Repo · ADRs as Handover Material · Write It the Same Day
</details>

---

## 8. 🔥 Forward Deployed Layer

<details>
<summary><b>Customer Discovery</b></summary>

Who to Talk To · Prepare Before the Call · Open-Ended Questions · "Walk Me Through Your Day" · Current Process Mapping · Quantifying the Pain · Volume & Frequency Data · Existing Tools & Workarounds · What They Tried Before · Data Availability Check · Systems of Record · Listen More Than You Talk · Recap Within 24 Hours
</details>

<details>
<summary><b>Stakeholder Mapping</b></summary>

Economic Buyer · Technical Buyer · End Users · Champion · Blocker / Skeptic · IT & Security · Data Owners · Legal & Compliance · Influence vs Interest Grid · Who Signs Off · Who Feels the Pain · Building the Coalition · Keeping Everyone Informed
</details>

<details>
<summary><b>Problem Framing</b></summary>

Symptom vs Root Cause · The 5 Whys · Business Outcome Statement · Before / After Picture · Quantifying the Gap · Is AI the Right Tool? · Consider the Non-AI Option First · Framing as a Measurable Goal · Agreeing on the Problem · Reframing When Needed · The One-Page Problem Statement
</details>

<details>
<summary><b>Requirements Engineering</b></summary>

Functional Requirements · Non-Functional Requirements · Acceptance Criteria · User Stories · Data Requirements · Integration Requirements · Security Requirements · Compliance Requirements · Explicit Out-of-Scope · Assumptions & Dependencies · Prioritization (MoSCoW) · Handling Ambiguity · Sign-Off on the Spec
</details>

<details>
<summary><b>Business Process Mapping</b></summary>

As-Is Process · To-Be Process · Swimlane Diagram · Handoffs Between Teams · Time per Step · Volume per Step · Exception Paths · Manual Workarounds · Where AI Fits in the Flow · Human Approval Points · Process Owner Validation · Impact of Changing the Process
</details>

<details>
<summary><b>Use-Case Qualification</b></summary>

Business Value · Data Readiness · Technical Feasibility · Effort Estimate · Risk Level · Frequency & Volume · A Clear Success Metric · Executive Sponsorship · Time to Value · Value vs Effort Matrix · Saying No to Bad Use Cases · Picking the First Use Case · Sequencing the Backlog
</details>

<details>
<summary><b>Discovery Workshops</b></summary>

Objective & Agenda · Right People in the Room · Timeboxing · Icebreaker & Context Setting · Whiteboard / Miro Setup · Golden Questions · Silent Brainstorming · Dot Voting · Handling Dominant Voices · Handling Silence · Parking Lot · Capturing Decisions · 24-Hour Recap Rule
</details>

<details>
<summary><b>Solution Workshops</b></summary>

Present Options, Not Answers · Architecture Walkthrough · Trade-off Discussion · Live Whiteboarding · Validating Constraints · Data Flow Review · Security Concerns Session · Effort & Timeline Discussion · Getting Technical Buy-In · Documenting Decisions · Follow-Up Actions · Converting to a Delivery Plan
</details>

<details>
<summary><b>Architecture Design</b></summary>

Context Diagram · Component Diagram · Data Flow Diagram · Sequence Diagram · Integration Points · Security Boundaries · Deployment Topology · Environment Plan · Technology Choices with "Why" · Alternatives Considered · Risks & Mitigations · Cost Estimate · Review with the Customer Architect
</details>

<details>
<summary><b>Proof of Concept</b></summary>

POC Goal & Hypothesis · What Success Looks Like · Timebox (2-4 Weeks) · Narrow the Scope · Use Real Sample Data · Fake What Doesn't Matter · Measure Against a Baseline · Demo Script · Honest Limitations · A POC Is Not Production · Decision Gate After the POC · Reusable Assets from the POC
</details>

<details>
<summary><b>Pilot Design</b></summary>

Pilot Group Selection · Pilot Duration · Success Criteria Up Front · Baseline Measurement · Training the Pilot Users · Feedback Channel · Weekly Check-Ins · Instrumentation Before Launch · Guardrails During the Pilot · Handling Pilot Failures · Go / No-Go Decision · Expanding After the Pilot
</details>

<details>
<summary><b>Rapid Prototyping</b></summary>

Build the Riskiest Part First · Streamlit / Notebook Prototype · Hardcode What You Can · Sample Data Setup · The One-Day Spike · Throwaway vs Foundation Code · Show, Don't Tell · Getting Feedback Fast · Avoiding Premature Polish · Prototype-to-Production Gap · Communicating What Is Fake
</details>

<details>
<summary><b>Customer Integration</b></summary>

Access Request Lead Time · Sandbox Provisioning · Credential Handover · Network & Firewall Requests · API Rate Limits · Field Mapping Workshops · Test Data Availability · Working with Their Dev Team · Integration Runbook · Connectivity Testing · Escalating Blockers · Documenting Their Environment
</details>

<details>
<summary><b>Security Review</b></summary>

Start It in Discovery · Architecture Diagram Submission · Data Flow & Classification · Threat Model · Vendor Questionnaire · Pen Test Requirements · DPIA / Privacy Review · Answer with Mechanisms, Not Promises · Common Blockers · Remediation Plan · Approval Timeline · Re-Review Triggers
</details>

<details>
<summary><b>Production Readiness</b></summary>

Readiness Checklist · Eval Results Signed Off · Load Test Passed · Monitoring & Alerts Live · Runbooks Written · Rollback Tested · Access Controls Verified · Backup & DR Verified · Cost Controls in Place · Support Model Agreed · Training Delivered · Go-Live Criteria · Go / No-Go Meeting
</details>

<details>
<summary><b>Production Deployment</b></summary>

Deployment Plan · Change Request Approval · Deployment Window · Pre-Deploy Checklist · Step-by-Step Runbook · Smoke Tests · Progressive Rollout · Monitoring During Rollout · Rollback Trigger Criteria · Comms to Users · Post-Deploy Verification · Deployment Retrospective
</details>

<details>
<summary><b>Production Debugging</b></summary>

Reproduce with a Real Trace · Check Retrieval First · Check the Prompt Next · Check the Tool Call · Check Permissions · Check the Model Version · Check for Drift · Read Logs Chronologically · Isolate the Failing Layer · User-Reported vs Metric-Detected · Communicating While Debugging · Turn the Fix into a Test
</details>

<details>
<summary><b>Incident Management</b></summary>

Detection & Triage · Severity Assignment · Incident Channel · Incident Commander · Immediate Mitigation · Using the Kill Switch · Customer Comms Cadence · Status Page Updates · Restoring Service · Evidence Preservation · Blameless Postmortem · Action Items with Owners · Preventing Recurrence
</details>

<details>
<summary><b>User Adoption</b></summary>

Why Users Don't Adopt · WIIFM (What's In It For Me) · Training Format & Timing · In-App Guidance · Champion Network · Launch Communication · Fit It Into the Existing Workflow · Removing the Old Path · Quick Wins Early · Collecting Frustrations · Adoption Metrics · Re-Engagement Campaigns
</details>

<details>
<summary><b>Change Management</b></summary>

Sponsor Visibility · Stakeholder Communication Plan · Fear of Job Loss · Role Redesign · Rollout Waves with Gates · Training & Enablement · Support During Transition · Feedback Loops · Handling Resistance · Policy & Process Updates · Reinforcement After Launch · Measuring Behaviour Change
</details>

<details>
<summary><b>Success Metrics</b></summary>

Define Before You Build · Baseline Measurement · Leading vs Lagging Indicators · Adoption Metrics · Efficiency Metrics (Time Saved) · Quality Metrics (CSAT / Accuracy) · Business Metrics (Revenue / Cost) · Guardrail Metrics · The Attribution Problem · Dashboard for the Customer · Review Cadence · Adjusting Targets Honestly
</details>

<details>
<summary><b>ROI Measurement</b></summary>

Baseline Cost of Today's Process · Time Saved per Transaction · Volume × Time × Rate · Realisation Factor · Hard vs Soft Benefits · Total Cost of Ownership · Licence & Token Cost · Implementation Effort Cost · Ongoing Maintenance Cost · Data Cleanup Cost · Payback Period · Conservative vs Optimistic Case · Post-Go-Live Value Tracking
</details>

<details>
<summary><b>Customer Communication</b></summary>

Weekly Status Format · Written Over Verbal · Escalate Early · Saying "I Don't Know" Safely · Managing Expectations · Delivering Bad News · Scope Change Conversations · Meeting Notes & Actions · Response Time Expectations · Language Without Jargon · Building Trust Over Time · Async Updates
</details>

<details>
<summary><b>Executive Storytelling</b></summary>

Know the Audience · BLUF (Bottom Line Up Front) · The 3-Slide Rule · Situation-Complication-Resolution · Business Language, Not Tech · Numbers That Matter to Them · One Killer Visual · Show a Real Demo · Show a Failure Honestly · Anticipating Hard Questions · The Ask at the End · Time Discipline
</details>

<details>
<summary><b>Technical Documentation</b></summary>

Architecture Document · Runbook · API Documentation · Configuration Guide · Data Dictionary · Architecture Decision Records · Troubleshooting Guide · Known Limitations · Diagrams That Match Reality · Keeping Docs Updated · Docs as a Handover Asset · Write for the Next Engineer
</details>

<details>
<summary><b>Knowledge Transfer</b></summary>

Identify the Receiving Team · Shadowing Sessions · Reverse Shadowing · Recorded Walkthroughs · Hands-On Labs · Code Walkthrough · Access & Tooling Setup · Q&A Sessions · Documentation Handover · Competency Checklist · Gradual Responsibility Transfer · Verify They Can Operate It
</details>

<details>
<summary><b>Iteration</b></summary>

Feedback Collection Channels · Prioritizing Feedback · Quick Fix vs Roadmap Item · Release Cadence · Measuring Each Change · A/B Testing Changes · Prompt Tuning Cycles · Retrieval Tuning Cycles · Turning Failures into Eval Cases · Communicating What Changed · Avoiding Endless Tinkering · Knowing When It's Good Enough
</details>

<details>
<summary><b>Expansion</b></summary>

Prove Value First · Identify the Next Use Case · Reusing the Platform · Land-and-Expand Motion · Onboarding a New Department · Executive Case Study · Reference-Ability · Platform vs One-Off Trade-off · Capacity for More Scope · The Commercial Conversation · Roadmap Co-Creation · Avoiding Premature Platforming
</details>

<details>
<summary><b>Delivery Management</b></summary>

Delivery Plan & Milestones · Realistic Estimation · Dependency Tracking · Risk Register · Status Reporting · Scope Control · Managing Blockers · Working with the Customer PM · Resourcing · Handling Timeline Slippage · Quality vs Deadline · Definition of Done · Closing the Engagement
</details>

<details>
<summary><b>FDE Career Skills</b></summary>

Deep Technical Foundation · Learning Fast in a New Domain · Comfort with Ambiguity · Owning Outcomes, Not Tasks · Independent Execution · Working Without a Spec · Saying No Constructively · Influence Without Authority · Writing Clearly · Presenting Confidently · Empathy for the User · Business Curiosity · Building a Portfolio of Wins
</details>

---

## 11. 🚀 AI Engineer Role — Forward Deployment In Depth

> What an AI Engineer is expected to do in a Forward Deployed role: build the AI solution, integrate it into the customer's environment, deploy it, debug it in production, and iterate until it produces measurable business value.

<details>
<summary><b>AI Engineer Core Role</b></summary>

Build AI Features End-to-End · Translate Business Requirements into Technical Solutions · Select Models Based on Quality, Latency, Cost and Data Constraints · Design Prompts, Tools, Retrieval and Agent Workflows · Write Production-Quality Python / TypeScript · Build APIs and Services · Own Testing and Evaluation · Debug AI and Software Failures · Document Architecture and Technical Decisions
</details>

<details>
<summary><b>Forward Deployment Lifecycle</b></summary>

Customer Discovery · Business Problem Framing · Use-Case Qualification · Requirements Gathering · Data and System Assessment · Solution Architecture · Rapid Prototype · Proof of Concept · Integration with Customer Systems · Security Review · Production Readiness · Deployment · Production Debugging · User Feedback · Iteration · Adoption · Business Impact Measurement
</details>

<details>
<summary><b>AI Solution Architecture</b></summary>

LLM Application Architecture · RAG Architecture · Agent Architecture · Tool-Calling Architecture · Workflow Orchestration · Event-Driven Architecture · Microservices · API Design · Data Pipelines · Vector Search · Caching · Queues and Workers · Multi-Tenant Architecture · Reliability and Failover · Observability Architecture · Security Architecture · Cost Architecture
</details>

<details>
<summary><b>AI Engineering Tools</b></summary>

Python · FastAPI · Git / GitHub · Docker · Linux · PostgreSQL · Redis · Vector Databases · REST APIs · GraphQL · Kafka / Message Queues · Cloud Platforms · Kubernetes · Terraform / IaC · CI/CD · OpenTelemetry · LLM Provider APIs · Agent Frameworks · MCP · Evaluation Frameworks
</details>

<details>
<summary><b>LLM Engineering</b></summary>

Model Selection · Prompt Engineering · Structured Outputs · Function Calling · Tool Schemas · Streaming · Context Management · Token Budgeting · Prompt Caching · Semantic Caching · Fallback Models · Model Routing · Batch Inference · Latency Optimization · Cost Optimization · Guardrails
</details>

<details>
<summary><b>RAG Engineering</b></summary>

Document Ingestion · Parsing and OCR · Metadata Extraction · Chunking · Embeddings · Vector Indexing · Keyword / BM25 Retrieval · Hybrid Retrieval · Filtering · Reranking · Query Rewriting · Context Compression · Citation Grounding · Permission-Aware Retrieval · Freshness and Reindexing · RAG Evaluation
</details>

<details>
<summary><b>Agent Engineering</b></summary>

Agent Goals · Instructions · Planning · Reasoning Loops · Tool Selection · Tool Execution · State Management · Memory · Subagents · Agent Routing · Human Approval · Termination Conditions · Retries · Failure Recovery · Agent Evaluation · Agent Observability
</details>

<details>
<summary><b>MCP & Tool Integration</b></summary>

MCP Fundamentals · MCP Clients · MCP Servers · Tools · Resources · Prompts · Tool Schemas · Authentication · Authorization · Tool Allowlists · External MCP Servers · Custom MCP Servers · Agent-to-Tool Integration · Agent-to-Agent Integration · Tool Error Handling · Tool Security
</details>

<details>
<summary><b>Production & DevOps</b></summary>

Docker Images · Container Security · CI/CD Pipelines · Cloud Deployment · Kubernetes Basics · Load Balancing · Autoscaling · Secrets Management · Configuration Management · Logging · Metrics · Tracing · SLIs / SLOs · Retries · Timeouts · Circuit Breakers · Backpressure · Disaster Recovery
</details>

<details>
<summary><b>AI Evaluation & GenAIOps</b></summary>

Golden Datasets · Unit Tests for AI · LLM-as-Judge · Human Evaluation · RAG Evaluation · Agent Evaluation · Regression Testing · Prompt Regression · Model Regression · Groundedness · Faithfulness · Relevance · Task Success · Latency Monitoring · Token / Cost Monitoring · Production Feedback Loops
</details>

<details>
<summary><b>AI Security</b></summary>

Prompt Injection · Indirect Prompt Injection · Jailbreaks · Sensitive Data Leakage · Data Exfiltration · Tool Abuse · Least Privilege · RBAC · Secrets Protection · Input Validation · Output Validation · PII Detection · Data Masking · Audit Logging · Threat Modeling · Red Teaming
</details>

<details>
<summary><b>Enterprise Integrations</b></summary>

OAuth 2.0 · OIDC · SSO · RBAC · Enterprise APIs · Webhooks · API Gateways · SaaS Integrations · CRM / ERP Integrations · Database Integration · Data Synchronization · Data Contracts · Legacy System Adapters · Private Networking · Security Review · Governance
</details>

<details>
<summary><b>Salesforce AI FDE</b></summary>

Salesforce Org Assessment · Agentforce Use-Case Discovery · Agentforce Builder · Agentforce Actions · Prompt Builder · Data 360 · Agentforce Data Library · Salesforce Knowledge · Salesforce RAG / Grounding · Einstein Trust Layer · Apex Actions · Flow Actions · MuleSoft Integrations · Salesforce APIs · Agentforce MCP · Agent Script · Agent Testing · Agent Monitoring · Deployment with Salesforce DX · Customer Adoption
</details>

<details>
<summary><b>Customer-Facing Engineering Skills</b></summary>

Technical Discovery · Active Listening · Ask Clarifying Questions · Convert Business Language into Technical Requirements · Explain Technical Trade-offs Simply · Run Architecture Workshops · Run Technical Demos · Handle Ambiguous Requirements · Manage Scope · Communicate Risks · Write Solution Documents · Coordinate with Customer Engineering Teams · Lead POCs · Own Production Issues · Measure Outcomes · Drive Adoption
</details>

<details>
<summary><b>AI FDE Career Expectations</b></summary>

Strong Software Engineering · Strong AI Engineering · Production Ownership · System Design · Enterprise Integration · Security Awareness · Customer-Facing Communication · Fast Prototyping · Debugging Under Pressure · Independent Execution · Comfort with Ambiguity · Business Understanding · Executive Communication · Technical Leadership · End-to-End Ownership
</details>

---

## 📋 Handbook Rules

| Rule | Implementation |
|---|---|
| Index loads first | Index tab active, all left groups collapsed |
| Left topic, right content | Fixed sidebar + scrollable content |
| One lesson at a time | Only `.page.active` is shown |
| Expand / collapse | Click group header → smooth grid accordion |
| Friendly topic names | Each page has a `data-title` |
| Animated flow | Reusable engine with success/fail/retry |
| Basic → Advanced | Each page has a 3-level ladder |
| YouTube block | Red box with level-wise channel + search |
| Responsive | Sidebar drawer on ≤860px, flow vertical |

---

**Next:** Drop any topic/framework (in any order) and expand it into lessons with friendly names, production checklists, and animated success/failure flows. The index rebuilds itself automatically.
