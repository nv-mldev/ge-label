# GE Healthcare — X-Ray Tube Label Inspection
## Technical Deep Dive: Hub-and-Spoke Architecture

---

## 1. System Overview

GE Healthcare manufactures X-ray tubes at plants across multiple countries. Each tube carries several labels — certification marks, voltage ratings, serial numbers, regulatory symbols — that must be inspected for correctness before the product ships. Today this is done manually, which is slow, inconsistent, and difficult to scale.

The proposed system automates this inspection using computer vision. An operator uses a mobile phone to capture label images. A GPU-enabled PC on the factory floor processes the images and returns a pass/fail result within seconds — with no dependency on an internet connection.

The architecture is **hub-and-spoke**:

![Hub-and-Spoke System Overview](diagrams/diagram_01.png)

| Principle | Detail |
|---|---|
| **Offline-first** | The spoke runs all inspections locally. Hub connectivity is never required for the shop floor to operate. |
| **Hub is additive** | The hub layers management, training, and distribution on top of the existing edge stack — nothing on the edge is replaced. |
| **One software version everywhere** | Every plant runs the exact same inspection software. Regional differences are handled entirely through data, not code. |

---

## 2. Current State — Single Plant

The system today runs as a self-contained stack on a single edge PC per plant. All components run locally. The mobile phone connects over plant Wi-Fi.

### Hardware Block Diagram

![Hardware Block Diagram](diagrams/diagram_hardware.png)

**What works well today:**
- Complete offline operation — inspections run even if the plant network is down
- GPU-accelerated vision pipeline returns results in under 3 seconds
- Results displayed simultaneously on the mobile app and web dashboard

**What does not scale globally:**
- Training a new label requires an engineer to physically visit each plant and repeat the process manually
- No central view of inspection performance across plants
- Software updates require manual intervention at each device
- Each plant maintains its own isolated copy of label data with no version control

---

## 3. Target State — Hub and Spoke

The hub-and-spoke model solves the scaling problem without rebuilding the edge. A central hub is added as a new layer that manages everything the spokes share.

![Target State — Hub and Spoke Architecture](diagrams/diagram_03.png)

### Hub Components

| Component | Role |
|---|---|
| **Training Portal** | Web interface where quality engineers define new labels. AI auto-detects regions; humans review and correct; an approver signs off before anything reaches the floor. |
| **Artifact Store** | Single source of truth for every master image, logo template, and configuration file. Versioned, checksummed, traceable to creator and approver. |
| **Global Logo Library** | Searchable catalogue of all certification marks and company logos (CE Mark, CCC Mark, UL Listed, WEEE, RoHS, GE logo, etc.) categorised by region. |
| **Fleet Dashboard** | Real-time view of every plant — device status, pass/fail rates, software versions, sync state, and alerts. |
| **Config Manager** | Determines which products each plant is assigned to and therefore which label data it receives. |
| **Central Database** | Stores plant registry, user accounts, role permissions, label definitions, version history, sync state, and a complete audit trail. |
| **Deployment Manager** | Pushes software updates to edge devices using a staged rollout — canary first, then regional, then global. |

---

## 4. The Spoke — Inspection Flow

### 4.1 Session Start

Every inspection session begins with the operator selecting the product to be inspected. The system loads the correct master data for that product before any image is captured.

![Session Start Flow](diagrams/diagram_04.png)

---

### 4.2 Traveller Card Verification

Before any label is inspected, the system must confirm the identity of the specific tube being inspected. Two traveller cards are scanned — the Assembly card and the Insert card. Both must pass before label inspection begins.

![Traveller Card Verification](diagrams/diagram_05.png)

---

### 4.3 Zone and Label Inspection

After both traveller cards are confirmed, the operator moves through each zone on the X-ray tube in a defined sequence. Within each zone, individual labels are captured in order. **The sequence is enforced — the operator cannot skip a zone or label.**

![Zone and Label Inspection Flow](diagrams/diagram_06.png)

> A label failure does **not** stop the session. All zones and labels are inspected regardless. The final report captures the complete pass/fail picture across every item.

---

### 4.4 Label Region Model

Every label is decomposed into two distinct region types during training. This decomposition drives the entire inspection logic — the system knows exactly which regions to check with OCR and which to check with template matching.

![Label Region Model](diagrams/diagram_label_regions.png)

| Region Type | What it contains | How it is inspected |
|---|---|---|
| **Text Region** | Voltage ratings, serial numbers, model numbers, regulatory text, Chinese / regional language text | OCR — text is extracted and matched against the expected value defined during training |
| **Logo Region** | Certification marks (CE, CCC, UL), regulatory symbols (WEEE, RoHS), company logos | Template matching — a **matching score (0–1)** is computed against the master template; score must exceed the configured threshold to pass |

The matching score threshold is set per logo region during training and can be tuned centrally from the hub. A score below the threshold means the logo is absent, degraded, or incorrect — the specific logo name and score are recorded in the defect report.

---

### 4.5 Vision Pipeline — Per Label

After alignment, the system iterates through every defined region on the label — text regions go to OCR, logo regions go to template matching. Both produce a per-region pass/fail.

![Vision Pipeline Per Label](diagrams/diagram_07.png)

---

### 4.5 Inspection Report

Once all zones and labels are complete, the system generates a final report.

![Inspection Report Flow](diagrams/diagram_08.png)

---

## 5. The Hub — Label Onboarding

### 5.1 Semi-Automated Training Portal

Adding a new product label today requires an engineer to visit each plant and manually draw bounding boxes around every logo and text region. The Training Portal replaces this with a centrally managed, AI-assisted workflow that reduces label onboarding from hours to minutes.

![Semi-Automated Training Portal](diagrams/diagram_09.png)

---

### 5.2 Approval Workflow

No label definition reaches a plant floor without a second authorised person reviewing and approving it. This is enforced by the system.

![Approval Workflow](diagrams/diagram_10.png)


---

## 6. Hub ↔ Spoke Communication

Three independent channels operate between the hub and each spoke. Each channel handles a different concern on a different schedule.

![Hub-Spoke Communication Channels](diagrams/diagram_11.png)

---

### 6.1 Data Sync

When a label definition is approved, the assigned plants automatically receive the updated files on their next sync cycle. Only changed files are transferred.

![Data Sync Flow](diagrams/diagram_12.png)

**Key properties:**
- A sync with no changes completes in milliseconds
- If the hub is unreachable, the spoke keeps running on its current data — no degradation
- Typical sync after adding one new label transfers less than 1 MB

#### What Gets Synced — Folder Structure on the Edge Device

All synced data lands in a folder structure on the edge device organised by product family and DCAT number. The vision backend reads directly from these folders on every inspection — no database, no API call. This means new or updated files take effect on the very next inspection without any service restart.

![Data Folder Structure](diagrams/diagram_data_folders.png)

| File / Folder | What it contains |
|---|---|
| `label_data.json` | Inspection configuration — which checks to run per label, matching thresholds |
| `ocr_master_data.json` | Expected text values for every OCR field across all labels in this DCAT |
| `master.jpg` | Master reference image used for alignment before inspection |
| `reference.jpg` | Orientation reference shown to operator before capture |
| `template/*.jpg` | One image per logo region — used for template matching with score |

---

### 6.2 Software Updates

New versions of the inspection software are distributed through a GitOps-based deployment pipeline — completely separate from data sync.

#### GitOps — How Deployments Work

GitOps means **Git is the single source of truth** for what software should be running on every edge device. No one SSH-es into a device to deploy manually.

- A developer updates the deployment config in Git — specifying the new container image version and target plants
- Rancher watches the Git repository continuously and detects the change within seconds
- Rancher pushes the update to the target edge devices automatically
- If someone manually changes something on a device directly, Rancher reverts it back to what Git says — **Git always wins**

This eliminates configuration drift — every plant is guaranteed to run exactly what the Git repository declares.

| Without GitOps | With GitOps |
|---|---|
| Manual deploy to each plant separately | One Git commit deploys to all plants |
| No record of what changed or who did it | Every deployment is a git commit — full audit history |
| Hard to roll back | Rollback = revert the commit |
| Plants silently drift to different versions | Rancher enforces Git state continuously |

#### Canary Deployment Flow

Every software update goes through a staged rollout — canary first, then regional, then global. A bad update is caught at one device before it reaches the fleet.

![Canary Deployment Flow](diagrams/diagram_canary.png)

#### Model Versioning — Artifact Store + PostgreSQL

Model files are versioned through the same Artifact Store and approval workflow used for label templates.

![Model Versioning Flow](diagrams/diagram_model_versioning.png)

Every model file stored in the Artifact Store is tracked in PostgreSQL with:
- Version number
- SHA-256 checksum — detects any corruption or tampering
- Who uploaded it and when
- Who approved it and when
- Which plants are running which version

When a new model version is approved, the sync agent delivers it to edge devices exactly like a template update — no separate tooling, no extra infrastructure.

---

### 6.3 Telemetry and Fleet Monitoring

Each edge device sends a summary of its activity to the hub every 15 minutes. Raw inspection records stay on the edge — only aggregated summaries travel.

![Telemetry Flow](diagrams/diagram_14.png)

**Fleet Dashboard — what it shows:**

| Plant | Status | Sync | Vision Stack | Web Services | Data Version |
|---|---|---|---|---|---|
| Bangalore | 🟢 Online | ✓ | v3.20 | v3.20 | 2025-03-15 |
| Beijing | 🟢 Online | ✓ | v3.20 | v3.20 | 2025-03-15 |
| Budapest | 🟡 Degraded | ✗ | v3.10 ⚠ | v3.10 ⚠ | 2025-02-28 |
| Waukesha | 🟢 Online | ✓ | v3.20 | v3.20 | 2025-03-15 |
| Tokyo | 🔴 Offline | ✓ | v3.20 | v3.20 | 2025-03-15 |

---

## 7. Regional Label Handling

GE Healthcare manufactures X-ray tubes for multiple markets. Each market has different regulatory requirements — different certification logos, different languages, different compliance text. The system handles this natively through the DCAT number system — no regional software variants, no custom builds.

![Regional Label Handling](diagrams/diagram_15.png)

Each product variant has a unique DCAT number. The Config Manager on the hub records which DCATs each plant is assigned to. When the sync agent connects, it receives only the files for its assigned DCATs — a plant in Beijing never receives European label templates.

**Adding a new region** is a data task, not an engineering task:

![Adding a New Region](diagrams/diagram_16.png)

No code changes. No container rebuilds. No plant visits.

---

## 8. Software Stack

### Edge Device (Spoke)

| Layer | Technology | Purpose |
|---|---|---|
| Vision & AI | Python · OpenCV · PaddleOCR · YOLO · PyTorch | Image alignment, logo detection, text extraction, barcode decoding |
| Web Services | Node.js · Socket.IO · Express | Real-time message routing, REST API, session management |
| Auth | Passport.js · JWT | Operator login and session control |
| Web UI | React | Live results dashboard, training interface |
| Local Database | MongoDB | Inspection records, user accounts, revision history |
| Containerisation | Docker → K3s | Isolated, reproducible service packaging |
| GPU Runtime | NVIDIA CUDA | Accelerated vision processing |

### Central Hub

| Layer | Technology | Purpose |
|---|---|---|
| Training Portal | React · FastAPI (Python) | Label definition interface for quality engineers |
| Fleet Manager | Rancher · K3s | Software deployment and version management across all edge devices |
| Container Registry | Harbor | Private registry for all container images — no cloud vendor dependency |
| Artifact Store | MinIO | Binary storage for templates, master images, and model files |
| Central Database | PostgreSQL | Plant registry, product catalog, user roles, audit trail, sync state |
| Auth | Corporate SSO (SAML 2.0 / OpenID Connect) | Centralised identity mapped to role-based access |

### Communication Channels

![Communication Stack](diagrams/diagram_17.png)

---

## 9. Key Design Decisions

| Decision | What was chosen | What was not chosen | Why |
|---|---|---|---|
| **Offline-first edge** | Full local operation, hub not required for inspections | Cloud-dependent processing | Manufacturing cannot stop because of a network issue |
| **Hub is additive** | New hub layer on top of unchanged edge stack | Full system rewrite | Preserves a proven, working system — reduces migration risk |
| **Data and code travel separately** | Templates via sync agent · Software via fleet manager | Single CI/CD pipeline rebuilding Docker images for every data change | A new label template should not require a software deployment. Different concerns, different frequencies. |
| **Per-plant scoped data** | Each plant receives only the product data it is assigned | Replicate all data to all plants | Keeps edge devices lean · prevents cross-region data exposure · faster sync |
| **AI-assisted training portal** | Auto-detection + human verification | Fully manual bounding box drawing | Reduces label onboarding from hours to minutes · consistent across all plants |
| **Separation of duties on approval** | Creator and approver must be different people | Single-person approval | Regulatory requirement — prevents untested definitions reaching the production floor |
| **Aggregated telemetry only** | Summaries sent to hub · raw records stay on edge | Real-time replication of all inspection records | Fleet visibility does not require raw data centrally — summaries are sufficient |
| **Staged software rollouts** | Canary → region → global | Direct deploy to all plants simultaneously | One bad update affects one device, not the entire fleet |
| **Single vision service per plant** | One processing service | Microservices per inspection function | Inspection is a sequential pipeline per image — splitting adds network overhead with no throughput benefit |
