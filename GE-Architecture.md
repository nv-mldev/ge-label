# GE Healthcare X-Ray Tube Label Inspection — Global Scaling Architecture

> A pragmatic, tailored architecture for scaling the label inspection system from a single Bangalore plant to global GE Healthcare manufacturing facilities. Every recommendation builds on the existing codebase — no full rewrites.

---

## Table of Contents

1. [Architecture Overview](#1-architecture-overview)
   - [Hub-and-Spoke — Component Overview & Business Value](#13-hub-and-spoke-architecture--component-overview--business-value)
   - [Regional Label Variations — Multi-Region Manufacturing](#regional-label-variations--how-the-hub-handles-multi-region-manufacturing)
2. [Edge Deployment](#2-edge-deployment)
3. [Central Hub](#3-central-hub)
4. [Data Sync Strategy](#4-data-sync-strategy)
5. [Communication](#5-communication)
6. [Database Architecture](#6-database-architecture)
7. [Logo Verification Upgrade Path](#7-logo-verification-upgrade-path)
8. [Training Platform](#8-training-platform)
9. [Deployment & Updates](#9-deployment--updates)
10. [Security & Compliance](#10-security--compliance)
11. [Monitoring & Observability](#11-monitoring--observability)
12. [Regional Label Variations](#12-regional-label-variations)
13. [Implementation Roadmap](#13-implementation-roadmap)

---

## 1. Architecture Overview

### 1.1 Current State (Single Plant)

The system today runs as a 5-container Docker Compose stack on a single edge device per plant, connected to mobile phones over local Wi-Fi.

```
┌─────────────────────────────────────────────────────────────────────┐
│  EDGE DEVICE (GPU-enabled PC on plant floor)                       │
│                                                                    │
│  ┌──────────────┐  Socket.IO  ┌──────────────┐  Socket.IO          │
│  │ reactclient  │◄───────────►│   reports     │◄──────────┐        │
│  │ (React UI)   │  :3000      │ (Reports.js)  │  :5001    │        │
│  └──────────────┘             └──────┬───────-┘           │        │
│                                      │                    │        │
│  ┌──────────────┐             ┌──────▼───────┐    ┌───────┴──────┐ │
│  │    login      │             │ pythonsocket │    │  Mobile App  │ │
│  │(LoginServer.js│             │  (main.py)   │    │  (OkHttp)    │ │
│  │  JWT/Passport)│             │  GPU/NVIDIA  │    └──────────────┘ │
│  │  :5000        │             └──────────────┘                    │
│  └──────────────┘                                                  │
│  ┌──────────────┐                                                  │
│  │   mongo:4.4   │    ┌──────────────┐                             │
│  │   :27018      │    │    helper     │                            │
│  └──────────────┘    │(docker.sock)  │                             │
│                       └──────────────┘                             │
│                                                                    │
│  Volume mounts:                                                    │
│    ./data/labels/{family}/{dcatno}/ → templates, OCR masters       │
│    ./Images/ → captured inspection images                          │
│    ./logs/ → template matching logs                                │
└─────────────────────────────────────────────────────────────────────┘
```

**Containers** (from `docker-compose.yml`):
| Container | Role | Port |
|---|---|---|
| `reactclient` | React web UI for results display | 3000 |
| `login` | JWT auth via Passport.js | 5000 |
| `reports` | Socket.IO hub, REST API, training endpoints | 5001 |
| `pythonsocket` | Vision pipeline (YOLO, PaddleOCR, OpenCV) | — |
| `mongo` | MongoDB 4.4 for inspection records | 27018 |
| `helper` | Docker socket access, image/log management | — |

### 1.2 Target State (Hub-and-Spoke)

```
                    ┌─────────────────────────────────────┐
                    │         CENTRAL HUB                  │
                    │  (GE Private Cloud / Bare Metal)       │
                    │                                       │
                    │  ┌─────────────┐  ┌───────────────┐  │
                    │  │  Training    │  │ Model Registry │  │
                    │  │  Portal      │  │ & Artifact     │  │
                    │  │  (Web App)   │  │ Store          │  │
                    │  └─────────────┘  └───────────────┘  │
                    │  ┌─────────────┐  ┌───────────────┐  │
                    │  │  Fleet       │  │  PostgreSQL    │  │
                    │  │  Dashboard   │  │  (metadata,    │  │
                    │  │              │  │   config, audit)│  │
                    │  └─────────────┘  └───────────────┘  │
                    │  ┌─────────────┐  ┌───────────────┐  │
                    │  │  Config      │  │  Logo Library  │  │
                    │  │  Manager     │  │  (blob store)  │  │
                    │  └─────────────┘  └───────────────┘  │
                    └────────┬──────────────────┬──────────┘
                             │                  │
        Rancher (K3s)  │                  │  Data Sync
        (code updates)  │                  │  (templates,
                             │                  │   OCR masters)
            ┌────────────────┼──────────────────┼────────────┐
            │                │                  │            │
    ┌───────▼──────┐  ┌──────▼───────┐  ┌──────▼──────┐    ...
    │  Edge: Plant  │  │  Edge: Plant  │  │  Edge: Plant │
    │  Bangalore    │  │  Beijing      │  │  Budapest    │
    │  (unchanged   │  │  (unchanged   │  │  (unchanged  │
    │   5-container  │  │   5-container  │  │   5-container│
    │   stack)       │  │   stack)       │  │   stack)     │
    └──────────────┘  └──────────────┘  └──────────────┘
```

**Key principle:** The edge stack stays intact. The central hub is additive — it layers management, training, and sync on top of what already works.

### 1.3 Hub-and-Spoke Architecture — Component Overview & Business Value

This section provides a customer-facing explanation of each component in the target architecture, what it does, and the tangible value it delivers to GE Healthcare's global manufacturing operations.

---

#### Edge Devices (Spoke — One Per Plant)

Each manufacturing plant has a dedicated edge device — a GPU-enabled PC on the factory floor — running the complete label inspection system. The edge device operates **fully offline**; it does not depend on a cloud connection to perform inspections. Workers use a mobile phone to capture label images, and results appear on a local screen within seconds.

**What this means for the customer:**
- **Zero downtime from network outages.** If the corporate network or internet goes down, inspections continue uninterrupted. The plant floor never stops because of a connectivity issue.
- **Fast response times.** All image processing (barcode reading, logo verification, OCR text checking) happens locally on the GPU. There is no round-trip to a remote server, so results are returned in under 3 seconds.
- **Simple hardware footprint.** Each plant needs only one PC with a GPU, connected to the plant's local Wi-Fi. No rack servers, no cluster management, no specialized IT support at the plant level.
- **Independent operation.** Each plant's system is self-contained. A problem at one plant does not affect any other plant. Inspection data (pass/fail records, images) is stored locally and remains available even if centralized systems are unreachable.

---

#### Central Hub (Hub — Single Deployment)

The central hub is hosted within GE's private cloud or on a bare metal VM and serves as the single point of management for the entire global fleet of edge devices. It does **not** perform inspections — it manages the content, configuration, and visibility that all plants share.

The central hub consists of six components:

---

##### 1. Training Portal

A web-based application where quality engineers create and manage label definitions for new products. Instead of traveling to each plant to manually train the system, an engineer at any location opens a browser, uploads a photo of a new label, and the system automatically detects logos and text regions using AI. The engineer reviews and corrects the auto-detected results, then submits the definition for approval.

**What this means for the customer:**
- **Dramatically faster onboarding of new products.** Today, training a new label requires a skilled engineer to manually draw bounding boxes around each logo and text field — a tedious, error-prone process. The training portal automates 80–90% of this work by pre-detecting content, reducing training time from hours to minutes per label.
- **No travel required.** A quality engineer in Bangalore can define labels for a product that will be inspected in Beijing. Label definitions are created once and distributed globally.
- **Consistency across plants.** Every plant inspects the same label using the same definition. There is no risk of one plant having slightly different templates or OCR expectations than another.
- **Built-in approval workflow.** A second authorized person must review and approve every label definition before it goes live. This enforces the separation of duties required by quality regulations and ensures no untested definition reaches the production floor.

---

##### 2. Model Registry & Artifact Store

A centralized storage system that holds all the files the inspection system needs — master label images, logo templates, OCR reference text, and AI model weights. Every file is versioned, checksummed, and traceable to the person who created it and the person who approved it.

**What this means for the customer:**
- **Single source of truth.** There is one authoritative copy of every template and configuration. Plants never end up with outdated or mismatched files.
- **Full traceability.** For every template image on every edge device, the system can answer: who created it, when, who approved it, and what version it is. This is essential for audit readiness and regulatory compliance.
- **Safe rollbacks.** If a newly deployed template causes unexpected inspection failures at a plant, the previous version can be restored instantly from the artifact store without any manual file management.
- **Efficient distribution.** When a plant syncs, it downloads only the files that have changed since the last sync — not the entire dataset. This keeps network usage low and sync times short, even over limited bandwidth connections.

---

##### 3. Fleet Dashboard

A real-time monitoring interface that gives global quality leadership a single view of every plant's inspection system — device health, inspection throughput, pass/fail rates, software versions, and sync status.

**What this means for the customer:**
- **Global visibility from one screen.** Quality managers and plant leadership can see, at a glance, which plants are operational, which are experiencing issues, and how each plant is performing — without calling anyone or logging into individual systems.
- **Proactive issue detection.** If a plant's fail rate suddenly spikes, or a device goes offline, or a sync fails, the dashboard surfaces an alert immediately. Problems are caught and addressed before they impact production schedules.
- **Version compliance tracking.** The dashboard shows exactly which software version and which template version each plant is running. This makes it easy to verify that all plants have received the latest updates, which is critical during product launches or regulatory changes.
- **Data-driven decision making.** Historical inspection data aggregated across plants enables trend analysis — identifying whether certain label types, product families, or plants consistently have higher defect rates, so corrective actions can be targeted.

---

##### 4. PostgreSQL Database

The central relational database that stores all structured metadata — plant registrations, product catalogs, user accounts, role permissions, label definitions, sync state, and a complete audit trail of every action taken in the system.

**What this means for the customer:**
- **Regulatory-grade audit trail.** Every change — a template upload, a label approval, a configuration modification — is recorded with who did it, when, and what changed. This immutable audit log supports FDA 21 CFR Part 11 requirements for electronic records in medical device manufacturing.
- **Reliable access control.** User roles (operator, engineer, approver, admin) and plant-level permissions are managed centrally, ensuring that only authorized personnel can create, approve, or deploy label definitions.
- **Structured querying.** Unlike file-based storage, a relational database enables powerful queries: "Show me all labels that use the CE Mark across all product families," or "Which plants have not synced in the last 24 hours?" These queries power the fleet dashboard and reporting capabilities.

---

##### 5. Config Manager

A service that manages the configuration for each plant — which product families and DCAT numbers a plant inspects, sync schedules, feature flags, and threshold settings. When a plant's product mix changes (e.g., a new tube model is added to the Bangalore line), the config manager updates the plant's profile so it receives the correct templates on the next sync.

**What this means for the customer:**
- **No manual configuration at the plant.** When a new product is assigned to a plant, the change is made centrally. The plant's edge device automatically receives the relevant templates and configurations on its next sync cycle — no one needs to visit the device or manually copy files.
- **Plant-scoped data delivery.** Each plant receives only the data it needs, not the entire global dataset. A plant in Beijing that only manufactures QJNP tubes does not receive Gemini templates, keeping storage lean and sync times fast.
- **Centralized threshold management.** Inspection sensitivity (template matching thresholds, OCR confidence levels) can be tuned centrally per product family and pushed to all relevant plants simultaneously, ensuring uniform inspection quality.

---

##### 6. Global Logo Library

A searchable catalog of all certification marks, regulatory symbols, and company logos used across GE Healthcare's product labels worldwide — CE Mark, UL Listed, CCC Mark, WEEE Symbol, RoHS, GE logos, and others.

**What this means for the customer:**
- **Reuse instead of recreate.** When an engineer trains a new label and identifies a logo, they select it from the existing library rather than cropping and naming it from scratch. This eliminates redundant work and ensures every instance of the "CE Mark" across all products references the same verified template.
- **Regional awareness.** The logo library categorizes logos by region (EU, China, North America, Global), making it easy for engineers to identify which regulatory marks are required for a given market.
- **Faster training with fewer errors.** During the semi-automated label decomposition workflow, the system suggests matching logos from the library. The engineer simply confirms or corrects the suggestion, rather than starting from a blank slate.

---

#### Communication Channels (Hub-to-Spoke)

The hub and spoke communicate through two distinct channels, each purpose-built for its role:

| Channel | What It Carries | Direction | Technology |
|---|---|---|---|
| **Code Updates** | Software container images (vision pipeline, web UI, services) | Hub → Edge | Rancher + K3s (open source) |
| **Data Sync** | Templates, OCR masters, label configs, product catalog | Hub ↔ Edge | HTTPS REST API via Sync Agent (new) |

**What this means for the customer:**
- **Updates without downtime.** Template and configuration changes (new products, updated logos) are delivered as lightweight data syncs — no container rebuilds, no system restarts, no inspection interruptions. The edge device picks up new data seamlessly.
- **Code updates are controlled.** Actual software changes (bug fixes, new features) go through a separate, managed deployment channel with staged rollouts — canary at one plant, then regional, then global — minimizing risk.
- **Bandwidth-efficient.** Data syncs use file-level checksums to transfer only what has changed. A typical sync after adding one new label transfers less than 1 MB. Code deployments happen infrequently and can be scheduled during maintenance windows.

---

#### Regional Label Variations — How the Hub Handles Multi-Region Manufacturing

GE Healthcare manufactures X-ray tubes for markets worldwide. Each market has its own regulatory requirements — different certification logos, different languages, different compliance text. A tube sold in Europe must carry a CE Mark and English/German text, while the same tube sold in China must carry a CCC Mark and Chinese text. The hub-and-spoke architecture handles this natively, without any special configuration or workarounds.

**How it works:**

Every product variant is identified by a unique **DCAT number** — GE's internal identifier for a specific product configuration. When the same tube model is manufactured for different regions, each regional variant gets its own DCAT number. Each DCAT carries its own set of label definitions — the specific logos, text, and templates required for that market.

```
Example: Gemini X-Ray Tube

  Gemini / D3185T  →  European variant
                       Labels include: CE Mark, WEEE Symbol, English text ("220-240V")

  Gemini / D3187T  →  Chinese variant
                       Labels include: CCC Mark, Chinese text ("220V", "中国制造")

  Gemini / D3189T  →  North American variant
                       Labels include: UL Listed, FCC Mark, English text ("120V")
```

Each variant has its own complete set of master images, logo templates, OCR reference text, and inspection configuration — all stored independently in the central hub's artifact store.

**How plants receive only what they need:**

Each plant is assigned the specific product variants (DCATs) it manufactures. The Config Manager in the central hub maintains this mapping. When a plant's sync agent connects, it receives only the label data for its assigned DCATs — nothing more.

```
Example: Three plants, three different data sets

  Bangalore Plant
    Assigned: Gemini/D3185T, Gemini/D3186T, MX100/5237529
    → Receives only EU Gemini templates + MX100 templates

  Beijing Plant
    Assigned: Gemini/D3187T, QJNP/D3141T, QJNP/D3142T
    → Receives only CN Gemini templates + QJNP templates

  Waukesha Plant (USA)
    Assigned: Gemini/D3189T, Vamana Rad/5331186
    → Receives only NA Gemini templates + Vamana Rad templates
```

A plant in Beijing never receives European label templates, and a plant in Budapest never receives Chinese ones. This keeps each edge device lean — it stores only the data relevant to its production line.

**What this means for the customer:**

- **No custom software per region.** Every plant runs the exact same inspection software. The only difference between a European plant and a Chinese plant is the label data (templates, logos, OCR text) that the sync agent delivers. This eliminates the need to maintain regional software branches or custom builds.
- **Adding a new region is a data task, not an engineering task.** When GE expands into a new market (e.g., launching a tube variant for South Korea), the process is: (1) create the new DCAT's label definitions in the Training Portal, (2) assign the DCAT to the manufacturing plant, (3) the sync agent delivers the templates automatically. No code changes, no new deployments, no IT involvement at the plant.
- **Regulatory logos are managed globally, applied locally.** The Global Logo Library holds verified templates for all certification marks worldwide (CE, CCC, UL, WEEE, RoHS, KCC, etc.). When an engineer trains a label for a new regional variant, they pick the required marks from this shared library. This guarantees that the "CE Mark" template used in Budapest is identical to the one used in Bangalore — consistency enforced by design.
- **Plants can manufacture for multiple regions.** If a single plant produces tubes for both the European and Chinese markets, it simply gets assigned both sets of DCATs. The inspection system automatically loads the correct label definitions based on the DCAT number of the tube being inspected. The operator does not need to switch modes or select a region — the system handles it.
- **Clear audit trail per region.** Because each regional variant is a distinct DCAT with its own label definitions, the audit trail clearly shows which templates were used for which market. During regulatory audits, GE can demonstrate exactly which inspection criteria were applied to products destined for a specific region, and when those criteria were last updated and by whom.

---

#### Summary: How the Architecture Serves Key Stakeholders

| Stakeholder | What They Get |
|---|---|
| **Plant Floor Operator** | Fast, reliable inspections that work offline. No change to daily workflow. |
| **Quality Engineer** | AI-assisted training portal that reduces label onboarding from hours to minutes. Create once, deploy globally. |
| **Quality Manager / Plant Head** | Real-time fleet dashboard showing inspection performance, device health, and compliance status across all plants. |
| **IT / DevOps** | Managed deployments via Rancher fleet management. Data sync is automatic. No manual file transfers. No vendor lock-in — fully open source. |
| **Regulatory / Compliance** | Complete audit trail with electronic signatures, separation of duties, version control on every artifact. FDA 21 CFR Part 11 aligned. |
| **Global Leadership** | A scalable system that adds new plants by registering a device and assigning products — no code changes, no new infrastructure per plant. |

---

## 2. Edge Deployment

### 2.1 Keep the Single-Container Vision Backend

**Do NOT decompose into microservices.** The vision pipeline in `main.py` processes one image at a time in a sequential pipeline:

```
receive_data → preprocess → [process_traveller | zone_inspect | process_label] → python_response
```

Splitting this into 5 microservices (as suggested in `scaling.md`) adds inter-container networking overhead, deployment complexity, and debugging difficulty with zero throughput benefit. The pipeline is inherently sequential per image.

**What to do instead:**
- Keep `pythonsocket` as a single container
- Improve internal modularity via Python packages (already partially done with `template_module.py`, `ocr_module.py`, `utils/`)
- If a plant needs higher throughput, run multiple replicas of the same container behind a simple load balancer

### 2.2 Plant Configuration File

Add a `plant_config.json` to each edge device to identify it within the global fleet:

```json
{
  "plant_id": "blr-01",
  "plant_name": "Bangalore Plant 1",
  "region": "apac",
  "device_id": "GE-Label-Inspection-01",
  "rancher_cluster": "ge-label-blr-01",
  "sync_endpoint": "https://central-hub.gehealthcare.internal/api/sync",
  "supported_families": ["Gemini", "MX100", "QJNP"],
  "sync_interval_minutes": 60,
  "telemetry_enabled": true
}
```

This file is read by the new sync agent (Section 4) and telemetry service (Section 11). It extends the existing configuration pattern without replacing it.

### 2.3 Edge Stack Changes Summary

| Component | Change | Rationale |
|---|---|---|
| `pythonsocket` | No change | Works as-is |
| `reports` | Add local queue (SQLite) | Resilience for Socket.IO drops |
| `login` | Fix JWT secret, add SSO | Security (Section 10) |
| `reactclient` | No change | Works as-is |
| `mongo` | No change | Local inspection records stay local |
| `helper` | No change | Works as-is |
| **New: `sync-agent`** | Add container | Pulls data from central hub |
| **New: `telemetry`** | Add sidecar/cron | Pushes metrics to central hub |

---

## 3. Central Hub

The central hub is a new deployment that does **not** exist today. It provides fleet-wide management, training, and data distribution.

### 3.1 Components

```
┌─────────────────────────────────────────────────────────────┐
│  CENTRAL HUB                                                 │
│                                                               │
│  ┌──────────────────────────────────────────────────────┐    │
│  │  Training Portal (Web App)                            │    │
│  │  - Upload master labels                               │    │
│  │  - Semi-automated decomposition (PaddleOCR + YOLO)    │    │
│  │  - Human-in-the-loop verification                     │    │
│  │  - Approval workflow                                   │    │
│  │  - Global logo library browser                        │    │
│  └──────────────────────────────────────────────────────┘    │
│                                                               │
│  ┌────────────────┐  ┌────────────────┐  ┌───────────────┐   │
│  │ Model Registry  │  │ Config Manager │  │ Fleet Dashboard│  │
│  │ - YOLO weights  │  │ - label_data   │  │ - Device status│  │
│  │ - OCR models    │  │   .json per    │  │ - Inspection   │  │
│  │ - Versioned     │  │   DCAT         │  │   throughput   │  │
│  │   artifacts     │  │ - ocr_master   │  │ - Sync status  │  │
│  └────────────────┘  │   _data.json   │  │ - Alerts       │  │
│                       │ - FamilyAnd    │  └───────────────┘   │
│  ┌────────────────┐  │   Details.json  │                      │
│  │ Artifact Store  │  └────────────────┘                      │
│  │ (Blob Storage)  │                                          │
│  │ - master.jpg    │  ┌────────────────┐                      │
│  │ - ocr_master    │  │  PostgreSQL    │                      │
│  │   .jpg          │  │ - Plants table │                      │
│  │ - template/     │  │ - Users/RBAC   │                      │
│  │   images        │  │ - Audit log    │                      │
│  │ - reference.jpg │  │ - Sync state   │                      │
│  └────────────────┘  │ - Approvals    │                      │
│                       └────────────────┘                      │
└───────────────────────────────────────────────────────────────┘
```

### 3.2 Technology Choices

| Component | Technology | Rationale |
|---|---|---|
| Training Portal | React (reuse existing client skills) | Team already builds React UIs |
| Backend API | Node.js or Python FastAPI | Team knows both |
| Artifact Store | Harbor (private registry) + NFS/MinIO for blobs | Open source, self-hosted, no vendor dependency |
| Database | PostgreSQL | Relational metadata, RBAC, audit trails (not Cassandra — see review) |
| Model Registry | Artifact Store + version table in PostgreSQL | No need for MLflow at this scale |
| Container Orchestration | K3s (edge) + Rancher (fleet management) | Open source, runs on bare metal/VMs, no cloud vendor lock-in |
| Auth | Corporate SSO via SAML 2.0 / OpenID Connect (e.g., Keycloak or corporate IdP) | Vendor-neutral, self-hosted option available |

**Why not a globally distributed NoSQL database (Cassandra/MongoDB multi-region)?**

The data being managed centrally is:
- Small in volume (template images are typically <100KB each, JSON configs are <10KB)
- Read-heavy, write-rare (new labels are trained infrequently)
- Does not need sub-millisecond global consistency

A single PostgreSQL instance with an artifact store is sufficient. Edge devices cache their data locally and sync periodically.

---

## 4. Data Sync Strategy

### 4.1 Core Principle: Separate Code from Data

The critical insight from the review: **templates and OCR ground truth are data, not code.** Adding a new logo template should never trigger a Docker image rebuild.

| What | How it's deployed | When it changes |
|---|---|---|
| Vision pipeline code (`main.py`, modules) | Container image via Rancher/K3s | Rare (feature changes) |
| YOLO/PaddleOCR model weights | Docker image or sync agent | Rare (model retraining) |
| Logo templates (`template/*.jpg`) | **Sync agent** (new) | Frequent (new products) |
| OCR masters (`ocr_master_data.json`) | **Sync agent** (new) | Frequent (new products) |
| Label config (`label_data.json`) | **Sync agent** (new) | Frequent (new products) |
| Master images (`master.jpg`, `reference.jpg`) | **Sync agent** (new) | Frequent (new products) |
| Product catalog (`FamilyAndDetails.json`) | **Sync agent** (new) | Moderate (new families) |
| Zone definitions (`Zone_Details/`) | **Sync agent** (new) | Moderate (new products) |

### 4.2 Sync Agent Design

A new lightweight container (`sync-agent`) runs on each edge device. It periodically pulls data updates from the central hub.

```
┌─────────────────────────────────────────────────────┐
│  sync-agent container                                │
│                                                       │
│  1. Read plant_config.json                           │
│     → Get plant_id, supported_families, sync_endpoint│
│                                                       │
│  2. GET /api/sync/manifest?plant_id=blr-01           │
│     → Receive manifest of files with checksums       │
│                                                       │
│  3. Compare with local manifest                      │
│     → Identify new/changed/deleted files             │
│                                                       │
│  4. Download only changed files (delta sync)         │
│     → GET /api/sync/artifact/{path}                  │
│                                                       │
│  5. Write to ./data/labels/ volume mount             │
│     → Same paths the vision backend already reads    │
│                                                       │
│  6. POST /api/sync/confirm                           │
│     → Report sync status to central hub              │
└─────────────────────────────────────────────────────┘
```

**Volume mount:** The sync agent shares the same `./data` volume as `pythonsocket` and `reports`:
```yaml
# Addition to docker-compose.yml
sync-agent:
  build: ./sync_agent
  volumes:
    - ./data:/home/data                  # Same mount as pythonsocket and reports
    - ./reportservice/Zone_Details:/home/Zone_Details
    - ./reportservice/FamilyAndDetails.json:/home/FamilyAndDetails.json
  environment:
    - PLANT_CONFIG_PATH=/home/plant_config.json
  networks:
    - GE_network
```

**Sync manifest format:**
```json
{
  "version": "2025-03-15T10:30:00Z",
  "files": [
    {
      "path": "labels/Gemini/D3185T/1/master.jpg",
      "checksum": "sha256:abc123...",
      "size": 45230,
      "updated_at": "2025-03-14T08:00:00Z"
    },
    {
      "path": "labels/Gemini/D3185T/label_data.json",
      "checksum": "sha256:def456...",
      "size": 1240,
      "updated_at": "2025-03-14T08:00:00Z"
    }
  ]
}
```

The sync agent only downloads files whose checksums differ from the local copy. This keeps bandwidth low — most syncs transfer nothing or just a few small files.

### 4.3 No Docker Rebuilds for Data

Today, if someone adds a new template at a remote plant, the process would be:
1. Add template via training portal
2. Sync agent detects the new file in the next sync cycle
3. Downloads the file to `./data/labels/{family}/{dcatno}/{label}/template/`
4. Vision backend picks it up on next inspection (it reads from disk each time)

No container restart required. The vision backend's `process_label()` reads `label_data.json` and template files from disk for each inspection — it does not cache them in memory at startup.

---

## 5. Communication

### 5.1 Keep Socket.IO for Mobile-to-Edge

**Do NOT replace Socket.IO with MQTT.** The current architecture has a 1:1 relationship (one phone → one edge server). Socket.IO already handles:
- Reconnection and connection drops (built-in)
- Binary data transfer (base64 images up to 100MB buffer — `maxHttpBufferSize: 104857600`)
- Bidirectional communication (needed for sending inspection results back)

MQTT's advantage is many-to-many pub/sub, which is irrelevant here. The real problem is Wi-Fi reliability on the plant floor, which is a network infrastructure issue, not a protocol issue.

### 5.2 Add Local Queue for Resilience

The one genuine weakness: if the Socket.IO connection drops mid-inspection, the result can be lost. Add a SQLite-backed queue in the `reports` service:

```
Mobile App ──Socket.IO──► Reports.js ──► SQLite Queue ──► pythonsocket
                                              │
                                              ▼
                                         On response:
                                         dequeue + save
                                         to MongoDB
```

**Implementation in `Reports.js`:**
- On receiving `inspect_label` or `inspect_zone`: write the request to a SQLite queue before forwarding to `pythonsocket`
- On receiving `python_response`: dequeue the request, save result to MongoDB, emit response to client
- On startup: check for unprocessed queue entries and re-submit them

This is simpler than MQTT, uses no additional infrastructure, and solves the actual reliability problem.

### 5.3 Edge-to-Hub Communication

For edge-to-central-hub communication (sync, telemetry), use standard HTTPS REST APIs:
- Sync agent → Central Hub: HTTPS GET/POST (pull model, report status)
- Telemetry → Central Hub: HTTPS POST (push metrics)
- Rancher/K3s: Manages container deployments across the fleet

No new protocols needed.

---

## 6. Database Architecture

### 6.1 Edge: MongoDB Stays

MongoDB on each edge device stores inspection results (`LiveReport`), user activity (`Activity`), revision history (`MasterHistory`), and user accounts (`User`). This works well for local operations and should not change.

**Collections (from `Reports.js`):**
| Collection | Purpose | Scope |
|---|---|---|
| `LiveReport` | Inspection results (pass/fail, images, metadata) | Per-plant |
| `MasterHistory` | Template/OCR revision tracking | Per-plant |
| `User` | Local user accounts | Per-plant (until SSO) |
| `Activity` | Login/logout tracking | Per-plant |
| `Emails` | Alert email addresses | Per-plant |

### 6.2 Central Hub: PostgreSQL

The central hub uses PostgreSQL for relational data that benefits from structured queries, joins, and ACID transactions:

```sql
-- Plants and devices
CREATE TABLE plants (
    plant_id        TEXT PRIMARY KEY,   -- 'blr-01'
    plant_name      TEXT NOT NULL,       -- 'Bangalore Plant 1'
    region          TEXT NOT NULL,       -- 'apac'
    device_id       TEXT,                -- 'GE-Label-Inspection-01'
    k3s_cluster     TEXT,                -- 'ge-label-blr-01'
    last_sync_at    TIMESTAMPTZ,
    last_heartbeat  TIMESTAMPTZ,
    status          TEXT DEFAULT 'active'
);

-- Global product catalog (replaces per-device FamilyAndDetails.json)
CREATE TABLE product_families (
    id              SERIAL PRIMARY KEY,
    family          TEXT NOT NULL,       -- 'Gemini'
    model           TEXT NOT NULL,       -- '2137130-4'
    dcat            TEXT NOT NULL,       -- 'D3185T'
    casing          TEXT,                -- '46-302837G2'
    UNIQUE(family, model, dcat)
);

-- Label definitions (source of truth for what the sync agent distributes)
CREATE TABLE label_definitions (
    id              SERIAL PRIMARY KEY,
    family          TEXT NOT NULL,
    dcat            TEXT NOT NULL,
    label_num       INTEGER NOT NULL,
    label_name      TEXT,
    template_match  BOOLEAN DEFAULT false,
    ocr             BOOLEAN DEFAULT false,
    color_check     BOOLEAN DEFAULT false,
    threshold       REAL DEFAULT 0.8,
    angle           INTEGER DEFAULT 0,
    approved_by     TEXT,
    approved_at     TIMESTAMPTZ,
    version         INTEGER DEFAULT 1,
    UNIQUE(family, dcat, label_num)
);

-- Artifact registry (tracks files in blob storage)
CREATE TABLE artifacts (
    id              SERIAL PRIMARY KEY,
    family          TEXT NOT NULL,
    dcat            TEXT NOT NULL,
    label_num       INTEGER,
    artifact_type   TEXT NOT NULL,       -- 'master', 'ocr_master', 'template', 'reference'
    filename        TEXT NOT NULL,
    blob_path       TEXT NOT NULL,       -- path in artifact store
    checksum        TEXT NOT NULL,       -- sha256
    size_bytes      INTEGER,
    uploaded_by     TEXT,
    uploaded_at     TIMESTAMPTZ DEFAULT NOW(),
    version         INTEGER DEFAULT 1
);

-- Global logo library
CREATE TABLE logo_library (
    id              SERIAL PRIMARY KEY,
    logo_name       TEXT NOT NULL UNIQUE, -- 'CE Mark', 'UL Logo', 'CCC Mark'
    category        TEXT,                 -- 'regulatory', 'company', 'safety'
    regions         TEXT[],               -- '{eu,global}' or '{cn}'
    thumbnail_path  TEXT,
    created_at      TIMESTAMPTZ DEFAULT NOW()
);

-- Audit trail (FDA 21 CFR Part 11)
CREATE TABLE audit_log (
    id              SERIAL PRIMARY KEY,
    action          TEXT NOT NULL,        -- 'label_approved', 'template_uploaded', 'config_changed'
    entity_type     TEXT,                 -- 'label_definition', 'artifact', 'user'
    entity_id       TEXT,
    performed_by    TEXT NOT NULL,
    performed_at    TIMESTAMPTZ DEFAULT NOW(),
    details         JSONB                 -- flexible payload
);

-- RBAC
CREATE TABLE users (
    id              SERIAL PRIMARY KEY,
    username        TEXT NOT NULL UNIQUE,
    email           TEXT NOT NULL UNIQUE,
    name            TEXT,
    role            TEXT NOT NULL,        -- 'operator', 'engineer', 'approver', 'admin'
    plant_ids       TEXT[],              -- which plants they can manage
    sso_subject     TEXT,                -- SSO/IdP subject ID
    created_at      TIMESTAMPTZ DEFAULT NOW()
);

-- Sync state tracking
CREATE TABLE sync_state (
    plant_id        TEXT REFERENCES plants(plant_id),
    last_manifest   JSONB,               -- last manifest sent to this plant
    last_sync_at    TIMESTAMPTZ,
    sync_result     TEXT,                -- 'success', 'partial', 'failed'
    PRIMARY KEY (plant_id)
);

-- Plant-specific product assignments
CREATE TABLE plant_products (
    plant_id        TEXT REFERENCES plants(plant_id),
    family          TEXT NOT NULL,
    dcat            TEXT NOT NULL,
    PRIMARY KEY (plant_id, family, dcat)
);
```

### 6.3 No Aggregated Analytics Replication

Edge MongoDB data (inspection results) does **not** need to replicate to the central hub in real-time. Instead:
- The telemetry service pushes **aggregated daily summaries** (pass/fail counts, throughput) to the central hub
- If detailed records are needed centrally for auditing, a nightly batch export can push to PostgreSQL or a data lake
- This avoids the complexity of real-time MongoDB replication across sites

---

## 7. Logo Verification Upgrade Path

### 7.1 Current State: Template Matching Works

The system uses `cv2.matchTemplate` in `template_module.py` for logo verification. Before template matching, `register_image()` performs image registration to correct for rotation and scaling. This two-step process (register → match) is effective and should not be replaced prematurely.

**Current pipeline in `process_label()` (`main.py`):**
```
1. Load master.jpg
2. register_image(captured, master)  →  corrected image
3. Check area ratio (threshold 0.5, tolerance 50%)
4. Check rotation angle (limit 40°)
5. template_matching(registered_image, templates)  →  pass/fail
```

### 7.2 Phase 2: MobileNetV3 Embedding Verifier (Optional)

If real-world deployment at scale reveals template matching failures (lighting variation, label degradation, print quality differences across plants), add a deep learning-based parallel verifier:

```
                    ┌──────────────────────┐
                    │   process_label()     │
                    │                       │
                    │   registered_image    │
                    │         │             │
                    │    ┌────┴────┐        │
                    │    ▼         ▼        │
                    │ template   embedding  │
                    │ _matching  _verify    │
                    │    │         │        │
                    │    ▼         ▼        │
                    │  result_A  result_B   │
                    │    │         │        │
                    │    └────┬────┘        │
                    │         ▼             │
                    │   combine_results()   │
                    │   (A AND B must pass) │
                    └──────────────────────┘
```

**Why MobileNetV3 over ORB:**
- ORB (recommended in `scaling.md`) is better than raw template matching for scale/rotation, but `register_image()` already handles that
- MobileNetV3 embeddings are robust to lighting, perspective, print quality, and partial occlusion
- The stack already includes PyTorch (dependency of `ultralytics` and `paddleocr`), so adding a small CNN is minimal overhead
- Can be fine-tuned on the logo library to achieve >99% accuracy on the specific logo set

**Implementation approach:**
1. Train a MobileNetV3-Small model to produce 256-dim embeddings for each logo class
2. Store reference embeddings alongside templates in `data/labels/{family}/{dcatno}/{label}/`
3. At inference: compute embedding similarity (cosine) between captured logo region and reference
4. Run in parallel with template matching; both must agree for a pass
5. Initially run in "shadow mode" (log disagreements, don't affect pass/fail) for validation

### 7.3 Decision Criteria

Do **not** build the embedding verifier unless:
- Template matching failure rate exceeds 2% across multiple plants
- Failures are due to visual variation (not registration failures, which should be fixed in `register_image()`)
- At least 50 logo classes are in the global library (enough training data)

---

## 8. Training Platform

### 8.1 Semi-Automated Label Decomposition

This is the highest-value feature for global scaling. Today, training requires an engineer to manually draw bounding boxes for every logo and text region. The training portal automates most of this.

**Three-step workflow:**

```
┌──────────────────────────────────────────────────────────────────┐
│  STEP 1: Upload Master Label Image                               │
│                                                                   │
│  Engineer uploads a high-quality "golden sample" photo            │
│  → Stored in artifact store as master.jpg                         │
└──────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌──────────────────────────────────────────────────────────────────┐
│  STEP 2: Automated Analysis                                      │
│                                                                   │
│  Backend AI service processes the image:                          │
│                                                                   │
│  ┌─────────────────────┐    ┌────────────────────────┐           │
│  │  PaddleOCR           │    │  YOLO (fine-tuned on    │          │
│  │  → Detect all text   │    │  certification marks)   │          │
│  │    blocks, extract   │    │  → Detect logos, symbols│          │
│  │    text content      │    │    graphical elements   │          │
│  └─────────────────────┘    └────────────────────────┘           │
│                                                                   │
│  Result: Image overlaid with color-coded bounding boxes           │
│  🔵 Blue = detected text regions                                 │
│  🟢 Green = detected logo/graphic regions                        │
└──────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌──────────────────────────────────────────────────────────────────┐
│  STEP 3: Human-in-the-Loop Verification                          │
│                                                                   │
│  Engineer reviews auto-detected regions:                          │
│                                                                   │
│  For TEXT regions:                                                 │
│  - Click blue box → See OCR-extracted text                       │
│  - Correct any errors → Tag field type (serial, voltage, etc.)   │
│  - Data saved to ocr_master_data.json format                     │
│                                                                   │
│  For LOGO regions:                                                │
│  - Click green box → System suggests matches from global library │
│  - Select known logo ("CE Mark") or name a new one               │
│  - New logos added to global library + saved as template image    │
│  - Data saved as template_*.jpg in template/ directory           │
│                                                                   │
│  For MISSED regions:                                              │
│  - Manual "Add Text Box" / "Add Logo Box" tools available        │
│  - This becomes the exception, not the rule                      │
│                                                                   │
│  ──► SUBMIT FOR APPROVAL                                         │
└──────────────────────────────────────────────────────────────────┘
```

### 8.2 Global Logo Library

A centralized, searchable library of all known logos and certification marks:

| Logo Name | Category | Regions | Usage Count |
|---|---|---|---|
| GE Healthcare Logo | Company | Global | 47 labels |
| CE Mark | Regulatory | EU | 23 labels |
| CCC Mark | Regulatory | CN | 8 labels |
| UL Listed | Regulatory | NA | 15 labels |
| WEEE Symbol | Regulatory | EU | 19 labels |
| RoHS Compliant | Regulatory | EU, APAC | 12 labels |

When an engineer trains a new label and identifies a logo, they first search this library. If the logo exists, the system reuses the existing template — ensuring consistency across all labels that use the same mark.

### 8.3 Approval Workflow

```
Engineer uploads    →    Auto-detection    →    Engineer verifies    →    Approver reviews
  master image           runs                    and corrects              and approves
                                                                                │
                                                                                ▼
                                                                    Sync agent distributes
                                                                    to target plants
```

**Approval gates:**
1. **Engineer** creates and verifies the label definition
2. **Approver** (different person — required for FDA 21 CFR Part 11) reviews:
   - Correct logo identification
   - Correct OCR ground truth text
   - Correct region/plant assignment
3. On approval: artifacts are marked as `approved` in PostgreSQL, sync agent picks them up

### 8.4 YOLO Fine-Tuning for Logo Detection

The `scaling.md` review correctly notes that "generic object detectors won't reliably distinguish between different certification marks." The YOLO model used in Step 2 should be fine-tuned on GE's specific logo set:

- **Training data:** Cropped logo images from the existing `data/labels/` directories across all families
- **Classes:** One per logo in the global library (CE, UL, CCC, GE Logo, etc.)
- **Model:** YOLOv8-nano or YOLOv8-small (already using `ultralytics` in the stack)
- **Usage:** Only for auto-detection in the training portal, not for production inspection (template matching remains the production path)

---

## 9. Deployment & Updates

### 9.1 Code Updates: K3s + Rancher (Open Source, Self-Hosted)

The current system uses Azure IoT Edge via `deployment/deployment.py` for container deployments. This architecture replaces that with **K3s + Rancher** — a fully open-source, vendor-neutral alternative that runs on bare metal VMs or any private cloud infrastructure with zero licensing costs.

#### Why K3s + Rancher

| Concern | K3s + Rancher | Azure IoT Edge |
|---|---|---|
| **Vendor lock-in** | None — fully open source (CNCF/SUSE) | Tied to Azure ecosystem |
| **Licensing cost** | Free | Azure subscription required |
| **Hosting** | Bare metal, VMs, any cloud, on-prem | Requires Azure IoT Hub (cloud) |
| **GPU support** | NVIDIA device plugin for Kubernetes | Supported |
| **Offline operation** | K3s runs fully offline once deployed | Needs Azure connectivity for management |
| **Fleet management** | Rancher UI — visual, centralized | Azure Portal / CLI |
| **Industry adoption** | Widely used in edge/IoT, industrial, telecom | Primarily Azure-centric deployments |

#### Architecture

```
GE Private Cloud (bare metal VM or private cloud)
┌─────────────────────────────────────────────────────────────┐
│  Rancher Server                                              │
│  ┌───────────────────────────────────────────────────────┐   │
│  │  Fleet Management Dashboard                           │   │
│  │  - Register/deregister edge clusters                  │   │
│  │  - Deploy workloads (Helm charts / manifests)         │   │
│  │  - Monitor cluster & pod health                       │   │
│  │  - Staged rollouts (canary → regional → global)       │   │
│  └───────────────────────────────────────────────────────┘   │
│  ┌───────────────────────────────────────────────────────┐   │
│  │  Harbor (Private Container Registry)                   │   │
│  │  - Stores all container images                        │   │
│  │  - Image scanning for vulnerabilities                 │   │
│  │  - Replication to edge registries if needed           │   │
│  └───────────────────────────────────────────────────────┘   │
└──────────────────────┬──────────────────────────────────────┘
                       │  Manages (HTTPS)
          ┌────────────┼────────────┐
          ▼            ▼            ▼
┌──────────────┐ ┌──────────────┐ ┌──────────────┐
│ K3s Agent    │ │ K3s Agent    │ │ K3s Agent    │
│ Bangalore    │ │ Beijing      │ │ Budapest     │
│              │ │              │ │              │
│ Pods:        │ │ Pods:        │ │ Pods:        │
│ - pythonsock │ │ - pythonsock │ │ - pythonsock │
│ - reports    │ │ - reports    │ │ - reports    │
│ - login      │ │ - login      │ │ - login      │
│ - reactclient│ │ - reactclient│ │ - reactclient│
│ - mongo      │ │ - mongo      │ │ - mongo      │
│ - sync-agent │ │ - sync-agent │ │ - sync-agent │
│ - helper     │ │ - helper     │ │ - helper     │
│              │ │              │ │              │
│ GPU: nvidia  │ │ GPU: nvidia  │ │ GPU: nvidia  │
│ device plugin│ │ device plugin│ │ device plugin│
└──────────────┘ └──────────────┘ └──────────────┘
```

#### How It Works

**On the central hub (Rancher Server):**
- Runs on a single bare metal VM or private cloud instance
- Provides a web UI for managing all edge clusters
- Hosts **Harbor** as the private container registry (replaces Azure Container Registry)
- Stores Kubernetes manifests / Helm charts that define the edge workloads
- Pushes updates to edge clusters via Rancher Fleet (GitOps-based)

**On each edge device (K3s Agent):**
- **K3s** is installed as a single binary (~60MB) on the bare metal PC or VM
- Registers itself with the Rancher server on first boot
- Runs all existing containers as Kubernetes pods (functionally identical to Docker Compose)
- GPU access via the **NVIDIA device plugin** for Kubernetes (same as `runtime: nvidia` in Docker)
- Continues to operate fully offline if the connection to Rancher is lost — inspections are unaffected
- When connectivity is restored, K3s syncs with Rancher and pulls any pending updates

#### Migration from Docker Compose to K3s

The existing `docker-compose.yml` translates directly to Kubernetes manifests. Each service becomes a pod:

```yaml
# Example: pythonsocket pod (equivalent to docker-compose service)
apiVersion: v1
kind: Pod
metadata:
  name: pythonsocket
  labels:
    app: ge-label-inspection
    component: vision-backend
spec:
  containers:
  - name: pythonsocket
    image: harbor.gehealthcare.internal/ge-label/pythonsocket:3.20
    stdin: true
    tty: true
    resources:
      limits:
        nvidia.com/gpu: 1
    volumeMounts:
    - name: data
      mountPath: /home/data
    - name: logs
      mountPath: /home/template_logs
  volumes:
  - name: data
    hostPath:
      path: /home/ge-label/label/GE-Label-Inspection/data
  - name: logs
    hostPath:
      path: /home/ge-label/label/GE-Label-Inspection/logs
```

The existing `deployment/deployment.py` script is replaced by Rancher's built-in deployment capabilities — no custom scripts needed. Version management, rollouts, and health monitoring are handled natively.

**Deploying code updates becomes:**
1. Build new container image → push to Harbor
2. Update the image tag in the Kubernetes manifest
3. Rancher Fleet rolls it out to target clusters (canary → regional → global)

### 9.2 Data Updates: Sync Agent (New)

Data updates (templates, OCR masters, label configs) are handled by the sync agent, **not** by Docker image rebuilds. This is the key architectural distinction from `scaling.md`'s CI/CD approach.

**Sync trigger options:**
- **Scheduled:** Every N minutes (configurable in `plant_config.json`)
- **On-demand:** Rancher triggers a sync job on the target edge cluster
- **Manual:** Operator triggers sync from the edge device UI

**Rollback:** The sync agent maintains one previous version of each file. If an inspection starts failing after a sync, the operator can trigger a rollback from the fleet dashboard.

### 9.3 Staged Rollouts

For both code and data updates:

1. **Canary:** Deploy to one edge device at one plant
2. **Validation:** Run N inspections with known-good labels, verify pass rate
3. **Regional:** Roll out to all devices in the canary plant's region
4. **Global:** Roll out to all remaining plants

The fleet dashboard (Section 11) provides visibility into which devices are running which versions.

---

## 10. Security & Compliance

### 10.1 Fix: Hardcoded JWT Secret

**Current state** (`loginservice/LoginServer.js`):
```javascript
const secretKey = "secretKey";  // CRITICAL: hardcoded secret
jwt.sign(payload, secretKey, { expiresIn: "100y" });  // CRITICAL: never expires
```

**Fix:**
```javascript
const secretKey = process.env.JWT_SECRET;  // Read from environment variable
if (!secretKey || secretKey.length < 32) {
  throw new Error("JWT_SECRET must be set and at least 32 characters");
}
jwt.sign(payload, secretKey, { expiresIn: "8h" });  // Reasonable expiration
```

- Generate a unique `JWT_SECRET` per edge device during provisioning
- Store as a Kubernetes Secret on the K3s cluster (encrypted at rest) or a local secrets file
- Set token expiration to 8 hours (one shift)
- Add refresh token mechanism for seamless re-authentication

### 10.2 SSO Integration

Replace local username/password auth with GE corporate SSO:

- **Protocol:** SAML 2.0 or OpenID Connect via the corporate Identity Provider (e.g., Keycloak if self-hosted, or any corporate IdP)
- **Flow:** Edge device's `login` service acts as a SAML Service Provider
- **Fallback:** Keep local auth as fallback for offline scenarios (plant network down)
- **Migration:** Map existing local users to SSO identities; keep `User` collection for role/permissions cache

### 10.3 Role-Based Access Control (RBAC)

| Role | Edge Permissions | Central Hub Permissions |
|---|---|---|
| `operator` | Run inspections, view reports | View own plant dashboard |
| `engineer` | Above + training mode | Create label definitions, upload templates |
| `approver` | Above | Approve label definitions for deployment |
| `plant_admin` | Above + manage local users | Above + manage plant config |
| `global_admin` | All | All |

The existing `services` object in the User model (`live`, `master`, `report`, `training` booleans) maps to this RBAC model. Extend it with an `approver` flag for the central hub.

### 10.4 FDA 21 CFR Part 11 Considerations

For medical device manufacturing, the audit trail must support:

| Requirement | Implementation |
|---|---|
| Electronic signatures | SSO identity + timestamp on all approvals |
| Audit trail | `audit_log` table in PostgreSQL (immutable, append-only) |
| Access controls | RBAC with enforced separation of duties (creator ≠ approver) |
| Data integrity | Checksums on all synced artifacts; tamper detection on edge |
| System validation | Validation protocol for each software release |
| Record retention | Inspection records retained per GE's quality policy |

**Key rule:** The person who creates a label definition cannot be the same person who approves it. Enforced in the approval workflow.

---

## 11. Monitoring & Observability

### 11.1 Edge Telemetry

Each edge device reports to the central hub via the telemetry service:

```json
{
  "plant_id": "blr-01",
  "timestamp": "2025-03-15T10:30:00Z",
  "metrics": {
    "inspections_today": 142,
    "pass_count": 138,
    "fail_count": 4,
    "avg_inspection_time_ms": 2340,
    "mobile_connection_drops": 2,
    "disk_usage_percent": 45,
    "gpu_utilization_percent": 30,
    "last_sync_at": "2025-03-15T06:00:00Z",
    "sync_status": "success",
    "container_health": {
      "pythonsocket": "running",
      "reports": "running",
      "login": "running",
      "mongo": "running",
      "sync-agent": "running"
    }
  }
}
```

**Implementation:** A cron job or lightweight sidecar that:
1. Queries MongoDB for today's inspection counts (reuses the existing `/family/all` REST endpoint logic in `Reports.js`)
2. Checks Docker container health via the `helper` container's docker.sock access
3. Reads sync state from the sync agent's local state file
4. POSTs the telemetry payload to the central hub every 15 minutes

### 11.2 Fleet Dashboard

The central hub's fleet dashboard provides a global view:

```
┌─────────────────────────────────────────────────────────────────┐
│  GE Label Inspection — Fleet Dashboard                           │
├─────────────────────────────────────────────────────────────────┤
│                                                                   │
│  PLANTS                          GLOBAL STATS (Today)            │
│  ┌─────────────┬────────┬─────┐  Inspections: 1,247              │
│  │ Plant       │ Status │Sync │  Pass Rate:   97.2%              │
│  ├─────────────┼────────┼─────┤  Active Devices: 8/10            │
│  │ Bangalore   │ 🟢     │ ✓   │                                  │
│  │ Beijing     │ 🟢     │ ✓   │  ALERTS                          │
│  │ Budapest    │ 🟡     │ ✗   │  ⚠ Budapest: sync failed 2h ago │
│  │ Waukesha    │ 🟢     │ ✓   │  ⚠ Tokyo: high fail rate (8%)   │
│  │ Tokyo       │ 🔴     │ ✓   │                                  │
│  └─────────────┴────────┴─────┘                                  │
│                                                                   │
│  VERSION MAP                                                      │
│  ┌─────────────┬───────────┬───────────┬──────────┐              │
│  │ Plant       │pythonsocket│ reports   │sync-agent│              │
│  ├─────────────┼───────────┼───────────┼──────────┤              │
│  │ Bangalore   │ 3.20      │ 3.20      │ 1.10     │              │
│  │ Beijing     │ 3.20      │ 3.20      │ 1.10     │              │
│  │ Budapest    │ 3.10      │ 3.10      │ 1.00     │              │
│  └─────────────┴───────────┴───────────┴──────────┘              │
└─────────────────────────────────────────────────────────────────┘
```

### 11.3 Structured Logging

Add structured JSON logging to the vision backend (currently uses `print()` statements):

```python
import logging
import json

logger = logging.getLogger("ge-inspection")

# Instead of: print(f"Template matching result: {result}")
# Use:
logger.info(json.dumps({
    "event": "template_match_complete",
    "plant_id": plant_config["plant_id"],
    "family": model_family,
    "dcat": dcatno,
    "label": label_num,
    "result": "pass",
    "confidence": 0.92,
    "duration_ms": 450
}))
```

Logs are written to the `./logs` volume mount (already configured) and can be shipped to a central log aggregator if needed.

---

## 12. Regional Label Variations

### 12.1 Leverage Existing DCAT-per-Region Pattern

The system already handles regional variation through its hierarchical data structure:

```
data/labels/
├── Gemini/
│   ├── D3185T/          ← DCAT for one regional variant
│   │   ├── label_data.json
│   │   ├── ocr_master_data.json
│   │   ├── 1/
│   │   │   ├── master.jpg
│   │   │   ├── ocr_master.jpg
│   │   │   ├── reference.jpg
│   │   │   └── template/
│   │   │       └── template_1708599696569.jpg   ← e.g., CE mark for EU
│   │   ├── 2/
│   │   ...
│   ├── D3186T/          ← Different DCAT = different regional config
│   │   ├── label_data.json
│   │   ...
```

Each DCAT number represents a distinct product configuration, which may include region-specific labels. A Gemini tube sold in Europe (D3185T) has different labels than one sold in China (different DCAT).

**This is already the right pattern.** The `scaling.md` recommendation to build a complex hierarchical JSON schema with explicit `region_id` fields is unnecessary — the DCAT number *is* the regional identifier.

### 12.2 Plant-Scoped Data Sync

Each plant only syncs the DCATs it needs. The `plant_config.json` specifies `supported_families`, and the `plant_products` table in PostgreSQL tracks which family+DCAT combinations are assigned to which plant.

```
Central Hub:
  All families, all DCATs, all labels → complete dataset

Bangalore plant:
  plant_products: [Gemini/D3185T, Gemini/D3186T, MX100/5237529, ...]
  → sync agent only pulls these DCATs

Beijing plant:
  plant_products: [Gemini/D3187T, QJNP/D3141T, QJNP/D3142T, ...]
  → sync agent only pulls these DCATs (may include CN-specific labels)
```

This keeps edge devices lean — a plant only has the data it needs, reducing disk usage and sync time.

### 12.3 Adding a New Region

When GE opens a new plant:
1. **Register plant** in the central hub (PostgreSQL `plants` table)
2. **Assign products** in `plant_products` table
3. **Provision edge device** — install K3s, register with Rancher, deploy workloads
4. **Sync agent** pulls the relevant templates and configs
5. **Train new labels** if the region has unique label requirements (new DCATs)

No code changes required. No new containers. Just data.

---

## 13. Implementation Roadmap

### Phase 1: Foundation (Months 1–3)

**Goal:** Fix security issues and establish the central hub.

| Task | Detail | Effort |
|---|---|---|
| Fix JWT hardcoded secret | Environment variable, 8h expiry, refresh tokens | 1 week |
| Set up Rancher Server | Install on central hub bare metal VM, configure Harbor registry | 2 weeks |
| Migrate edge to K3s | Install K3s on first edge device, convert docker-compose to K8s manifests, register with Rancher | 2 weeks |
| Build sync agent | Container that pulls data from central artifact store | 3 weeks |
| Set up PostgreSQL schema | Plants, products, artifacts, audit_log tables | 1 week |
| Build artifact store API | Upload/download/manifest endpoints | 2 weeks |
| Plant config file | Add `plant_config.json` to edge devices | 1 day |
| Edge telemetry cron | Push basic metrics to central hub | 1 week |
| Add SQLite queue to Reports.js | Local queue for inspection resilience | 1 week |

**Deliverable:** First edge device running on K3s, managed by Rancher, syncing data from a central artifact store. Security baseline established.

### Phase 2: Training Portal (Months 4–7)

**Goal:** Centralize label training with semi-automated decomposition.

| Task | Detail | Effort |
|---|---|---|
| Training portal web app | React frontend, FastAPI backend | 4 weeks |
| Auto-detection backend | PaddleOCR text detection + YOLO logo detection | 3 weeks |
| Fine-tune YOLO on logo set | Train on existing cropped templates | 2 weeks |
| Global logo library | UI for browsing, searching, assigning logos | 2 weeks |
| Approval workflow | Creator/approver separation, audit trail | 2 weeks |
| Migrate existing labels | Import current `data/labels/` into central hub | 1 week |

**Deliverable:** Engineers can train new labels from a web portal; changes sync to edge devices automatically.

### Phase 3: Fleet Management (Months 8–10)

**Goal:** Full visibility and control across all plants.

| Task | Detail | Effort |
|---|---|---|
| Fleet dashboard | Plant status, version map, alerts | 3 weeks |
| SSO integration | Corporate IdP (SAML/OIDC) for both edge and central hub | 3 weeks |
| RBAC enforcement | Role-based permissions across the system | 2 weeks |
| Staged rollout tooling | Canary → regional → global deployment workflow | 2 weeks |
| Structured logging | JSON logging in vision backend | 1 week |

**Deliverable:** Global fleet visible and manageable from a single dashboard. SSO replaces local auth.

### Phase 4: Advanced Capabilities (Months 11–12)

**Goal:** Optimize based on real-world global deployment data.

| Task | Detail | Effort |
|---|---|---|
| MobileNetV3 logo verifier | Only if template matching failure rate warrants it | 4 weeks |
| Inspection analytics | Cross-plant failure analysis, trend detection | 3 weeks |
| Automated regression testing | Run known-good images through pipeline after updates | 2 weeks |

**Deliverable:** Data-driven improvements based on global operational experience.

---

## Appendix A: Key File References

| File | Purpose | Location |
|---|---|---|
| `main.py` | Vision inspection pipeline | `vision_backend/main.py` |
| `template_module.py` | Template matching logic | `vision_backend/template_module.py` |
| `ocr_module.py` | OCR extraction and matching | `vision_backend/ocr_module.py` |
| `Reports.js` | Socket.IO hub, REST API, training endpoints | `reportservice/Reports.js` |
| `LoginServer.js` | JWT auth, Passport.js | `loginservice/LoginServer.js` |
| `deployment.py` | Legacy deployment script (replaced by Rancher/K3s) | `deployment/deployment.py` |
| `config.json` | Per-device deployment configuration | `deployment/config.json` |
| `docker-compose.yml` | Container orchestration (dev) | `docker-compose.yml` |
| `FamilyAndDetails.json` | Product catalog | `reportservice/FamilyAndDetails.json` |
| `label_data.json` | Per-DCAT label inspection config | `data/labels/{family}/{dcat}/label_data.json` |
| `ocr_master_data.json` | Per-DCAT OCR ground truth | `data/labels/{family}/{dcat}/ocr_master_data.json` |

## Appendix B: Decisions Log

| Decision | Chosen | Rejected | Rationale |
|---|---|---|---|
| Edge architecture | Single container, modular code | Microservices (5 containers) | Sequential pipeline; microservices add overhead with zero throughput benefit |
| Central database | PostgreSQL | Cassandra, MongoDB multi-region | Small, read-heavy config data; relational queries for RBAC/audit |
| Mobile protocol | Keep Socket.IO + local queue | Replace with MQTT | 1:1 relationship; MQTT's pub/sub advantage irrelevant; queue solves resilience |
| Data deployment | Sync agent (file-level delta) | CI/CD Docker rebuilds | Templates are data, not code; rebuilds are disproportionate |
| Logo verification | Keep template matching; MobileNetV3 as Phase 2 | ORB feature matching | register_image() already handles scale/rotation; deep learning more robust than ORB |
| Auth | SSO (corporate IdP) + env-var JWT secret | Keep hardcoded `"secretKey"` | Security-critical fix; vendor-neutral SSO |
| Edge orchestration | K3s + Rancher (open source) | Azure IoT Edge (proprietary) | No vendor lock-in; runs on bare metal/VMs; zero licensing cost |
