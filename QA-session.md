# QA Session — GE Label Hub-and-Spoke Architecture
## Session date: 2026-05-04

---

### Q1: What does "The edge stack stays intact, the central hub is additive" mean?

**Answer:**

This is the core architectural risk-management principle of the proposal. It means:

- The existing 5-container Docker Compose stack (pythonsocket, reports, login, reactclient, mongo) runs identically before and after the hub is introduced — no existing container is rewritten or removed.
- The plant floor is never disrupted — inspections continue while the central hub is being built out.
- The only additions to the edge are two new containers: `sync-agent` (pulls template data from the hub) and a `telemetry` sidecar (pushes metrics to the hub).
- Plants can be onboarded to the new fleet before the hub is even complete, simply by installing the existing stack.

**Trade-off:** Some technical debt is carried forward (hardcoded JWT secret, print() statements instead of structured logging). The JWT fix is flagged as urgent (Phase 1). Logging is deferred to Phase 3. The one in-place modification to an existing container is a SQLite queue added to `reports` for inspection resilience — which is itself additive (nothing removed).

---

### Q2: Can we use Jetson Orin NX instead of an edge GPU PC? Can we move CV to mobile? Does that mean shifting to Qualcomm?

**Answer:**

**Jetson Orin NX as edge device — Yes, viable.**
The proposal says "GPU-enabled PC" but the architecture doesn't hardcode that. Jetson Orin NX fits well:
- Runs the same Docker containers (ARM64 images needed, but the stack supports it)
- NVIDIA ecosystem — CUDA, TensorRT, PaddleOCR, YOLO all have Jetson/JetPack builds
- Smaller form factor, lower power, fanless options — better for factory floor
- K3s + Rancher deployment works on ARM64 (fully supported)

Main constraint: Orin NX has 8GB or 16GB unified memory vs a desktop GPU's 12GB+. At current pipeline scale (one image at a time, sequential) it's sufficient. Only a concern if multiple concurrent inspections or the MobileNetV3 verifier is added.

**Running the CV module on mobile — Not feasible.**
The vision pipeline (YOLO + PaddleOCR + OpenCV + template matching) is GPU-heavy. Porting to mobile would require quantized/pruned models (TFLite, ONNX Mobile), significant re-engineering, and would result in accuracy loss — especially PaddleOCR on complex label text. The current design is correct: mobile is just a camera and display. The phone captures the image, sends it over Socket.IO, and the result comes back. All compute stays on the edge device.

**Qualcomm ecosystem shift — Yes, that's exactly the problem.**
Pushing CV to mobile means leaving NVIDIA (CUDA/TensorRT) for Qualcomm (Hexagon DSP, SNPE/QNN SDK) — a full re-platform:
- Rewrite inference paths for Qualcomm's runtime
- Lose TensorRT optimizations
- PaddleOCR has no official Qualcomm support — would need ONNX → QNN conversion
- Separate model optimization pipeline per phone model/SoC

Not worth it. The NVIDIA edge device (PC or Jetson Orin NX) is the right compute boundary. Mobile stays thin.

---

### Q3: In the training portal, the standard label is uploaded, OCR detects text regions, and logo detector detects logos. Can we build a generic logo detector — or do such things exist already?

**Answer:**

**What the proposal uses:** A YOLO model fine-tuned specifically on GE's logo set (CE Mark, CCC Mark, UL Listed, WEEE, RoHS, GE Healthcare logo, etc.). Not generic — it knows only logos that appear on GE Healthcare labels. Intentional: generic detectors confuse similar-looking certification marks.

**Can we build a generic logo detector? Yes — two approaches:**

**Approach 1 — Fine-tuned closed-set detector (proposal's current recommendation)**
- Train YOLO on the ~20-50 logo classes in the global library
- High accuracy on known logos, fast inference
- Limitation: can't detect a logo it hasn't seen — adding a new logo requires retraining

**Approach 2 — Open-vocabulary / zero-shot detector (available today, production-ready)**
- **Grounding DINO** — detects objects by text prompt. Say "CE Mark" and it finds it, even without prior training on that class. Open source, runs on GPU.
- **OWL-ViT** (Google) — same idea, vision transformer backbone, open vocabulary
- **CLIP-based retrieval** — embed a reference logo image, find visually similar regions in the label. No class labels needed at all.

**What this means for the training portal:**
With Grounding DINO, the workflow becomes: upload master label → system runs detection with prompts from the library name list ("CE Mark", "UL Listed") → localizes logos it's never been explicitly trained on → engineer confirms or corrects → new logos added to library as reference images. No retraining needed when a new logo class is added.

**Recommendation:**

| Use case | Best tool |
|---|---|
| Training portal auto-detection | Grounding DINO (open vocab, no retraining) |
| Production inspection (pass/fail) | Fine-tuned YOLO or template matching (fast, deterministic) |

The training portal and production pipeline have different requirements — open-vocab for training, fast and deterministic for production.

---

### Q4: If training is a one-time thing, shouldn't we use Grounding DINO for production inference too?

**Answer:**

The key distinction: "training" in the portal is not model training — it is label definition. The engineer uploads a master label, DINO detects where logos and text regions are, the engineer confirms, and the output is saved template images + JSON configs on disk. No model weights are produced.

Production inference doesn't run logo detection at all. The bounding box locations are already known from the label definition step. The pipeline is:

```
Captured image → register to master → crop known regions → template match each crop → pass/fail
```

It uses `cv2.matchTemplate` (OpenCV) to compare a captured crop against a saved reference image. No neural network runs at inference time for logos.

**The split:**

| Stage | Task | Tool |
|---|---|---|
| Training portal (once per product) | Find where logos are on this label | Grounding DINO |
| Production inspection (every unit) | Does this crop match the reference? | Template matching (OpenCV) |

DINO runs once per new label definition, centrally on the hub, by an engineer — never on the edge during production. Running DINO at production inference would cost 200–500ms per image on a Jetson vs ~5ms for template matching, with no benefit since the label structure is already fully defined.

---

### Q5: The requirement is that any slight variation from the template must cause a reject. Given that, what is the most appropriate algorithm?

**Answer:**

This requirement inverts the question entirely. If any slight variation = reject, then template matching is the **right tool**, not a limitation.

You don't want robustness to variation — you want sensitivity to it. DL embedding models (MobileNetV3, EfficientNet) are trained to be invariant to small changes in lighting, print quality, and minor distortions. That invariance is exactly what you don't want — it would let slightly wrong logos pass.

**Template matching is strict by design:**
- Pixel-level comparison against the reference
- Small deviation in the logo → score drops below threshold → reject
- Threshold is tunable — tighten it to catch even smaller deviations

**The only genuine upgrade worth considering:**
Not for robustness, but for handling capture conditions (camera angle, slight perspective shift from a handheld phone). The current `register_image()` already handles this. As long as registration is working correctly, template matching gives exactly the strict verification behavior required.

**Conclusion:**
- Keep template matching
- Tune the threshold tighter if needed
- Invest in improving `register_image()` if misalignment is causing false failures
- DL models are the wrong direction — they make the system more permissive, not stricter

---

### Q6: How can we make image registration more robust?

**Answer:**

**What `register_image()` likely does today:** Detects keypoints (ORB or SIFT) on both captured image and master, matches them, computes a homography, warps the captured image to align with the master. Works under controlled conditions but has failure modes.

**Where it breaks and how to fix each:**

**1. Too few keypoints on low-texture label regions**
Labels have large uniform areas (white backgrounds, solid color blocks) — ORB/SIFT struggle here.
Fix: **SuperPoint** (learned keypoint detector, GPU-based) finds keypoints on structures classical detectors miss — text edges, logo boundaries, subtle gradients. Drop-in replacement, significantly more keypoints on label images.

**2. Bad keypoint matches pulling the homography wrong**
Classical matchers produce many false matches. If RANSAC doesn't filter them all, the homography is slightly off.
Fix: **SuperGlue** (learned matcher, pairs with SuperPoint) — uses a graph neural network to match keypoints with context. Rejects outliers far better than ratio test + RANSAC.

**3. Large perspective distortion from handheld phone**
Fix: Ensure the homography is a full **perspective homography (8 DOF)**, not affine (6 DOF). Add a distortion sanity check — if the computed homography implies an unrealistic warp, reject the image and ask operator to retake.

**4. Motion blur from handheld capture**
Fix: **Blur detection gate before registration** — compute Laplacian variance on the captured image. If below threshold, reject immediately with "image too blurry, retake." Runs in <1ms.

**5. Exposure / lighting mismatch between plants**
Fix: **CLAHE normalization** on both images before registration. Normalizes brightness differences so keypoint matching compares structure, not intensity.

**Recommended upgrade path:**

| Priority | Change | Effort | Gain |
|---|---|---|---|
| 1 | Blur detection gate before registration | 1 day | Eliminates bad inputs early |
| 2 | CLAHE normalization before keypoint detection | 1 day | Handles cross-plant lighting variation |
| 3 | Switch ORB → SuperPoint + SuperGlue | 1 week | Biggest robustness improvement, uses GPU |
| 4 | Homography sanity check (reject unrealistic warps) | 2 days | Catches bad registrations before corrupting template match |

SuperPoint + SuperGlue is the highest-leverage change — open source (Magic Leap research), PyTorch-based, runs well on the existing GPU stack.

---

### Q7: Currently using 50-60 images and training YOLO for zone detection — is this the correct approach?

**Answer:**

YOLO for zone detection on a cylinder is the right model choice. The concern is purely dataset size — 50-60 images is too few.

**Why 50-60 is insufficient:**
YOLO needs enough variation to learn different camera angles/distances, lighting conditions across plants, cylinder orientations on the fixture, and edge cases (reflections, partial visibility). With 50-60 images the model overfits to Bangalore capture conditions and will fail at Beijing or Budapest where lighting rigs and camera phones differ. Rule of thumb: minimum 200-300 images per class for YOLO to generalize.

**Fixes without capturing new images:**
1. **Augmentation** — From 50-60 real images, generate 500-600 via brightness/contrast shifts, perspective warps, blur, flips (Albumentations library). 10x dataset size at zero capture cost.
2. **Synthetic data from CAD** — Render the cylinder at different poses and lighting in Blender/Omniverse. Auto-generate YOLO annotations from geometry — zero manual annotation.
3. **Active learning post-deployment** — Collect low-confidence images from edge devices, annotate those, retrain. Model improves on real multi-plant variation over time.

---

### Q8: Annotation is costly and not normally done. Is synthetic data from CAD drawings a better option?

**Answer:**

Yes — and for this use case it's actually better than manual annotation.

**Why CAD-based synthetic data is ideal here:**
GE Healthcare already has CAD models of every X-ray tube variant with millimeter precision. The exact cylinder dimensions, label positions per DCAT, and physical landmark locations are all known. Ground truth bounding boxes can be auto-generated from CAD geometry — zero manual annotation needed. The renderer knows exactly where the label is because it placed it there.

**Pipeline:**
```
CAD model (STEP/OBJ) → Blender/Omniverse → Render at N poses x M lighting conditions
→ Auto-generate YOLO annotations from geometry → Mix with ~50 real images → Train YOLO
```

**What to vary in the renderer (domain randomization):**
- Camera pose — azimuth, elevation, distance (simulate handheld phone variation)
- Lighting — intensity, angle, color temperature (simulate different plant floors)
- Background — plain, factory floor texture
- Label surface — slight texture, glossiness differences
- Cylinder surface — metallic reflections, different finish variants

**Handling the sim-to-real gap:**
Mix the 50-60 real images into training to anchor the model to reality. Fine-tune on real images after synthetic pre-training — even 20-30 real images is sufficient when the backbone is pre-trained on thousands of synthetic ones.

**Tools:**

| Tool | Use | Cost |
|---|---|---|
| **Blender** | Rendering, scriptable via Python | Free |
| **NVIDIA Omniverse / Isaac Sim** | Photorealistic rendering, domain randomization built-in, native YOLO export | Free for research |
| **BlenderProc** | Purpose-built for synthetic training data from CAD, outputs YOLO-format annotations directly | Free, open source |

BlenderProc is the most practical starting point for this workflow.

---

### Q11: Is the device certificate just a number or random generated value?

**Answer:**

A device certificate is a structured digital document — similar in concept to a passport. It contains: device identity (name/ID), issuer (GE Healthcare Internal CA), validity period, a public key (2048-bit RSA or 256-bit EC), a unique serial number, and the CA's cryptographic signature over all of the above.

**How it works:** When the edge device is provisioned, two things are generated:
- **Private key** — stays on the edge device, never leaves, never transmitted
- **Certificate** — the public document the device presents to the hub to prove its identity, signed by GE's CA

```
Edge device: "I am BLR-01, here is my certificate"
Hub checks:  Is this signed by our CA? → Yes
Hub checks:  Is BLR-01 registered in PostgreSQL? → Yes
Hub:         Here is the manifest for BLR-01
```

**The CA:** The Certificate Authority is the trusted authority that issues and signs certificates. GE runs this internally (HashiCorp Vault PKI or Microsoft CA). A rogue device cannot forge a certificate because it doesn't have the CA's private signing key.

**Analogy:**

| Concept | Real World | This System |
|---|---|---|
| Certificate | Passport | device.crt file |
| Private key | Biometrics | device.key file (never shared) |
| CA | Government | GE's internal CA |
| Hub validation | Border officer | Hub verifying certificate signature |

**Where it lives:** Two files on the edge device, protected by filesystem permissions:
```
/etc/ge-label/device.crt   ← certificate (can be shared)
/etc/ge-label/device.key   ← private key (never shared)
```
The sync agent reads these and presents the certificate on every outbound HTTPS request — standard mTLS, built into every HTTPS library.

---

### Q10: What is the audit logging service/app?

**Answer:**

There is no separate audit logging service or app — it is a table in PostgreSQL (`audit_log`) on the central hub.

**How it works:** Every time a significant action happens, the application that performed the action writes a row: who did it + what they did + when + what changed. For example: engineer uploads a template → one row written; approver approves a label definition → one row written; sync agent deploys templates to a plant → one row written.

**Who writes to it:** Not a separate service — each hub application (Training Portal, Config Manager, Sync API) calls a shared internal function `audit_log.write(action, entity, performed_by, details)` which inserts the row.

**Why PostgreSQL and not ELK/Splunk:** The audit trail here is structured business events, not application logs. You need relational queries — "show all approvals by this user in the last 30 days" or "which templates were active on this plant on this date." PostgreSQL handles that natively. ELK/Splunk are for log volume and text search — wrong tool for this use case.

---

### Q9: What is Harbor?

**Answer:**

Harbor is an open-source container registry — a private Docker Hub that you host yourself.

**Role in this architecture:** When a Docker container image is built (pythonsocket, reports, sync-agent etc.), it needs somewhere to store and distribute to all edge devices. Harbor is that storage.
```
Developer builds image → pushes to Harbor → Rancher pulls from Harbor → deploys to edge devices
```
Instead of pulling from Docker Hub (public internet) or Azure Container Registry (vendor lock-in), Harbor is hosted on the central hub inside GE's private network.

**Why Harbor:** Private (images never leave GE's network), RBAC (control who can push/pull which images), vulnerability scanning (scans every image for known CVEs before deployment), replication (can mirror images to edge-local registries if bandwidth is a concern), open source (CNCF graduated project).

**Simple analogy:** Harbor is to container images (code) what the Artifact Store is to label templates (data). Both live on the central hub and serve the edge devices.

---

## Adversarial Q&A — GE Team Perspective

---

### AQ1: If the central hub goes down, what exactly breaks? What is your hub HA strategy?

**Answer:**
Nothing breaks on the plant floor. Inspections are fully offline — the edge stack has no runtime dependency on the hub. What degrades: new template syncs pause, fleet dashboard goes dark, training portal unavailable. These are management-plane functions, not inspection-plane.

HA strategy: The central hub runs on Kubernetes (same K3s + Rancher stack used at the edge) giving native HA — hub services run as multi-replica Deployments, PostgreSQL runs as a StatefulSet with hot standby replica via Patroni or CloudNativePG operator with automatic failover, Harbor runs in HA mode with shared storage backend. Pod failures are self-healing — Kubernetes restarts failed containers automatically. The sync agent's `sync_endpoint` never needs to change — Kubernetes Service provides a stable DNS name and load balances across hub replicas automatically. One operational model (K3s + Rancher) manages both the edge fleet and the hub. Caveat: HA requires at least two nodes for the hub — a single bare metal VM cannot self-heal. If GE's private cloud provides at least two VMs, Kubernetes handles the rest.

---

### AQ2: We already have Azure infrastructure. What is the total migration cost vs the lock-in risk you're avoiding?

**Answer:**
The switching cost is real — retraining DevOps, new tooling, migration effort estimated at 3-4 weeks engineering time.

The lock-in risk avoided: Azure IoT Hub pricing scales per device per month. At 10 plants manageable, at 50 plants globally it becomes a significant recurring cost with no leverage. K3s + Rancher has zero per-device licensing cost.

If GE prefers to stay on Azure: AKS replaces K3s at the edge, Azure Container Registry replaces Harbor. The proposal's preference for open source is a recommendation, not a hard dependency.

---

### AQ3: Worst-case window where a bad template is live on the floor after a critical error is discovered?

**Answer:**
With default 60-minute sync intervals, worst case is 60 minutes before next scheduled sync. Mitigated by: (1) fleet dashboard triggers on-demand sync push to specific plants immediately, (2) sync agent supports forced pull via Rancher job reaching all plants in under 5 minutes. Real worst-case window: time to detect the bad template + 5 minutes to push rollback. Detection is accelerated by pass rate alerting in the fleet dashboard (15-minute telemetry cycle).

---

### AQ4: Has FDA 21 CFR Part 11 alignment been validated by a qualified person or is this design intent?

**Answer:**
Design intent at this stage — not a validated system. The proposal architected controls (audit log, electronic signatures, separation of duties, access controls, record retention) to be Part 11 alignable. Formal validation — IQ/OQ/PQ protocols, validation summary report, qualified person sign-off — is a Phase 3 deliverable. GE's quality team or a third-party CSV specialist owns the validation protocol. We provide technical controls and validation support documentation. We do not sign the validation report — that is GE's regulatory responsibility.

---

### AQ5: If the hub is compromised or corrupted, what is the audit log recovery plan? How do you guarantee immutability?

**Answer:**
Two controls: (1) audit_log table is append-only — the application DB role has INSERT-only access, no UPDATE or DELETE. Deletion requires a separate DBA-level credential. (2) Audit logs are streamed to an immutable secondary store — MinIO with object lock enabled or WORM-capable storage. Even if PostgreSQL is corrupted, the audit trail exists independently. Recovery: restore PostgreSQL from last snapshot, replay audit events from immutable secondary store to fill the gap.

---

### AQ6: Chinese data sovereignty (PIPL) — how does hub-sync handle inspection records and PII for Chinese plants?

**Answer:**
The hub never pulls inspection records from the edge. Inspection results, captured images, and operator activity stay on the edge MongoDB at the Beijing plant — they never leave China. Sync is strictly hub-to-edge (templates, configs) and edge-to-hub (aggregated metrics — counts, pass rates, no PII, no images).

For user accounts: with SSO, the hub stores only the SSO subject ID and role. If PIPL requires even this stays in-country, the Beijing plant can operate with local auth fallback (already designed in). A legal review of the telemetry payload is flagged as a pre-launch gate for the China deployment.

---

### AQ7: How is the edge device authenticated to the hub? What prevents a rogue device from registering?

**Answer:**
Each edge device is provisioned with a unique device certificate issued by GE's internal CA or self-hosted Vault PKI. The sync agent presents this certificate on every HTTPS request. The hub validates it against the registered device list in PostgreSQL. A rogue device cannot self-register — registration is a manual admin action (global_admin role only). Device certificate is generated and installed during provisioning, not self-issued. Mutual TLS (mTLS) is the recommended implementation — both sides authenticate. Standard K3s + Rancher cluster communication, no additional infrastructure required.

---

### AQ8: What is the risk exposure from the hardcoded JWT secret between now and Phase 1 completion? Compensating controls?

**Answer:**
Exposure is real and acknowledged. Compensating controls while Phase 1 is in progress: (1) network isolation — edge device should only be reachable from plant local Wi-Fi, not internet; (2) physical access control — device is on factory floor, not internet-exposed; (3) the JWT only grants access to the local edge system, not the central hub. Phase 1 JWT fix is Week 1, not deferred — it is the first task in the roadmap precisely because it is the highest-severity security issue.

---

### AQ9: Walk through exactly what IT needs to do to provision a new edge device. How long? Who does it?

**Answer:**
1. GE IT (central) — Register plant in hub, assign DCATs. 30 minutes.
2. GE IT (central) — Generate device certificate, add to Rancher. 30 minutes.
3. Local IT (on-site) — Install OS, run provisioning script (installs K3s, registers with Rancher, pulls certificate). 1-2 hours.
4. Rancher (automated) — Deploys all containers. 15-30 minutes.
5. Sync agent (automated) — Pulls all assigned templates and configs. 30-60 minutes.
6. Field engineer — Smoke test with known-good label. 30 minutes.

Total: half a day for one person on-site, central IT remote for steps 1-2. No engineering travel required after the first plant — provisioning script is identical every time.

---

### AQ10: What happens if the mobile phone dies or breaks mid-shift?

**Answer:**
Mitigations: (1) Each plant should have at least two phones charged and available — operational policy, not a software problem. (2) The edge system supports multiple simultaneous mobile connections — a second phone takes over immediately with no configuration. (3) The React UI (port 3000) is accessible from any browser on plant Wi-Fi — any phone, tablet, or laptop can connect immediately. Longer term: fixed camera mount (USB or IP camera) as a permanent capture option — the vision backend accepts image input regardless of source.

---

### AQ11: Cost at each phase gate and exit criteria if GE decides not to proceed?

**Answer:**

| Phase | Duration | Engineering Effort | Exit Criteria |
|---|---|---|---|
| Phase 1 — Foundation | 3 months | ~14 weeks | One plant on K3s, syncing from hub, JWT fixed |
| Phase 2 — Training Portal | 4 months | ~14 weeks | Engineers train labels from browser, auto-sync to edge |
| Phase 3 — Fleet Management | 3 months | ~10 weeks | All plants on dashboard, SSO live |
| Phase 4 — Advanced | 2 months | ~9 weeks | Analytics live, optional DL verifier |

Each phase is independently deliverable. Exit after Phase 1 leaves a secure, centrally managed edge fleet with automated data sync — a complete usable system, not a half-finished one.

---

### AQ12: All open-source components — who provides enterprise support? What are the SLAs?

**Answer:**

| Component | Enterprise Support Option |
|---|---|
| K3s + Rancher | SUSE Rancher Enterprise Support (paid, SLA-backed) |
| PostgreSQL | EnterpriseDB or Timescale enterprise support |
| Harbor | VMware Tanzu enterprise tier |
| YOLO / PyTorch | NVIDIA AI Enterprise covers the GPU stack |

Every component has commercial backing available. Recommended approach: start with community editions, sign enterprise support contracts only for critical-path components (Rancher for fleet management, PostgreSQL for audit trail). Estimated enterprise support cost significantly lower than Azure IoT Hub licensing at scale. We can facilitate vendor introductions as part of Phase 1.

---
