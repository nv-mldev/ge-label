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
