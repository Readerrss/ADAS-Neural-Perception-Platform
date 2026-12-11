---

### 3. `ARCHITECTURE.md`
```markdown
# Algorithmic & Telemetry Specification

This document details the mathematical formulations and streaming protocols implemented across `detector.py`, `tracker.py`, `arbitration.py`, `renderer.py`, and `cockpit.js`.

---

## 1. Tri-Regime Monocular Depth Fusion (`tracker.py`)

Given focal length $f_{\text{cal}} = 720.0 \times (H_{\text{frame}} / 720.0)$, camera mounting height $H_{\text{cam}} = 1.45\text{ m}$, and horizon line $y_{\text{horizon}} = 0.46 H_{\text{frame}}$, each detection computes two complementary distance estimates:

$$z_{\text{optical}} = \frac{H_{\text{real}}(c_i) \cdot f_{\text{cal}}}{h_{\text{box}}}, \qquad z_{\text{ground}} = \frac{f_{\text{cal}} \cdot H_{\text{cam}}}{\max(y_2 - y_{\text{horizon}}, \Delta y_{\min})}$$

The two estimates are fused across three operational regimes:
* **Surface Anomalies (`pothole`, `speed_bump`):** $z_{\text{fused}} = 0.25 z_{\text{optical}} + 0.75 z_{\text{ground}}$
* **Near-Field / Large Obstacles ($y_2 > 0.60 H_{\text{frame}}$ or $h_{\text{box}} > 140 \cdot \text{scale}$):** $z_{\text{fused}} = 0.85 z_{\text{optical}} + 0.15 z_{\text{ground}}$
* **Mid-to-Far Field ($y_2 \le 0.60 H_{\text{frame}}$):** $z_{\text{fused}} = 0.45 z_{\text{optical}} + 0.55 z_{\text{ground}}$

All depth estimates are clamped to the operating range $[1.8\text{ m}, 55.0\text{ m}]$, and lateral offset is computed as $x_i = \text{clip}\left(\frac{(x_{\text{center}} - c_x) z_{\text{fused}}}{f_{\text{cal}}}, -12.0, 12.0\right)$.

---

## 2. Global 1-to-1 Tracking & Least-Squares Kinematics (`tracker.py`)

* **Global Best-Pair Association:** Candidate pairs between current detections and active tracks are gated by class-group compatibility, bounding-box overlap ($\text{IoU} \ge 0.15$), normalized 2D center jump ($\le 0.18 W_{\text{frame}}$), and 3D spatial distance ($d_{\text{spatial}} < 2.5\text{ m}$), then matched greedily in descending order of composite score.
* **Center-Size Dual-EMA Filtering:** Metric coordinates $(x_i, z_i)$ and bounding-box center/dimensions $(c_x, c_y, w, h)$ are smoothed via independent Exponential Moving Averages with a 1-pixel deadband.
* **8-Frame Least-Squares Velocity & TTC:** Longitudinal closing rate $v_{z,i}$ and lateral velocity $v_{x,i}$ are estimated from the ordinary least-squares slope over an 8-frame rolling history buffer:
  $$v_{z,i} = -\frac{\text{Cov}(t, z)}{\text{Var}(t)}, \qquad v_{x,i} = \frac{\text{Cov}(t, x)}{\text{Var}(t)}, \qquad TTC_i = \begin{cases} z_i / v_{z,i} & \text{if } v_{z,i} > 0.30\text{ m/s} \\ \infty & \text{otherwise} \end{cases}$$

---

## 3. Contextual Hazard Arbitration Module — CHAM (`arbitration.py`)

### A. Five-Factor Base Risk ($R_i$)
$$R_i = 0.30 D_i + 0.25 T_i + 0.25 O_i + 0.10 V_i + 0.10 C_i$$
* **Distance Risk ($D_i$):** $\text{clip}\left(1 - \frac{z_i - 1.8}{28.0 - 1.8}, 0, 1\right)$
* **Piecewise TTC Risk ($T_i$):** $1.0$ for $TTC_i \le 1.8\text{ s}$, linear decay over $(1.8\text{ s}, 5.5\text{ s})$, and $0.0$ for $TTC_i \ge 5.5\text{ s}$.
* **Ego-Corridor Overlap ($O_i$):** Fractional intersection of the hazard box with the perspective-projected ego corridor ($\pm 1.65\text{ m}$), boosted when lateral cut-in kinematics are active ($|x_i| \le W_{\text{ego}} + 1.0\text{ m}$ and $x_i v_{x,i} < -0.35$).
* **Velocity ($V_i$) & Class Severity ($C_i$):** Normalized closing speed and proximity-weighted vulnerability multiplier.

### B. Pairwise Interaction ($R_i^{\text{context}}$) & Avoidance-Space Risk ($ASR_i$)
For all neighboring hazards $j \ne i$ within $10\text{ m}$, pairwise interaction combines spatial proximity ($S_{ij}$), converging motion conflict ($X_{ij}$), and lateral escape blockage ($E_{ij}$):
$$I_{ij} = 0.45 S_{ij} + 0.30 X_{ij} + 0.25 E_{ij}, \qquad R_i^{\text{context}} = R_i + 0.20 (1 - R_i) \bar{I}_i$$

Lateral footprints of all hazards within $|z_j - z_i| \le 4.5\text{ m}$ are projected onto the avoidance envelope $[-W_{\text{avail}}/2, +W_{\text{avail}}/2]$ and merged into disjoint intervals to compute safe remaining width $A_{\text{safe},i}$:
$$ASR_i = 1 - \frac{A_{\text{safe},i}}{A_{\text{avail}} + \epsilon}, \qquad R_i^{\text{final}} = \text{clip}\left(R_i^{\text{context}} + 0.15 (1 - R_i^{\text{context}}) ASR_i, 0, 1\right)$$

### C. Temporal Arbitration Rules (Algorithm 1) & Warning Tiers
1. **Critical Override:** Immediately selects candidate $h_{\text{cand}}$ if $TTC_{\text{cand}} < 1.8\text{ s}$ or ($z_{\text{cand}} \le 5.2\text{ m}$ and $R_{\text{cand}}^{\text{final}} \ge 0.85$).
2. **Risk-Margin & Persistence Rule:** Otherwise switches from $h_{\text{prev}}$ to $h_{\text{cand}}$ only when $R_{\text{cand}}^{\text{final}} > R_{\text{prev}}^{\text{final}} + 0.06$ and sliding-window persistence $P_{\text{cand}} = N_{\text{obs}} / N_{\text{win}} > 0.35$.
3. **Warning Classification (Table I):**
   * $R_{\text{final}} < 0.35$: **Low** (`NO WARNING`)
   * $0.35 \le R_{\text{final}} < 0.65$: **Caution** (`CAUTION: <CLASS> <DIR>`)
   * $0.65 \le R_{\text{final}} < 0.85$: **High** (`HAZARD AHEAD: <CLASS> <DIR>`)
   * $R_{\text{final}} \ge 0.85$: **Critical** (`IMMEDIATE WARNING: <CLASS> <DIR>`)

---

## 4. Binary Streaming & Benchmark Telemetry Protocol

* **Video Stream Framing (`/ws/live/{job_id}`):** `[4-byte big-endian uint32 meta_len][UTF-8 JSON telemetry][raw JPEG bytes]`, flow-controlled via BDP-scaled client `"a"` ACKs.
* **Live Camera Framing (`/ws/camera/{mode}/{session_id}`):** Client uploads `[2-byte uint16 geom_gen][2-byte uint16 seq][raw JPEG bytes]` into a server `maxsize=1` drop queue; server returns compact normalized boxes (`nx1, ny1, nx2, ny2`) matched against `geom_gen` so resizes and rotations never misalign overlays.
* **CSV Benchmark Export (`/export_benchmark_csv`):** Logs per-frame CHAM lead selections alongside Naive Closest-Distance and Min-TTC baselines, cumulative switch counts, switch rate per 100 frames, suppressed out-of-corridor false alarms, and critical hazards missed by closest-distance selection.
