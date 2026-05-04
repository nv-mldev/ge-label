# Adversarial Q&A — GE Security Architecture Assessment
## CMP-000405 | AI Label Inspection Platform
### Format: GE Question → TCS/Dhvani Response

---

## Section 1: Security & Threat Model

---

**Q1.1 — Hub Compromise = Global Template Corruption**
> The Central Hub is the authoritative source for templates deployed to every plant. A compromised hub could push tampered templates globally on the next sync. What prevents this?

**Answer:**
Artifact integrity is enforced at two layers, not one:

1. **Cryptographic signing at upload:** Every artifact (template image, OCR master, label config) is signed using a private key held by the Central Hub's signing service at the time of approval. The signature is stored alongside the artifact in the artifact store.
2. **Verification at the edge before replacement:** The sync agent on each edge device verifies the signature of every downloaded file against the hub's public key before writing it to the live data directory. A file with an invalid or missing signature is rejected and the sync is flagged as failed on the Fleet Dashboard.
3. **Manifest signing:** The sync manifest itself is signed. A man-in-the-middle that serves a forged manifest cannot produce a valid signature.

The public key is embedded in the sync agent container image, which is itself deployed via Rancher and version-controlled. An attacker who compromises only the artifact store cannot push unsigned files — they would also need to compromise the signing service's private key, which is stored separately in a secrets manager (Vault or Kubernetes Secrets with encryption at rest).

**Tooling:** Cosign (Sigstore project) for container image signing; HMAC-SHA256 or asymmetric RSA/ECDSA for artifact manifests.

---

**Q1.2 — Docker Socket Exposure (`helper` container)**
> The `helper` container mounts `docker.sock`, which is root-equivalent access on the host. How is this controlled, and does it persist in the K3s migration?

**Answer:**
The `helper` container currently uses the Docker socket for two functions: image management and log access. In the K3s migration, this is replaced as follows:

- **Log access** is moved to a volume mount — logs are written to a shared volume that the helper reads without needing socket access.
- **Container health checks** (used by the telemetry service) are moved to the Kubernetes API, which supports fine-grained RBAC. The telemetry sidecar is granted a `view`-only ClusterRole scoped to the `ge-label` namespace — it can read pod status but cannot create, delete, or modify workloads.
- **The `docker.sock` mount is removed** in the K3s manifest. There is no legitimate function remaining that requires it.

A formal risk acceptance record is created for the current Docker Compose deployments acknowledging the exposure, with a timeline tied to Phase 1 K3s migration completion.

---

**Q1.3 — Sync Agent Authentication: Plaintext `plant_config.json`**
> The sync agent identifies itself using `plant_id` from a plaintext file. What prevents a rogue or decommissioned device from impersonating a legitimate plant?

**Answer:**
Device identity is not based solely on `plant_id`. Authentication uses mutual TLS (mTLS):

- During provisioning, each edge device receives a unique X.509 client certificate issued by GE's internal Certificate Authority (CA). This certificate is stored in a Kubernetes Secret on the K3s cluster (encrypted at rest).
- The sync agent presents this certificate on every HTTPS connection to the Central Hub API. The hub validates the certificate against the CA and checks that the `plant_id` in `plant_config.json` matches the Common Name in the certificate.
- Certificate revocation is handled via CRL or OCSP. When a device is decommissioned, its certificate is revoked at the CA — the `plant_config.json` from that device becomes useless because the certificate no longer validates.
- The `plant_config.json` contains no secrets. It is a non-sensitive identifier file. The secret is the device certificate private key, which never leaves the K3s secrets store.

---

**Q1.4 — Rancher Management Plane Security**
> Rancher can push containers to every edge device. If Rancher is compromised, an attacker controls every plant. What is the security boundary?

**Answer:**
Rancher is hardened as follows:

- **Network isolation:** Rancher is hosted on the GE private network and is not reachable from the public internet. Edge devices connect to Rancher over a dedicated management VLAN or VPN tunnel, separate from plant floor OT traffic.
- **Access control:** Rancher UI access requires GE corporate SSO (MFA enforced). Role-based access is configured so only a `global_admin` with explicit Rancher permissions can push workloads. A quality engineer with hub access cannot touch Rancher.
- **Audit logging:** All Rancher API operations (deploy, rollback, cluster changes) are logged to the central audit system. Anomaly detection alerts on deployments outside of scheduled maintenance windows.
- **Image trust:** Container images in Harbor are signed (Cosign). Rancher's admission controller rejects any unsigned image. An attacker who compromises Rancher's deployment pipeline but not Harbor cannot deploy a malicious unsigned image.
- **Staged rollout as a control gate:** The canary → regional → global rollout model means a compromised deployment hits one plant first. Automated regression tests run against the canary plant's inspection results before the rollout proceeds — providing a detection window.

---

**Q1.5 — Emergency Remediation for Hardcoded JWT Secret**
> The current production system has a hardcoded JWT secret and 100-year token expiry. What is the emergency remediation plan for live plants?

**Answer:**
This is treated as a P1 security incident, not a Phase 1 roadmap item. The remediation has two tracks:

**Immediate (within 2 weeks of contract start):**
- A hotfix release is prepared: environment variable-driven JWT secret, 8-hour token expiry, refresh token endpoint.
- A unique `JWT_SECRET` (minimum 256-bit random) is generated per plant and delivered via the existing deployment mechanism.
- All existing sessions are invalidated by changing the secret — users re-login on next access.
- GEHC Cybersecurity is formally notified with a CVE-equivalent internal incident record.

**Structural fix (Phase 1 K3s migration):**
- Secrets are moved to Kubernetes Secrets with encryption at rest.
- Secret rotation is automated (90-day rotation schedule) via a Kubernetes CronJob that generates a new secret, updates the K8s Secret, and triggers a rolling restart of the `login` container.

GEHC's CISO or designate receives a written remediation confirmation before the engagement proceeds to Phase 2.

---

**Q1.6 — Mobile App to Edge: Encryption in Transit**
> Is the Socket.IO connection between the mobile app and edge device encrypted? What prevents unauthorized mobile devices from submitting inspection requests?

**Answer:**
Two controls are applied:

1. **Transport encryption:** The Socket.IO server on port 5001 is wrapped in TLS using a self-signed certificate provisioned per edge device. The mobile app is pinned to the edge device's certificate. All label image data and inspection results are encrypted in transit even over local Wi-Fi.

2. **Application-layer authentication:** The mobile app authenticates to the `login` service (port 5000) and receives a JWT before any Socket.IO connection is accepted. The `reports` service validates the JWT on every `inspect_label` and `inspect_zone` event. An unauthenticated device on the plant Wi-Fi cannot submit inspection requests — the Socket.IO handshake is rejected without a valid token.

Network-level control: the edge device's firewall (iptables via K3s NetworkPolicy) restricts ports 3000, 5000, and 5001 to the plant's local subnet only. These ports are not reachable from outside the plant network segment.

---

## Section 2: Regulatory & Compliance

---

**Q2.1 — CSV Validation Scope and Ownership**
> What is the validation boundary? Who owns the Validation Master Plan?

**Answer:**
The validated system boundary is defined as:

| Component | In Scope for CSV | Rationale |
|---|---|---|
| Vision inspection pipeline (edge `pythonsocket`) | Yes — GxP critical | Directly produces pass/fail inspection decisions |
| Training Portal + Approval Workflow | Yes — GxP critical | Determines the inspection criteria (templates, OCR ground truth) |
| Sync Agent + Artifact Store | Yes — GxP critical | Ensures the correct templates reach the correct plant |
| Audit Log (PostgreSQL) | Yes — Part 11 record | Electronic records of approvals and changes |
| Fleet Dashboard | No — monitoring only | Does not affect inspection outcome |
| Rancher/K3s deployment infra | Partial — IQ/OQ | Platform qualification; application CSV is separate |

**Ownership model:**
- **Validation Master Plan (VMP):** GEHC Quality Assurance owns and signs. TCS provides the Supplier Qualification documentation.
- **Individual System Validation Plans (ISVP):** Co-authored by TCS (technical specifications) and GEHC QA (acceptance criteria and execution sign-off).
- **Validation execution:** TCS executes IQ/OQ protocols; GEHC QA witnesses and approves PQ.
- **AI component (YOLO in Training Portal):** Validated as a decision-support tool, not an autonomous decision-maker. The human reviewer step is a mandatory GxP control that places the AI output in the "computer-assisted" category. Protocol includes boundary testing (ambiguous labels, partial occlusion) with documented acceptable performance thresholds.

---

**Q2.2 — Audit Log Tamper Protection**
> PostgreSQL rows are mutable. How is the audit log technically tamper-proof for 21 CFR Part 11?

**Answer:**
Three-layer tamper protection:

1. **Database-level write restriction:** The application service account used by the hub API has `INSERT` privilege on `audit_log` only — no `UPDATE` or `DELETE`. Database superuser access is restricted to a named DBA role with MFA, and all superuser sessions are themselves logged to an out-of-band SIEM.

2. **Hash chaining:** Each audit log row includes a `prev_hash` field containing the SHA-256 hash of the previous row's content. A background integrity checker periodically recomputes the chain and alerts if any row has been modified. This makes silent tampering detectable.

3. **External mirror to WORM storage:** Audit log entries are streamed in near-real-time to an S3-compatible object store configured with Object Lock (WORM mode). This copy is write-once and cannot be modified or deleted, even by the storage administrator, for the configured retention period (minimum 10 years, aligned to GE's quality record retention policy). Regulatory auditors can be given read-only access to this mirror.

---

**Q2.3 — Electronic Signatures under 21 CFR Part 11 §11.50**
> An SSO login is an authentication, not an electronic signature. Does the approval workflow meet §11.50?

**Answer:**
The approval workflow is designed to meet §11.50 explicitly, not just §11.10 (access controls):

The approver is presented with:
- A full rendered preview of the label definition (master image with all detected regions overlaid)
- The complete OCR ground truth text for each text region
- The template image for each logo region, with library match confirmed
- The target plant(s) and product family/DCAT the definition applies to

The approver must then:
1. Click **"I have reviewed the above label definition and approve it for production deployment"** — an explicit affirmative act.
2. Re-enter their SSO password (step-up authentication) at the point of signing, per §11.200(a) — the re-entry is distinct from the session login.
3. The system records: the approver's identity, the timestamp, the exact version hash of the label definition approved, and the statement of meaning.

This constitutes a two-factor electronic signature (something you have: SSO session; something you know: re-entered password) with a printed meaning, meeting §11.50(a) requirements.

GEHC Regulatory Affairs has reviewed and accepted this mechanism as part of the system requirements sign-off before development begins.

---

**Q2.4 — Inspection Record Retention and Recovery**
> Inspection images are on local MongoDB. What guarantees availability for 5–10 years after inspection?

**Answer:**
Three-tier retention model:

1. **Local (hot):** MongoDB on edge device retains the last 90 days of inspection records including images. Fast access for day-to-day operational queries.
2. **Central archive (warm):** A nightly batch job exports inspection records older than 90 days from each plant's MongoDB to the Central Hub's long-term archive (object storage with versioning enabled). Images are stored as-is; metadata is indexed in PostgreSQL for querying.
3. **Cold archive / backup:** The central archive is replicated to GE's enterprise backup infrastructure on a weekly cycle. Retention period is configured to 10 years per GE quality policy. Backup integrity is verified monthly via random restore tests.

Deletion from the local edge device requires a `global_admin` action and generates an audit log entry. Deletion from the central archive is blocked for the retention period by object storage lifecycle policy.

For recall investigations: the system can retrieve any specific inspection record by serial number, DCAT, date, and plant within minutes from the central archive — regardless of the state of the original edge device.

---

**Q2.5 — Template Change = Controlled Change under GxP**
> A template update changes inspection behavior. Is it linked to a formal change control record?

**Answer:**
Yes. Every template approval in the Training Portal generates a Change Control Record (CCR) that is linked to the external QMS:

- On approval, the system creates a CCR reference number (provided by GEHC's QMS, e.g., Trackwise) and stores it in the `audit_log` table alongside the approval record.
- The CCR documents: what changed, who created it, who approved it, which plants it affects, and the risk assessment (impact on inspection sensitivity).
- Deployment to production plants is blocked until the CCR is in "approved" status in the QMS — the sync agent checks this status via a QMS API call before including the artifact in a plant's manifest.
- For threshold changes (confidence levels, matching thresholds): same CCR process, plus a mandatory canary plant validation run (minimum 50 inspections with known-good and known-bad samples) before global rollout is permitted.

The QA electronic signature captured in the Training Portal approval workflow is the same record referenced in the CCR — single source of truth, no dual entry.

---

## Section 3: Architecture & Technical Risk

---

**Q3.1 — MongoDB 4.4 End of Life**
> MongoDB 4.4 reached EOL in February 2024. What is the remediation plan?

**Answer:**
MongoDB upgrade is included in Phase 1 alongside the K3s migration:

- Target version: MongoDB 7.0 (current LTS, supported until 2027).
- Migration path: 4.4 → 6.0 → 7.0 (MongoDB requires sequential major version upgrades).
- Approach: The existing data schema and collection structure in `Reports.js` is forward-compatible — no schema changes required.
- The MongoDB container image is updated in the K3s manifest. The upgrade runs during the same maintenance window as K3s installation at each plant, minimizing disruption.
- Port 27018 is restricted to the K3s pod network via NetworkPolicy — it is not accessible from the plant floor network or the host's external interfaces.

A formal vulnerability assessment of the current MongoDB 4.4 deployments is completed and documented as part of the engagement kick-off security baseline.

---

**Q3.2 — Central Hub Disaster Recovery**
> Single hub, no standby. What is the RTO/RPO?

**Answer:**
The DR model separates inspection continuity from hub availability:

| Scenario | Impact | Recovery |
|---|---|---|
| Hub unreachable — inspections | **None.** Edge devices operate fully offline. | Automatic on network restore. |
| Hub unreachable — new template approvals | Approvals queue in Training Portal. Cannot deploy new templates until hub restored. | Accept as business risk for planned DR window. |
| Hub unreachable — audit sync | Audit log entries buffer locally on edge; sync on reconnect. | RPO = last successful sync (max 15 min). |
| Hub hardware failure | All management functions unavailable. | RTO: 4 hours (VM restore from snapshot). |
| Artifact store data loss | Templates cannot be synced to new/reset edge devices. | RPO: 24 hours (daily backup to GE enterprise backup). |

**RTO: 4 hours** (VM restore from daily snapshot on GE infrastructure).
**RPO: 24 hours** for artifact store; **15 minutes** for audit/telemetry data.

A warm standby (Rancher + artifact store replica on a second VM, promoted manually) is included in Phase 3 if GE's IT risk assessment requires RTO < 4 hours. The base architecture is designed so the standby can be promoted by updating DNS — no edge device reconfiguration needed.

---

**Q3.3 — Sync Race Condition During Active Inspections**
> The sync agent writes to the same volume as the vision backend. A mid-download template could be loaded during an in-flight inspection.

**Answer:**
The sync agent uses a **stage → atomic swap** pattern:

1. All files are downloaded to a staging directory (`./data/.sync_staging/`) — not the live `./data/labels/` path.
2. Checksums of all downloaded files are verified against the signed manifest.
3. Once all files in the sync batch are verified, the swap is performed atomically: the staging directory contents are moved (not copied) into the live path using `os.rename()` — which is atomic at the filesystem level on Linux when source and destination are on the same filesystem.
4. The vision backend's `process_label()` loads files at the start of each inspection request. Because `os.rename()` is atomic, the backend either reads the old complete file or the new complete file — never a partial write.

For `label_data.json` (the config file that determines which templates to load): it is swapped last, after all template images are in place. This ensures the config never references a template that hasn't arrived yet.

---

**Q3.4 — K3s Migration: On-Site Support at Remote Plants**
> Who performs K3s installation at remote plants like Beijing? What is the rollback plan?

**Answer:**
Deployment model:

- **Remote plants (Beijing, Budapest):** K3s installation is scripted as a fully automated provisioning script (`setup_k3s_edge.sh`) that runs on the edge device. A local IT contact at the plant executes a single command; TCS engineers supervise remotely via screen share. No deep Kubernetes knowledge required at the plant.
- **Network path:** The K3s agent requires outbound HTTPS (port 443) to the Rancher server. GE IT reviews and approves the firewall rule during Phase 1 network assessment. The OT/IT network segmentation model for each plant is documented before migration begins.
- **Rollback plan:** The existing Docker Compose stack is preserved on the device until the K3s deployment has run 100 inspections successfully (a "soak" period). Rollback is: `systemctl stop k3s && docker-compose up -d`. This is documented in the plant runbook.
- **China-specific:** GE's China IT team is engaged for Beijing firewall approvals and on-site coordination. Container images are pre-pulled to Harbor before the migration window to avoid pulling from public registries across the China network boundary.

---

**Q3.5 — AI Model Supply Chain (PaddleOCR, YOLO)**
> Are models pulled from public internet? What is the dependency integrity verification?

**Answer:**
All model dependencies are mirrored internally before production use:

- **Harbor as the internal registry:** All container images (including those containing PaddleOCR and YOLO weights) are built in CI and pushed to GE's internal Harbor instance. Images are never pulled directly from Docker Hub or Ultralytics in production.
- **Model weights:** PaddleOCR and YOLO base weights are downloaded once, SHA-256 checksummed, stored in the artifact store, and referenced by hash — not by a floating tag. A weight file that doesn't match its recorded checksum is rejected at build time.
- **Fine-tuned YOLO model:** Trained in GE's internal compute environment using the existing label dataset. Model weights are versioned in the artifact store alongside templates. The training script and training data are version-controlled in GE's source code repository.
- **Dependency scanning:** Harbor's built-in image scanning (Trivy) runs on every pushed image. Critical or high CVEs block deployment until resolved.

---

**Q3.6 — Threshold Changes: Global Push Risk**
> A global threshold change that is too permissive could cause defective labels to pass everywhere. What validation gates exist?

**Answer:**
Threshold changes follow the same controlled change process as template updates, with an additional mandatory validation step:

1. **Change is proposed** in the Config Manager with a before/after comparison and a written justification.
2. **Canary plant validation** (mandatory, not optional): the new threshold is deployed to one designated canary plant. A validation run of at least 100 inspections using a pre-approved set of known-good and known-bad label samples must be completed. Pass/fail rates are compared against the baseline.
3. **QA sign-off:** A `global_admin` + `approver` dual sign-off is required before regional/global rollout — same Part 11 electronic signature mechanism as template approvals.
4. **Rollback is one-click:** The Config Manager retains the previous threshold version. If a plant's fail rate changes adversely post-deployment, the Fleet Dashboard alerts and the rollback is initiated from the dashboard without any manual file editing.

Threshold changes are explicitly excluded from the `engineer` role — only `approver` and `global_admin` can submit them.

---

## Section 4: Vendor, Ownership & IP

---

**Q4.1 — Ultralytics AGPL-3.0 License**
> YOLOv8 is AGPL-3.0. What are GEHC's obligations for a commercial manufacturing application?

**Answer:**
This is a known licensing risk that has been assessed:

- **AGPL-3.0 copyleft applies to network-served software.** The Training Portal backend calls YOLO inference via an internal service — it does not distribute YOLO or expose it as a public network service. GEHC does not ship the YOLO model or the Training Portal to end customers. Internal use within a single organization is generally not considered "distribution" under AGPL.
- **However:** To remove all ambiguity, GEHC Legal reviews this assessment before Phase 2 development begins. Three options are presented to Legal: (a) accept the internal-use AGPL interpretation, (b) purchase an Ultralytics commercial license (available and straightforward), or (c) replace YOLOv8 with a permissively licensed alternative (RT-DETR, YOLO-NAS via SuperGradients under Apache 2.0) for the Training Portal's auto-detection step.
- **Fine-tuned model ownership:** Training on proprietary GE data does not create an AGPL obligation on the training data. The output model weights are owned by GEHC. This is confirmed in the licensing assessment.

The engagement does not proceed to Phase 2 Training Portal development without written Legal sign-off on the chosen licensing path.

---

**Q4.2 — Beijing Plant Data Sovereignty**
> Does syncing Beijing plant data to a US/EU-hosted hub violate China's Data Security Law?

**Answer:**
The data categories involved are assessed as follows:

- **Inspection images of product labels** (certification marks, voltage ratings, serial numbers): These are product manufacturing data, not personal data. They fall under China's DSL as "general data" — cross-border transfer requires a security assessment only if the data is classified as "important data" by the relevant regulator.
- **No personal data** (operator identities, biometrics) leaves the plant — SSO authentication happens within the plant network; user identities are not included in telemetry payloads.

**Mitigation options (presented to GEHC Legal):**
1. **Legal assessment confirms general data classification** → proceed with central hub as designed.
2. **Legal requires data residency** → the architecture supports a China-local hub deployment. The Beijing plant's sync agent points to a China-hosted hub instance. Templates and inspection data stay within China. The China hub syncs only non-sensitive metadata (sync status, version numbers) to the global hub.

Option 2 is architecturally supported without redesign — it is a configuration change (sync endpoint URL) not a structural change. GEHC Legal assessment is a Phase 1 prerequisite before Beijing plant onboarding.

---

**Q4.3 — Knowledge Transfer and Bus-Factor Risk**
> What is the offboarding plan? Is operational knowledge in the system or in people's heads?

**Answer:**
The engagement is designed for GEHC self-sufficiency by Phase 4:

- **System-encoded configuration:** All DCAT-to-plant mappings, product catalogs, threshold settings, and approval workflows are stored in the PostgreSQL database and the artifact store — not in any engineer's local files or memory.
- **Runbooks:** Operational runbooks for every recurring procedure (onboarding a new plant, adding a new product, rolling back a deployment, recovering from hub failure) are written as part of each phase deliverable and stored in GE's internal documentation system.
- **Training program:** TCS delivers a structured training program for GEHC's IT/DevOps and Quality Engineering teams at the end of Phase 3, covering the full operational lifecycle of the platform.
- **Source escrow:** All source code is committed to a GEHC-owned Git repository throughout the engagement — not at the end. GEHC has full access to every commit from day one.
- **Handover validation:** Phase 4 includes a formal handover qualification period where GEHC personnel operate the system independently (no TCS involvement) and demonstrate competency against a documented checklist before the engagement is formally closed.

---

## Section 5: Operational & Process Risk

---

**Q5.1 — Sync Failure: What Does the Operator See?**
> If sync fails, does the system silently continue with old templates? What is the operator experience?

**Answer:**
Failure mode behavior is explicit and graduated:

| Sync Failure Scenario | Edge Behavior | Operator Notification | Hub Alert |
|---|---|---|---|
| Sync fails, existing templates present | Continue inspections with last-known-good templates | Status bar: "Sync delayed — using templates from [date]" | Fleet Dashboard warning |
| Sync fails, DCAT has no templates yet | Inspections for that DCAT are blocked | Error screen: "Product [X] not yet available. Contact quality team." | Fleet Dashboard alert |
| Sync partially succeeds (some files corrupt) | Staging directory is discarded; no partial update applied | Same as "sync fails" | Fleet Dashboard alert |
| Hub unreachable > 24 hours | Inspections continue; alert escalates | Persistent banner with hub offline duration | Fleet Dashboard critical alert |

**Emergency override procedure** (documented in plant runbook):
If the Central Hub is unreachable and a new DCAT must be started urgently, a `plant_admin` user can manually place template files in the staging directory via an authenticated local web UI endpoint. This action is logged to the local MongoDB audit collection and synced to the Central Hub audit log when connectivity restores. The emergency override requires two-person authorization (plant_admin + quality lead sign-off in the local system).

---

**Q5.2 — SSO Offline Fallback**
> If the corporate SSO IdP is unreachable, can operators log in? What about expired tokens during a network outage?

**Answer:**
The SSO fallback model is designed for manufacturing realities:

- **Token caching:** After a successful SSO login, the edge device caches a local session token valid for one full 12-hour shift. If the IdP becomes unreachable mid-shift, the operator's session continues uninterrupted.
- **Offline login fallback:** If the IdP is unreachable at login time (shift change during outage), the `login` service falls back to a local credential store. Local accounts are maintained for `operator` and `plant_admin` roles. These accounts are provisioned during device setup and their credentials are managed by the plant's local IT contact.
- **Local accounts are audit-logged:** Logins via local fallback are flagged in the audit log as "offline auth" so they are distinguishable from SSO-authenticated sessions.
- **SSO certificate rotation:** Certificate rotation is handled during scheduled maintenance windows. The new certificate is pre-staged on the edge device before the old one expires — no manual intervention required.

---

**Q5.3 — Keyence / Cognex Integration**
> The engagement scope covers consolidating all existing solutions. The approach note only addresses the custom system. What is the plan for Keyence/Cognex plants?

**Answer:**
This is a fair challenge. The approach note focuses on the custom-built system because that is the only system with accessible source code and architecture details at the time of writing. The full integration strategy for Keyence and Cognex plants is addressed in Phase 1 Assessment:

**Phase 1 Assessment deliverable includes:**
- Site-by-site inventory of which plants use Keyence, Cognex, or custom solutions
- For each off-the-shelf system: capability gap analysis against the standard platform requirements
- Migration options per system type:
  - **Replace:** Off-the-shelf system is decommissioned; plant migrates to the standard platform
  - **Wrap:** Off-the-shelf system continues running inspections; a lightweight adapter pushes its pass/fail results and telemetry to the Central Hub Fleet Dashboard, providing unified visibility without replacing the system
  - **Defer:** System is technically adequate; migration scheduled for a future phase

The Fleet Dashboard is designed to receive telemetry from non-standard edge systems via the same REST API — a Keyence plant can report inspection counts and sync status to the hub without running the full custom stack. This means global visibility is achievable in Phase 3 even for plants that have not yet migrated to the custom inspection engine.

A specific migration plan per plant is a Phase 1 output, not an approach note assumption.

---

## Section 6: Performance & Scale

---

**Q6.1 — Central Hub Under Concurrent Sync Load**
> 20+ plants syncing simultaneously after a global update — has this been load tested?

**Answer:**
The sync architecture has three design choices that prevent thundering herd:

1. **Staggered sync schedules:** `sync_interval_minutes` in each plant's `plant_config.json` is set with a random offset during provisioning (e.g., Plant A syncs at :00, Plant B at :07, Plant C at :14). A global update does not trigger immediate concurrent syncs — it enters the rotation naturally.
2. **On-demand sync is rate-limited:** If a global push is needed (e.g., urgent template correction), the Config Manager sends sync triggers to plants in batches of 5, spaced 2 minutes apart — not simultaneously.
3. **Delta sync keeps payload small:** Even a global update affecting all DCATs is typically 10–20 changed files per plant. The artifact store (MinIO) is sized for 100 concurrent 10MB downloads — well within the capacity of a single host with NVMe storage and 1Gbps NIC.

Load testing is performed as part of Phase 3 acceptance criteria: a simulated global update is pushed to all registered test plants simultaneously and hub response times are measured against a defined SLA (sync manifest response < 2 seconds under full load).

---

**Q6.2 — PostgreSQL Sizing and Connection Pooling**
> With 20+ plants pushing telemetry every 15 minutes, plus audit log writes — what is the sizing model?

**Answer:**
Capacity analysis for 3-year horizon (assumed 30 plants at scale):

| Workload | Estimated TPS | Notes |
|---|---|---|
| Telemetry inserts | 0.033 TPS/plant × 30 = ~1 TPS | 1 row per plant per 15 min |
| Audit log inserts | ~0.1 TPS peak | Template approvals, user actions |
| Sync state updates | ~0.05 TPS | Per-sync confirmation |
| Dashboard reads | ~2 TPS | Aggregation queries |
| **Total** | **< 5 TPS** | Well within PostgreSQL single-instance capacity |

PostgreSQL comfortably handles thousands of TPS on a single instance. At 5 TPS, this is a trivial load.

**Connection pooling:** PgBouncer is deployed in front of PostgreSQL in transaction pooling mode. The hub API maintains a pool of 20 connections. Dashboard queries use a dedicated read-replica (single PostgreSQL streaming replica) to isolate heavy aggregation queries from the write path.

**Storage growth:** Audit log at 1KB/row × 100 rows/day × 30 plants × 365 days × 3 years ≈ 3.3GB. Trivial. Template metadata grows proportionally with new DCATs — estimated < 1GB over 3 years. Full database size at 3 years: < 10GB, manageable on any modern server.

---

*Document version: 1.0 | Date: 2026-05-01 | Prepared by: Dhvani AI / TCS — for GE Healthcare CMP-000405 Security Architecture Assessment*
