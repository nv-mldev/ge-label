# GE Healthcare Security Architecture Assessment — Adversarial Review Panel
## CMP-000405 | AI Label Inspection Platform
### Prepared by: GE Security Architecture, Quality Systems, IT Infrastructure, and Regulatory Teams
---

> **Context:** This document represents the questions and concerns that would be raised by the GE review panel in the formal Security Architecture Assessment meeting. These are questions directed at TCS/Dhvani AI based on the approach note submitted for the centralized AI Label Inspection Platform.
>
> The approach covers a hub-and-spoke architecture replacing current single-plant Docker Compose stacks with a centrally managed K3s/Rancher fleet, a Training Portal, a central PostgreSQL database, artifact store, and a sync agent for distributing templates to global manufacturing plants.

---

## 1. Security & Threat Model

### 1.1 Central Hub as Single Point of Compromise
**The approach note positions the Central Hub as the authoritative source for ALL label inspection templates, configurations, and software deployed to every plant globally. What is your threat model if the Central Hub is compromised?**

- A malicious actor who gains write access to the artifact store could push a tampered template to every manufacturing plant globally in the next sync cycle — effectively corrupting inspection outcomes across all GEHC products simultaneously. How do you prevent this?
- The sync agent pulls from the hub with HTTPS. What prevents a man-in-the-middle attack at a plant that intercepts sync traffic and serves a forged manifest?
- Are artifact checksums verified at the edge *before* the downloaded file replaces the existing template? Who signs the manifests? Is there cryptographic signing (e.g., Sigstore, GPG) or just a SHA256 checksum that is also served from the same potentially-compromised endpoint?

### 1.2 Docker Socket Access on Edge Devices
**The `helper` container mounts the Docker socket (`docker.sock`). This is effectively root access on the host machine. How is this access controlled?**

- Anyone who can write to or exploit the `helper` container has full control of the host OS.
- In the K3s migration, does this socket exposure persist? What is the security justification for keeping it?
- Has a formal risk assessment been done on this exposure? If so, what compensating controls exist?

### 1.3 Sync Agent Authentication — Edge Device Identity
**The sync agent authenticates to the Central Hub using `plant_id` from `plant_config.json`. This is a plaintext file on the edge device. What prevents a rogue device from impersonating a legitimate plant?**

- If an attacker steals the `plant_config.json` from a decommissioned edge device, can they pull templates from the Central Hub indefinitely?
- Is there mutual TLS (mTLS) between the sync agent and the hub API? Or just one-way TLS with a shared identifier?
- Is device identity bound to a hardware root of trust (TPM, hardware certificate), or is it purely software-defined?

### 1.4 Rancher Management Plane — Attack Surface
**The K3s + Rancher architecture gives the Rancher Server the ability to push container updates to every edge device globally. What is the security boundary around the Rancher Server itself?**

- The approach note recommends this as a replacement for Azure IoT Edge. Azure IoT Edge has a well-documented security model including device identity provisioning and cryptographic attestation. What equivalent security model does your K3s/Rancher implementation provide?
- If Rancher is compromised, an attacker can deploy any container image to any or all plants. What access controls, audit logging, and anomaly detection exist on the Rancher management plane?
- Is Rancher exposed to the internet, or only accessible via GE's internal network/VPN? What is the network topology?

### 1.5 JWT Hardcoded Secret — Current State Risk
**The approach note correctly identifies a hardcoded JWT secret (`"secretKey"`) and tokens with 100-year expiry as a critical vulnerability. This is in the currently deployed production system.**

- How many plants are currently live with this vulnerability?
- Has GEHC's cybersecurity team been formally notified of this existing credential exposure?
- The fix (environment variable JWT secret, 8h expiry) is proposed for Phase 1, weeks 1–2. What is the remediation plan for *currently deployed plants* in the interim? Is there an emergency patch process?

### 1.6 Mobile App to Edge — No TLS
**The mobile app communicates with the edge device over Socket.IO on port 5001 within the plant's local Wi-Fi. Is this connection encrypted?**

- Label images containing product markings and certification data are transmitted. If the Wi-Fi network is shared or misconfigured, this data is exposed in plaintext.
- What prevents an unauthorized mobile device on the plant Wi-Fi from submitting inspection requests to the edge device?

---

## 2. Regulatory & Compliance (FDA 21 CFR Part 11, GxP, CSV)

### 2.1 CSV — Computer System Validation Scope
**The engagement description explicitly includes CSV (Computer System Validation) as part of Phase 2. The approach note mentions FDA 21 CFR Part 11 alignment but provides no detail on the validation strategy.**

- What is the validation boundary? Does it cover the Central Hub, edge devices, or both? Is the sync mechanism (template distribution pipeline) within the validated system?
- Who owns the Validation Master Plan (VMP) and the Individual System Validation Plans (ISVP)? Is this TCS, GEHC, or a shared responsibility?
- How do you validate an AI component (YOLO logo detection in the Training Portal)? The FDA has issued specific draft guidance on AI/ML in medical device software. Does this apply here, and if so, how?
- The training portal uses semi-automated AI detection (PaddleOCR + YOLO) to pre-populate label regions. If the AI makes an error that is not caught by the human reviewer, and a defective label passes inspection downstream — what is the CAPA traceability back to this AI-assisted step?

### 2.2 Immutability of Audit Log
**The approach note specifies an `audit_log` table in PostgreSQL described as "immutable, append-only." How is this enforced technically?**

- PostgreSQL rows are mutable by design unless you implement application-level or database-level controls. Who has database superuser access? Can a `global_admin` user in the system also run raw SQL against the audit table?
- For FDA 21 CFR Part 11, audit records must be protected against modification by *anyone*, including administrators. What technical control (e.g., write-once object storage, Worm-compliant storage, hash chaining, external SIEM mirror) ensures this?
- Is the audit log backed up independently and with integrity verification?

### 2.3 Electronic Signatures — 21 CFR Part 11 §11.50
**The approach note says approvals use "SSO identity + timestamp." Is this a legally binding electronic signature under 21 CFR Part 11?**

- An SSO login event is an *authentication*, not necessarily an *electronic signature* as defined under §11.50. An electronic signature requires that the signer actively applies their signature to a specific record, with a statement of meaning (e.g., "I approve this label definition for production deployment").
- Does the approval workflow present the full label definition to the approver with a rendered preview, require an explicit confirmation action, and record the meaning of the signature? Or is it a checkbox that submits a database record?
- Has GEHC's regulatory affairs team reviewed and accepted this signature mechanism?

### 2.4 Record Retention — Inspection Images
**Inspection images (captured label photos) are stored locally on each edge device's MongoDB. The approach note says they are retained "per GE's quality policy." What does that mean concretely?**

- How long are inspection images retained? Who can delete them?
- If an edge device fails (disk corruption, hardware failure), what is the recovery path? Are inspection records backed up, and if so, to where? Who has access to the backup destination?
- For a failed inspection that leads to a product recall, regulators will ask for the original inspection image. Can you guarantee its availability 5–10 years after the inspection?

### 2.5 Change Control for Template Updates
**The sync agent can push new or updated label templates to edge devices without requiring a software change control record. Is template update a controlled change under GxP?**

- A label template is a direct input to the inspection decision (pass/fail). Changing a template changes inspection behavior. Under most GxP interpretations, this is a controlled change requiring impact assessment, testing, and approval.
- The approval workflow in the Training Portal handles creator/approver separation — but is the output of that workflow linked to a formal change control record in your QMS (e.g., Trackwise, Veeva)?
- Who is the accountable party (QA signature) when a new template is approved and deployed to production? Is this captured in the system?

---

## 3. Architecture & Technical Risk

### 3.1 MongoDB 4.4 — End of Life
**The current edge stack runs MongoDB 4.4. MongoDB 4.4 reached End of Life in February 2024. It is currently running without security patches on production manufacturing floor devices.**

- What is the plan and timeline for upgrading MongoDB on existing and new edge deployments?
- Is the current MongoDB instance exposed on port 27018 on the edge device network? What network controls prevent access from the plant floor network?
- The approach note says "MongoDB stays" for the edge. Has a formal vulnerability assessment been done on the current MongoDB 4.4 version?

### 3.2 Single Central Hub — Disaster Recovery
**The architecture has a single Central Hub. What is the RTO and RPO if the Central Hub goes offline?**

- The approach note states that edge devices operate offline during hub outages, which is correct for inspections. However, what happens to:
  - Approvals pending in the training portal?
  - Sync operations that are in-flight?
  - Audit logs that accumulate on the edge but cannot be confirmed to the hub?
- Is there a standby/failover Central Hub? If not, what is the recovery procedure if the hub server hardware fails?
- The artifact store (MinIO/NFS) is a single deployment. What is the backup strategy for the artifact store?

### 3.3 Sync Agent — Race Conditions During Active Inspections
**The sync agent writes directly to the same `./data` volume as the `pythonsocket` vision backend. A template file that is mid-download when an inspection starts would produce an inspection with a partially written template.**

- What locking mechanism prevents this race condition? Is there a staging area → atomic swap pattern? Or does the sync agent write directly to the live directory?
- What happens if the edge device loses power mid-sync? Can a partially written template file be loaded on the next inspection before the next sync corrects it?

### 3.4 K3s Migration — Operational Gap at Plants
**K3s is a Kubernetes distribution. The current edge devices run Docker Compose. The migration plan allocates 2 weeks to "install K3s on first edge device, convert docker-compose to K8s manifests."**

- Who performs K3s installation and the Docker-to-K8s migration at each plant? Is this TCS engineers, GE IT, or plant operators?
- For plants in China (Beijing) or other geographically remote locations with GE network access restrictions, what is the on-site support model?
- K3s has a known requirement for outbound connectivity to the Rancher server for cluster registration. What is the network routing between plant floor OT network segments and the Central Hub? Has GE IT reviewed and approved this network path?
- What is the rollback plan if K3s migration fails at a plant and inspections cannot run?

### 3.5 AI Model Provenance — Training Portal
**The training portal uses PaddleOCR and a fine-tuned YOLO model to auto-detect regions in master label images. These AI models have their own supply chain.**

- Where are the PaddleOCR and YOLO base models downloaded from? Are they mirrored in GE's internal registry, or pulled from public internet sources (PyPI, HuggingFace, Ultralytics)? If the latter, what is the dependency integrity verification process?
- The approach note describes fine-tuning YOLO on existing label data. Who owns the fine-tuned model? Where is it stored? Is it version-controlled?
- If a new PaddleOCR release introduces a regression in text detection accuracy, how quickly can the training portal detect and roll back to a prior model version?

### 3.6 Template Matching Threshold Management
**The Config Manager can push updated threshold settings (template matching thresholds, OCR confidence levels) to all plants simultaneously. A global threshold change that is too permissive could cause defective labels to pass inspection across all plants.**

- What validation is required before a threshold change is pushed globally?
- Is there a "canary plant" requirement for threshold changes in the same way the approach note recommends for code changes?
- Who has authority to change thresholds? Is this restricted to `approver` or `global_admin` roles? Is threshold change captured in the audit log?

---

## 4. Vendor, Ownership & IP

### 4.1 Source Code Ownership — Clarity at Handoff Points
**The engagement states GEHC will own all source code. The approach note describes a system that integrates several open-source components (K3s, Rancher, PostgreSQL, MinIO, PaddleOCR, Harbor, YOLO/Ultralytics). What precisely does GEHC own, and what are GEHC's obligations under each component's license?**

- Rancher (SUSE) is open source under Apache 2.0 — no issue. But K3s, Harbor, MinIO each have their own license terms. Has a full OSS license audit been performed?
- PaddleOCR is Apache 2.0, but Ultralytics YOLOv8 has recently changed its licensing model (AGPL-3.0 for open-source use, commercial license for commercial use). AGPL-3.0 has copyleft implications. Has GEHC's legal team reviewed the Ultralytics AGPL-3.0 license in the context of this commercial industrial application?
- The fine-tuned YOLO model trained on GE label data — does training on proprietary GE label images with an AGPL base model create any licensing obligation regarding GEHC's label data?

### 4.2 Data Sovereignty — Beijing Plant
**Label inspection data from the Beijing plant (including product images and label templates for China-specific DCATs like CCC mark products) will be stored on and sync from the Central Hub. Where is the Central Hub physically hosted?**

- If the Central Hub is hosted in the US or EU, exporting production images and product labeling data from a Chinese manufacturing plant to a server outside China may trigger China's Data Security Law (DSL) and Personal Information Protection Law (PIPL) obligations.
- Has GEHC's legal team assessed the cross-border data transfer implications for the Beijing plant's inspection data?
- Is the design able to accommodate a China-local hub or data residency configuration if legal requires it?

### 4.3 Long-Term Support and Key Person Risk
**Phase 4 describes a "long-term support, maintenance, and enhancement framework." The approach note does not address knowledge transfer or bus-factor risk.**

- How much of the system's operational knowledge (configuration, fine-tuned model weights, DCAT-to-plant mappings) exists only in TCS engineers' heads versus in documented, versioned configuration within the system?
- What is the offboarding plan if TCS's engagement with GEHC ends? Is there a formal knowledge transfer and source escrow arrangement?

---

## 5. Operational & Process Risk

### 5.1 Inspection Continuity During Sync
**The approach note claims "no container restart required" for template updates because `process_label()` reads from disk each time. This needs verification.**

- Has this been tested under load? A sync that replaces `label_data.json` while an inspection of the same DCAT is in mid-flight could result in the wrong OCR master data being used for the second half of a zone-based inspection.
- What is the behavior if a sync deletes a template file that is queued for inspection?

### 5.2 Offline Fallback — SSO Dependency
**The approach note proposes SSO as the primary authentication mechanism with local auth as "fallback for offline scenarios." In a manufacturing environment, the plant may be offline from the corporate network for extended periods.**

- What is the definition of "offline"? Is it only when the plant's internet connection is down, or also when the corporate SSO IdP is unreachable on the internal network?
- How long can the SSO token cache be valid before re-authentication is required? If a shift change happens during a network outage and an operator's cached SSO token has expired, can they log in?
- How are SSO certificates rotated without disrupting plant operations?

### 5.3 Failure Mode — What Does an Operator See?
**The approach note is comprehensive on the happy path but thin on failure mode UX. On the plant floor, a confused operator is a production risk.**

- If the sync agent fails to pull a new template, does the system continue with the old template (silently), warn the operator, or block inspections for the affected DCAT?
- If the Central Hub is unreachable and a new product line needs to be started at a plant, who has the authority to manually add templates to the edge device, bypassing the approval workflow?
- Is there a documented emergency procedure for each failure scenario?

### 5.4 Existing Heterogeneous Solutions — Integration Assessment
**The engagement scope covers consolidating multiple existing solutions: custom-built systems where GEHC owns the code, and off-the-shelf solutions (Keyence, Cognex). The approach note addresses only the custom solution being extended.**

- What is the assessment methodology for Keyence and Cognex systems? Are those being replaced, integrated, or maintained in parallel?
- If Keyence/Cognex systems remain at some plants, how does the Central Hub's fleet dashboard represent those plants' inspection data? Or does it not?
- What is the migration path for plants currently running Keyence/Cognex? Is there a parallel validation period where both old and new systems run simultaneously?

---

## 6. Performance & Scale

### 6.1 Central Hub Under Concurrent Sync Load
**At scale, if 20+ plants sync simultaneously (e.g., after a global template update), what is the expected load on the Central Hub's artifact store and API?**

- The approach note says a typical sync is "<1MB." But a global update affecting all DCATs across all families could be hundreds of MB across all concurrent plant syncs. Has this been load-tested?
- Is there rate limiting or a sync queue on the Central Hub to prevent all plants from hammering the artifact store simultaneously?
- Is the artifact store (MinIO/NFS) on the same host as the hub API? What is the I/O separation model?

### 6.2 PostgreSQL — Single Instance at Scale
**PostgreSQL is proposed as the central metadata store. With 20+ plants each pushing telemetry every 15 minutes, plus audit log writes, sync state updates, and web UI queries — what is the sizing and connection pooling model?**

- Has a capacity sizing analysis been done? What is the expected connection count, TPS, and storage growth rate over 3 years?
- Is there a read replica for the Fleet Dashboard, or does it query the primary directly? The dashboard could run expensive aggregation queries that compete with write workloads.

---

## 7. Summary: Key Questions Requiring Written Response Before Approval

| # | Question | Owner | Priority |
|---|---|---|---|
| 1 | What is the cryptographic signing model for sync manifests? Who signs, how is the key managed? | Security | **Critical** |
| 2 | How is the Docker socket exposure (`helper` container) mitigated in the K3s migration? | Security | **Critical** |
| 3 | Is there an emergency patch plan for the currently deployed hardcoded JWT vulnerability? | Security | **Critical** |
| 4 | Has the Ultralytics AGPL-3.0 license been reviewed by GEHC Legal for commercial use? | Legal/IP | **Critical** |
| 5 | What is the legal assessment for cross-border data transfer from Beijing plant? | Legal | **Critical** |
| 6 | How is the PostgreSQL audit_log made genuinely tamper-proof (not just application-layer append-only)? | Regulatory | **High** |
| 7 | Does the approval workflow constitute a 21 CFR Part 11 compliant electronic signature? | Regulatory | **High** |
| 8 | What is the CSV validation boundary and who owns the Validation Master Plan? | Regulatory | **High** |
| 9 | What is the RTO/RPO for Central Hub failure? Is there a DR site? | IT Infrastructure | **High** |
| 10 | How are race conditions between sync agent writes and active inspections prevented? | Engineering | **High** |
| 11 | Is there a threshold change validation procedure equivalent to staged code rollout? | Quality | **High** |
| 12 | What is the Keyence/Cognex integration or replacement strategy? | Architecture | **Medium** |
| 13 | What is the knowledge transfer and source escrow arrangement for long-term support? | Program Management | **Medium** |

---

*These questions do not represent a rejection of the approach. The hub-and-spoke architecture direction and the core design decisions are sound. However, the above gaps must be closed before architecture approval can be granted for a GxP-controlled, globally deployed system in GEHC medical device manufacturing.*
