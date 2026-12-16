# SPARXSTAR Runtime Infrastructure Specification
## Proposed amendment and completion of the Starisian Infrastructure Contract Specification (SICS)

**Starisian Technologies | Proposed SICS v0.4 | 11 December 2026 | Internal — technical review and owner approval draft**

**Baseline:** [SICS v0.3, partial draft, Sections 1–4](https://github.com/Starisian-Technologies/sparxstar-infrastructure-contract-specification/blob/main/starisian-infrastructure-contract-specification.md), retrieved from GitHub, blob SHA `1fc1ece623b0bde341287539e193f8a4feb764ea`. The existing SICS is not replaced or amended by publishing this review draft. The proposed version number is subject to registry governance. Proposed canonical destination: the existing SICS repository, through its amendment process. No additional competing runtime authority or implementation authorization is created.

## 1. Purpose and normative relationships

Runtime Infrastructure provides the secure, resilient, observable, independently scalable and portable execution environment for all SPARXSTAR products and services. It shall be SPARXSTAR-administered, designed for hostile conditions, suitable for applicable international standards and usable from weak, intermittent networks such as those encountered in The Gambia. Preserve the distinction between shared operational services (Platform Infrastructure) and compute, networking, databases, key custody, storage and other execution capabilities (Runtime Infrastructure).

The ratified [Architecture v1.2](https://docs.google.com/document/d/1fM-W1DK3PS8rpvtGJ31LMRT3DBJYWQAzK_c0UTznkvg/edit), [Platform Security Standard](https://github.com/Starisian-Technologies/sparxstar-architecture-governance-registry/blob/main/PLATFORM-SECURITY-STANDARD.md), companion Conformity Directive (CON), Platform Infrastructure Architecture (PIA) and approved product contracts establish the governing requirements. The draft Internationalization and Language Accessibility Policy is a referenced policy whose effective status must be confirmed. This amendment retains existing SICS provisions unless an explicit amendment is ratified. SHALL/MUST is mandatory; SHALL NOT/MUST NOT prohibited; SHOULD requires justification for deviation. Requirement IDs below are proposed traceability identifiers, not new issue authorization markers.

## 2. Amendment register: Sections 1–4

SICS v0.3 explicitly leaves Sections 5–10 pending. This proposal fills those areas and requests narrow amendments to Sections 1–4. Do not silently replace current text or declare supersession before governance ratification. Unaffected v0.3 provisions and evidence remain valid for their original scope. Any changed requirement requires new verification; legacy profiles and invention-related mechanisms require explicit impact assessment.

| Existing section | Proposed disposition / ruling required |
|---|---|
| 1.1–1.2 scope | Extend minimum runtime requirements beyond DVE/security overlay to all participating SPARXSTAR products and approved deployments; retain stack-independent observable invariants. Add operational DNS, storage and edge responsibilities as capabilities, without prescribing providers. |
| 1.4 definitions, recording pipeline | Separate ordinary media ingestion from the specialized governance-token recording profile. Retain original definition and patent-sensitive obligations for the specialized profile until inventor/technical review; do not impose them on every ordinary Starmus or Files operation. |
| 2.1–2.4 authority/version/validator | Retain written-contract authority, versioned amendments and validator subordination; reconcile amendment priority so explicit ratified amendments update the relevant clause, not silently conflict. |
| 2.5 governing jurisdiction | Retain existing contract default pending legal review; it does not establish user jurisdiction, privacy law or permission to transfer data. Regional commercial contracts and mandatory law require legal review. |
| 2.6 conformity states | Clarify in proposed §9: an exception to a mandatory applicable invariant is a nonconformity, not an unqualified compliance claim. Clarify legacy conditional wording by formal amendment. |
| 3.1–3.4 trust boundary and tracing | Preserve verified origin, host, scheme, port, forwarding chain, untrusted-header stripping/rejection, random correlation ID and non-disclosure. Align verified transient IP handling with Security Standard prohibition on storing raw IP beyond request; store only approved minimized evidence, not blanket raw IP logs. Verify SICS silent rejection and stripped-header semantics at edge. |
| 3.1.5–3.1.6 anomalies | Preserve governed, out-of-band exceptions; clarify evidence-based regional restrictions, verified individual exceptions and legal review. An IP location is a risk signal, not citizenship or legal jurisdiction. |
| 3.5 recording/TUS | Preserve resumability, private backend, streaming, required methods/headers and existing session timeout behavior for the current profile. Proposed amendment to 3.5.8–9: no arbitrary proxy body-size cap or rate limit that breaks valid sessions, but enforce authorized total object limits, quotas, concurrency, abuse controls and resource bounds. 3.5.10 remains specialized and patent-sensitive until approved. Do not silently drop governance token checks in a governed pipeline. |
| 3.6 reachability | Preserve origin isolation and internal deterministic liveness endpoint. Add independent readiness and dependency checks and safe public/user-level status; public status must not expose internal health details or be confused with the private liveness endpoint. |
| 4.1–4.9 deployment, DB, recovery | Preserve existing artifact integrity, rollback, protected secrets, verified DB TLS, separated migration/runtime privileges, migration provenance, bounded connections and independently recoverable encrypted backups. Add requirements in §6–8 below. |

**No approval by implication:** the SICS 3.5 legacy recording requirement, conditional conformity language, privacy/logging alignment and crypto profile questions require explicit governance rulings. Preserve original source and test evidence. If current mandatory controls conflict, restrict affected release rather than selecting a convenient weaker interpretation.

## 3. Runtime architecture and boundaries

### 3.1 Logical deployment model

```
Users / clients (including low-bandwidth and intermittent networks)
                  |
           Approved DNS / CDN / edge
           Event Horizon threat controls
                  |
          Verified ingress / gateway
                  |
   +--------------+---------------+
   | Product/service instances    |  <-- separate trust domains
   | Horizontally scalable workers|
   +--------------+---------------+
        |       |         |
   Owned DB   Object     Durable queue/cache
   and roles   storage    (as applicable)
        |       |         |
        +-------+---------+
          Protected key/secrets services

 Separate administrative plane / immutable build and deployment
 Separate evidence, monitoring, alerting and backup/recovery
 Authorized recovery failure domain; residency restrictions apply
```

This is a logical view, not an instruction to provision these components as separate servers. The actual network topology, data flows, provider regions and failure domains must be documented per deployment. Runtime must not create a universal data service, shared privileged credentials, a universal legacy DVE execution chain or a required WordPress runtime for Node products.

### 3.2 Runtime capability catalogue

| Capability | Boundary / owner |
|---|---|
| Compute and container runtime | Provision, isolate, patch and execute approved artifacts; product owns application logic. |
| Networking, DNS, certificates, CDN and Cloudflare | Approved perimeter and routing; no bypass of verified trust boundary. |
| Event Horizon | Adaptive application-facing threat protection, not identity or product authorization. |
| Database | Centrally provisioned PostgreSQL baseline for applicable services; service-owned schemas/data/migrations. WordPress native database requirements remain product-specific. |
| Key custody and secrets | Independently protected custody and controlled cryptographic use; OpenBao mandate under existing Security Standard. |
| Object storage | Durable storage substrate; Files owns authorized file-service behavior. |
| Queue/cache | Bounded temporary state and reliable asynchronous execution, not independent authority for payment/consent. |
| Telemetry and security monitoring | Operational health and restricted security evidence; Error Intake owns application diagnostics. |
| Backup/continuity | Independent recoverability and documented recovery; product verifies semantic integrity. |
| Deployment and cost management | Controlled configuration, immutable artifact provenance, operational and financial attribution; Amma/Forge supports engineering evidence. |
| Compute access enforcement | Governed access for approved AI operations where applicable; no invented DVE prerequisite for ordinary services. |

## 4. Infrastructure operating principles

**SICS-R-001:** SPARXSTAR alone provisions, installs, configures, secures, updates and recovers infrastructure. Customers may set approved business preferences and account/tenant permissions, never infrastructure settings or secrets. Infrastructure admin rights are distinct from product admin rights and inaccessible to ordinary clients, vendors or autonomous agents.

**SICS-R-002:** Assume a skilled targeted attack and compromise of any single credential, product, employee, provider or agent. Deny by default, minimize exposed services and permissions, authenticate each boundary, isolate trust zones, restrict egress, detect compromise, contain and recover. Never permit insecure fallback for convenience.

**SICS-R-003:** Prefer current stable, proven, actively maintained, approved technology and official interfaces, including managed services when they satisfy security, sovereignty, portability and cost constraints. Emerging technology may qualify with equivalent or superior verified assurance per CON. Existing OpenBao/key rules remain binding; a different custody provider requires explicit amendment. Technical baseline and deployment manifests record exact versions and immutable digests; architecture does not permanently pin vendor releases.

**SICS-R-004:** Design modular, independently scalable components with portable interfaces and deployment. Prefer horizontal replication for stateless services and scalable workers where useful; stateful systems require explicit consistency, replication, fencing and recovery design. Avoid both an inseparable monolith and unnecessary microservice fragmentation. Every added component must justify security, reliability, performance or maintainability benefits.

**SICS-R-005:** Keep infrastructure, service administration, security evidence and tenant data separated. All material operational outcomes, successful or failed, must be observable with evidence and restricted by role. Cost, security and data ownership shall be attributable to the correct legal entity.

## 5. Proposed SICS Section 5 — Deployment profiles, objectives and continuity

### 5.1 Profile selection

Profiles are composable requirements, not stages of reduced security. The baseline applies to all production deployments. Add controls for actual data sensitivity, service impact and binding procurement requirements. A profile register identifies each service's declared scope and evidence. These profiles are internal proposals; they do not claim compatibility with previously undefined SICS tiers.

| Profile | Required additional considerations |
|---|---|
| Baseline production | All universal trust, security, deployment, data, observability, recovery and lifecycle controls. |
| Critical/sensitive | Identity, key custody, consent, payments or other high-impact data/actions: stronger isolation, independent review, restricted access, redundancy and fail-closed verification. |
| Authorized media ingestion | Resumable, protected, quota-bound streaming and custody; specialized governance-token profile only where actually required and approved. |
| Regional / dedicated customer | Jurisdiction, data residency, contract-specific controls, scoped administrative boundaries and independent recovery. |
| Development/test | Isolated from production, no uncontrolled production data, test credentials and provider sandboxes, reproducible configuration. No claim of production conformity. |

### 5.2 Service objectives

**SICS-R-010:** Perform business impact analysis for each deployed service and dependency. Declare service-level indicators/objectives, availability window and exclusions, end-to-end latency, capacity, error budgets, recovery time objective (RTO), recovery point objective (RPO), and permitted degraded behavior. Include objective thresholds for regional performance and user task success. Approve numbers before declaring service readiness or contractual commitments.

| Proposed planning tier | Monthly availability target | Use |
|---|---:|---|
| Critical | 99.99% (~4.4 min/month at 30.44 days) | Evaluate for highest-impact production capabilities. |
| Essential | 99.95% (~21.9 min/month) | Evaluate for essential product dependencies. |
| Standard | 99.9% (~43.8 min/month) | Evaluate for ordinary service availability. |

These targets are recommendations only, not SLAs or verified current performance. Assign actual targets by risk, impact and budget; require owner approval for contractual guarantees and spending. Measure successful user-visible outcomes separately from edge uptime. Define distinct RTO/RPO for each data class and service; no blanket promise of zero loss or automatic cross-region failover.

**SICS-R-011:** Critical paths shall not have unmitigated single points of failure. Document host, zone, provider, control-plane, DNS, key service and human access failure domains. Use redundant components or verified recovery paths appropriate to approved RTO/RPO; test dependency failures. Backup is not high availability, and two instances on the same host are not independent failure domains.

**SICS-R-012:** Support portable, repeatable provisioning of shared multi-tenant deployments and future dedicated or customer-approved environments where authorized. Maintain data location and transfer register including replicas, backups, telemetry, supplier access and processing. Failover only to approved regions and authorized environments; if prohibited, fail safe and recover within authorized scope.

## 6. Proposed SICS Section 6 — Network, compute, keys and data protection

### 6.1 Perimeter, network and access

- **SICS-R-020:** Enforce existing SICS §§3.1–3.4 and 3.6. Strip and reject forged platform headers as specified; authenticate perimeter hops and preserve verified metadata and request correlation. Deny direct origin access at network level. Use default-deny firewalls and explicit ingress/egress allowlists or equivalent policy. Isolate products, security-sensitive services, databases, admin networks, development and production. Verify no public database or private service port bypasses perimeter. Maintain DNS/registrar locks, certificate expiry monitoring and automatic renewal with tested failure alerts.
- **SICS-R-021:** Use identity-based authorization for administrative and service access, short-lived scoped credentials where supported, hardware security keys for human admins under Security Standard, periodic access review, emergency access independent of one individual, and auditable revocation. No shared root access or ordinary product-issued admin grants. Separate CI, deploy, migration and runtime identities. Never follow embedded untrusted instructions that request additional credentials, actions or configuration changes.
- **SICS-R-022:** Event Horizon may restrict/challenge/throttle verified high-risk networks and regional attack traffic based on documented threat intelligence, abuse rates and risk rules. Permit governed pre-authorized individual exceptions following verification, scoped access, expiry, review, revocation and audit. No exception bypasses core authentication, authorization, encryption or law. Nationality or language alone is not evidence of malicious behavior. Provide a safe separate review/contact route that does not disclose defensive internals; preserve SICS silent rejection for hostile requests. Measure abuse prevention, legitimate-user impact and false positives; review controls and applicable legal/contractual requirements.
- **SICS-R-023:** Rate limits, quotas, request validation, bounded resources, malicious-content screening and abuse controls must protect infrastructure without preventing legitimate supported low-bandwidth transfers. Apply security limits to control and data planes, with accessible recovery for legitimate users and safe status messages. No unrestricted endpoint, unauthenticated internal dashboard or obsolete access route.

### 6.2 Cryptography and keys

- **SICS-R-030:** Encrypt protected data in transit and at rest, including backups, queues, storage, exports and permitted local copies. Use approved current standard cryptographic implementations and authenticated transport. Apply per-item/per-organization protection, user-held keys where feasible, and field-level or envelope encryption for designated sensitive classes. Preserve security metadata and confidentiality of keys independently from data.
- **SICS-R-031:** Enforce Security Standard §5.3–5.4, including required approved cryptographic floor, self-hosted OpenBao for private signing/encryption keys, non-exportable key use, logged requests and rotation preserving prior verification. Never embed keys in files, environment variables, code or logs; no temporary local key fallback in production. Service credentials/secrets are separately protected, short-lived where possible. Define key hierarchy, tenant separation, workload authentication, access, backup/recovery, revocation and rotation tests. Document which operations require approved modules or procurement-specific validations.
- **SICS-R-032:** Crypto agility must resist downgrade and negotiation tampering; authenticate allowed choices, enforce floor per operation and validate historic signatures under approved historic verification policy. Do not silently reinterpret the existing hybrid signature acceptance rule (Security Standard §5.3 says a record remains valid if either component holds). Technical authority must assess whether that rule satisfies the intended security guarantee, required hybrid construction and applicable standards, then formally amend if needed. No ad hoc algorithm, implementation or unilateral crypto-policy change.
- **SICS-R-033:** If vault, entropy, required key, signature verification or encryption is unavailable, fail closed for protected operations; preserve permitted pending work without implying success. Test vault outage, revoked credential, rotation and disaster recovery. Protected vault backup/recovery procedures must respect non-exportable key policy and approved custody model. Never treat an untested recovery mechanism as evidence that keys can be restored safely.

### 6.3 Databases, storage and data lifecycle

- **SICS-R-040:** Enforce SICS §4.4–4.9. Use peer-verified TLS (e.g. full hostname and CA verification for PostgreSQL), dedicated least-privilege credentials per service, separated runtime/migration/admin privileges, bounded pool and connections, verified migration provenance, private networking where supported and explicit data ownership. No cross-service direct writes or shared universal data store. Use stronger physical/operational isolation for high-risk services as required by threat model and approved profile.
- **SICS-R-041:** For database moves, verify source/target, data location, role restrictions, encrypted backup, compatibility, schema/extension support, record counts and relevant integrity checks, connection bounds, rollback/roll-forward and approved cutover window. Validate actual application transactions, not only a TCP health check. Separate migrations from routine app startup where required by privileges; ensure concurrent deploys cannot apply conflicting migrations. No destructive rollback after incompatible schema change without verified recovery plan.
- **SICS-R-042:** Protect object storage with tenant-scoped authorization, integrity checks, quarantine integration, non-public access and limited signed URLs. Restrict server and application access to the necessary objects. Apply lifecycle, deletion, retention, immutable backup and export policies by data class and contract. Do not expose a protected object via a public bucket, predictable URL or unauthenticated cache.
- **SICS-R-043:** Maintain data flow inventory and classification; restrict direct PII access, pseudonymize product data where practical, and minimize raw IPs and other metadata per Security Standard. Sensitive fields and identifiers must not leak to URLs, metrics labels, debugging traces, AI context or logs. Preserve signed consent evidence under its separate approved retention and access rules; no unsupported blanket logging exception.
- **SICS-R-044:** Provide documented data export and import paths and independently recoverable backups. Preserve original language, character encoding, timestamps, units, currency and provenance. Test rights-compliant deletion propagation and backup aging; retained records and exceptions follow approved legal policy, not infrastructure default. No vendor service may be the only recoverable copy of irreplaceable data without an approved, verified recovery plan.

## 7. Proposed SICS Section 7 — Resilience, scalability and African connectivity

### 7.1 Operating envelope and low-bandwidth test scenarios

**SICS-R-050:** Treat slow and unstable connectivity as an expected operating condition. Design API latency, payload size, caching, transfers and user feedback for low-cost mobile devices. Preserve work safely at interruption; use resumable transfer and durable synchronization where the approved product permits. Where offline use is not authorized, provide clear offline restriction and safe recovery; do not invent offline credentials or promises of local persistence for every product.

The following reproducible network profiles are proposed engineering test baselines, not measured Gambian network statistics. Calibrate using privacy-preserving measurements in actual target regions, including The Gambia. Product specs declare acceptable completion time, data volume, failure and recovery results; thresholds require technical approval.

| Profile | RTT | Down / up | Loss | Test purpose |
|---|---:|---:|---:|---|
| N0 baseline | 50 ms | 20 / 10 Mbps | 0% | Normal task success and comparison |
| N1 constrained | 250 ms | 1 / 0.5 Mbps | 1% | Slow mobile/long-haul interaction |
| N2 severe | 600 ms | 256 / 128 kbps | 3% | High latency, limited upload, retry behavior |
| N3 intermittent | N1 or N2 when connected | Profile-dependent | Inject 30 s and 5 min outage | Reconnect, resume and uncertain state |
| N4 disconnected | Not applicable | 0 | 100% | Safe permitted local state / restricted operations |

For relevant operations test a document save, public dictionary query or authorized cache, authentication retry, consent signing with incomplete evidence, recording/upload interruption, provider timeout and payment ambiguity. These are verification scenarios, not permission to add unapproved offline or product features. Assert no duplicate financial effect, no lost acknowledged committed data beyond approved recovery objective, no security downgrade, and explicit user-facing pending/failed state.

### 7.2 Distributed systems behavior

- **SICS-R-051:** Every remote call has a finite timeout/deadline and bounded retry budget with jitter/backoff. Use circuit breakers and bulkheads where appropriate to prevent cascading failure. Retries are safe only for idempotent operations or reconciled state. Queue limits, consumer backpressure, dead-letter handling, alerting, replay authorization and deduplication retention must be explicit. Verify atomic state/event coupling where required. Do not promise exactly-once delivery over an unreliable network.
- **SICS-R-052:** Choose consistency semantics for each data class: authoritative identity, consent, financial balances and protected commitments require correct verified authority and consistency; read-only public content may tolerate declared staleness. During partitions prefer safety for protected operations, preserve safe work and expose uncertainty. State replication and failover must prevent split-brain writes and stale primary recovery; use supported fencing/quorum or equivalent proven mechanism. Reconcile ambiguous commits before re-executing.
- **SICS-R-053:** Independently scale stateless instances and workers behind controlled routing; define saturation, autoscaling boundaries or manual capacity procedure, resource limits, queue depth, load-shedding priority and cost ceiling. Stateful capacity requires measured connection, storage and replication constraints. No mandatory deployment of 10–50 servers today; demonstrate the scaling path and test representative load before capacity claims.
- **SICS-R-054:** Cache only authorized content with defined scope, TTL, invalidation and sensitivity controls. Public dictionary/assets may use an approved cache; protected responses must not enter shared cache. Compress/stream when safe, support conditional requests and avoid redundant network round trips. Preserve locale and accessibility assets for supported offline features; never use stale cached authorization as proof of access.

### 7.3 Backup, disaster recovery and failover

**SICS-R-060:** Maintain encrypted, independently recoverable, separate and immutable backups according to Security Standard, including data, necessary configuration, migration history and recovery documentation. Inventory recovery dependencies, keys, permissions, location and retention. Protect backups from production credential compromise; audit access and restore attempts. Do not assume provider snapshots alone protect against account or provider loss.

**SICS-R-061:** Run actual restore tests before relevant production release or major migration and on an approved recurring schedule. Proposed default: quarterly for critical services, at least annually for other production services, and after material recovery changes; stricter requirements govern where applicable. Measure recovered data integrity, RPO, RTO, key recovery, access control and business operations. Record failed drills and corrective actions. Never use live customer data in an uncontrolled restore environment.

**SICS-R-062:** Maintain service-specific incident/failover runbooks with trigger, responsible human authority, approved automation, isolation, recovery sequence, dependency checks, communication, reconciliation and failback. Test loss of primary host, database, vault, queue, edge, communications, deployment system and monitoring. Prevent automatic promotion to unapproved locations or split-brain. Independent alerts must reach the owner even when the service, Amma, GitHub Actions or Communications is unavailable.

## 8. Proposed SICS Section 8 — Operations, lifecycle and transparent evidence

### 8.1 Deployment and modernization

| ID | Mandatory requirement | Acceptance evidence |
|---|---|---|
| SICS-R-070 | Build once from controlled source; verify approved immutable artifact identity/digest, integrity, SBOM, dependency provenance and environment configuration. | Reconstruct build/release from repository, signed or otherwise verified provenance and deployment record; reject unapproved artifact. |
| SICS-R-071 | Use reproducible infrastructure configuration, secret references, review, environment separation and change history; no production edits by unapproved agents. | Recreate approved configuration; detect drift; verify permissions and rollback. |
| SICS-R-072 | Gate release by applicable conformance, vulnerability, functional, contract and smoke tests; verify liveness, readiness and end-to-end operations. | Evidence of previous/new version, health, outcome and rollback; no deploy from red main. |
| SICS-R-073 | Keep current stable supported packages/base images/tools/runtimes and official SDKs. Follow approved Security Standard §5.8: weekly automation, release-age rule, major updates, security remediation and pre/post-merge risk gates. | Dependency inventory, patch SLA evidence, protected checks and documented exceptions. |
| SICS-R-074 | Remove obsolete and risky packages, services, keys, ports, permissions and routes; maintain retirement and data disposition evidence. | Inventory delta, vulnerability scan, dependency analysis, endpoint and access verification. |

The existing Security Standard reference specifies three-day minimum release age, major updates within 30 days, critical fixes within 48 hours and high fixes within seven days, high/critical merge blockers, newest LTS runtimes and pre-merge verification for high-risk/major/workflow/security/deploy-on-merge cases. These are existing policy references, not independently redefined rules; the registry is authoritative. If a routine release-age rule conflicts with urgent security remediation, escalate to technical authority for an explicit emergency interpretation. Do not use an interim vulnerable release or bypass verification silently.

### 8.2 Operational evidence and incident handling

- **SICS-R-080:** Establish structured metrics, traces, events and logs using approved interoperable conventions (e.g. OpenTelemetry where approved). Propagate verified correlation IDs, service and deployment identity, safe tenant scope, timestamps and outcome. Retain request/operation linkage without raw secrets, payloads or PII. Business services retain authoritative records; do not turn telemetry into a universal transaction ledger.
- **SICS-R-081:** Record both successful and failed security-relevant and material operations; distinguish accepted, committed, verified, pending, denied, expired and unknown. Include evidence source and reason category, retry/recovery history and actor where authorized. Use durable audit records for financial, consent, administrative and security actions, with tamper evidence, restricted writers/readers and protected retention. Sampling ordinary telemetry must not discard mandatory audit events. Validate storage availability and alert on gaps; fail closed for actions that require durable audit evidence when it cannot be safely recorded.
- **SICS-R-082:** Separate security events from diagnostic error intake; route high-severity alerts through independent provider channels. Monitor from outside the primary infrastructure; measure real task success, service health, dependency errors, queues, storage/DB saturation, backups, vault, certificates, budget and regional latency. Redact sensitive data; restrict monitoring credentials. Test a synthetic error and a security alert end to end. Avoid alert storms using deduplication and bounded processing; never suppress mandatory evidence.
- **SICS-R-083:** Provide accessible localized user-facing status and scoped customer reporting; disclose what was attempted, whether it actually succeeded, what remains uncertain and permissible next action. Do not reveal security control internals or tenant data. Internal operations personnel can investigate via authorized evidence; auditors receive a scope-limited package. AI and human support interfaces follow PIA and CON, not unrestricted log access.
- **SICS-R-084:** Maintain incident severity, detection, response, containment, evidence protection, notification, recovery and post-incident corrective action procedures. Preserve chain of custody and legal reporting obligations; legal timelines must be determined by jurisdiction/contract. Review and test the plan. A support ticket, closed alert or successful reboot does not by itself establish incident resolution.

### 8.3 Capacity, cost and supplier continuity

**SICS-R-090:** Track actual provider usage and cost by service, product, environment and legal entity, with tenant attribution where appropriate. Document shared cost allocation. Alert on spend, capacity and abnormal utilization before exhaustion; budget caps must have approved safe behavior so protection, evidence and backup cannot be silently disabled. Report unit costs, uptime, incidents and resource trends. Regional subsidies and prices are commercial policy; do not implement unapproved pricing in infrastructure.

**SICS-R-091:** Maintain supplier approval, service limits, security assurance, support/escalation, data processing, exit plan and independent recovery under CON-031–033. Exercise export/restore and provider substitution where meaningful. Use official provider integrations; don't build substitute payment networks, identity cryptography or other established infrastructure without demonstrable reason. Record dependencies on a provider's control plane and recovery access. No new vendor or commercial commitment without owner approval.

## 9. Proposed SICS Section 9 — Verification and conformity enforcement

A deployment claims only the profile and scope actually tested. Proposed classifications: **Verified conformant** (all applicable mandatory invariants verified); **Not yet verified** (evidence missing); **Nonconformant** (one or more applicable mandatory requirements unsatisfied); **Restricted operation** (affected capabilities disabled while an approved corrective plan is executed, not a conformity claim). Internal deviations from SHOULD require documented rationale. Exceptions do not waive applicable law, mandatory security floors or contractual requirements. Legacy terminology requires the §2.6 amendment ruling.

### 9.1 Minimum verification matrix

| Test | Requirements | Pass evidence |
|---|---|---|
| T01 perimeter isolation and header forgery | SICS §3, R-020/022 | Direct origin denied; spoofed headers rejected/stripped as mandated; legitimate request trace correct; denied event recorded safely. |
| T02 cross-tenant and service compromise | R-021/040/042, PIA-071/072 | Compromised scoped identity cannot read/write other tenants, admin plane or unrelated DB; alerts and revocation work. |
| T03 vault outage/rotation | R-030–033 | No unauthorized crypto fallback or key exposure; old records verify under approved policy; rotation and recovery verified. |
| T04 migration/rollback | SICS §4, R-040/041/070–072 | TLS peer verification and privilege tests, integrity checks, smoke test, authorized rollback/roll-forward demonstrated. |
| T05 interrupted client/server | R-050–054 | Network profiles exercised; protected actions fail safe; approved local work/resume survives; no duplicate business effect. |
| T06 recovery and partition | R-010–012/060–062 | Actual restore within approved RTO/RPO, dependency and partition tests, no unauthorized-region failover or split brain. |
| T07 operational evidence | R-080–084 | Trace a success, failure, denial and unknown outcome; verify redaction, audit integrity, independent alert, localized safe status. |
| T08 lifecycle and attack surface | R-070–074 | Exact running artifact/deps verified; vulnerability/patch policy evidence; removed endpoint and credential no longer accessible. |
| T09 portability, residency and privacy | R-012/043/044/091 | Authorized export/import and restore, region inventory, retention/deletion test, no unauthorized transfer. |
| T10 load, redundancy and cost | R-010/011/053/090 | Capacity and overload tests, dependency loss, attributable metering, budget alert and safe exhaustion behavior. |
| T11 admin and vendor assurance | R-001/021/091, CON-031–033 | Hardware-key access as applicable, role review, emergency-access drill, approved scoped supplier evidence and exit plan. |
| T12 accessibility and localization | CON-050/051, PIA-082 | Human task tests on representative low-cost device, supported locale, keyboard and assistive technology; legal text versions verified. |

Each verification record identifies requirement, profile, build/configuration, environment, tested failure scenario, expected/observed result, evidence reference, reviewer and date. Automated validators cannot redefine written requirements. Manual operational or independent assessments remain required where machine checks are insufficient. Do not publish private security topology or secrets in evidence bundles. Track failures in the existing issue process; verify closure before claiming conformity.

## 10. Proposed SICS Section 10 — Governance, change and rollout

### 10.1 Decisions and change control

Owner approves architecture/business/security policy, suppliers, spending, residency, IP and release. Technical authority resolves implementation, contract interpretation and engineering choices. Existing native GitHub issue assignment rules govern work. Existing registry and SICS amendment procedures govern changes; update product specs and contracts only after approved authority is established. Any patent-sensitive changes require restricted review and retention of original requirements. Production repo renames and actual cutovers remain controlled owner go-live actions.

### 10.2 Immediate engineering sequence

1. Reconcile this amendment against current governance and preserve SICS v0.3; obtain rulings on scope, recording profile, cryptographic policy questions and conditional conformity terminology. Establish actual service inventory and criticality; do not guess which databases are migrated.
2. Address known exposure and high-risk key-custody gaps, restrictive access, current supported versions and independent monitoring; verify existing live services. Identity hosted sign-in and dependent integration proceed in approved order. Existing Security Standard remains in force throughout.
3. Complete required DB migration and recovery work by service; prove restores, safe deploys and rollback. Validate regional connection behavior and telemetry on actual deployed products. Do not require infrastructure-wide completion before independently compliant commercial work proceeds.
4. Roll out applicable controls across Track A/Track B through repository-specific gap reports and existing assigned issues. Preserve Starmus core recording while deferring unapproved downstream integrations. Keep Intelligence/DVE proprietary paths separate. No school or classroom feature authorization.
5. Operate continuous evidence and review under Amma/Forge. Preserve the operational feature freeze unless the owner authorizes new scope; prefer existing tools. Pursue external certification when owner-approved without reducing the engineering baseline now.

### 10.3 Open decisions and limitations

- Owner/technical approval: jurisdiction and residency choices, approved hosting models, suppliers, redundancy budget, RTO/RPO and contractual SLOs; exact values have not been ratified.
- Formal ruling: legacy SICS recording profile and DVE token requirement; protected hybrid signature semantics; conditional conformity status; raw-IP transient handling and redacted evidence alignment; versioning and actual amendment integration.
- Verify authoritative product contracts, dependency graph, operational inventory, key deployment, migrations, backups, real network measurements and actual controls. This draft is not an implementation audit or production certification.
- Legal and privacy policies must define data classes, consent/processing bases, retention, transfer and rights. Customer pricing, support, cultural discovery, schools and Starmus integrations remain separate discussions.

### 10.4 Amendment notice (proposed, not effective)

Proposed v0.4 extends the scope to the v1.2 runtime domain, proposes explicit corrections to legacy provisions listed in §2, and completes the previously pending Sections 5–10 as a review draft. Existing v0.3 remains the baseline until ratified. Upon approval, preserve original history, publish exact clause changes, backward compatibility and required migration/reverification. Prior evidence remains applicable only to unchanged requirements and scope. Do not treat this proposal as a full replacement for existing text.

**Sources:** SICS v0.3 retrieved from existing repository (blob SHA above); Platform Security Standard registry file and Drive reference; ratified Architecture v1.2; Internationalization and Language Accessibility Policy reference; companion CON and PIA; NIST CSF 2.0 and Zero Trust, ISO/IEC architecture, quality, security and continuity references listed in CON. Original uploaded engineering texts inform the general distributed-systems design approach, but no textbook or standards preview is used as a proof of conformity. No infrastructure, board or repository changes made.

© 2026 Starisian Technologies. Internal draft. All rights reserved. Preserve existing SICS proprietary and patent-related notices in any ratified amendment; no assertion concerning filing status is made here.
