ZeMosaic uses the GPU **only in Phase 5** (`Reproject & Coadd`), where it relies on **CuPy** for resampling, blending and photometric equalization.  
All earlier phases (alignment, stacking, cropping, normalization) remain **CPU-based** for accuracy and compatibility.

### 🧩 1. When the GPU is active

The GPU kernels are triggered once you see this in the log:
[INFO] Phase 5: Final assembly via Reproject & Coadd
[INFO] Using GPU backend (CuPy) for reproject_and_coadd_impl
Before that, the workload is purely CPU-driven.

---

### 🧩 2. Why GPU usage often looks low

| Cause | Description |
|-------|--------------|
| **Small workloads** | Each master tile is typically ~1500×1000 px — far too small to saturate thousands of CUDA cores. |
| **I/O pauses** | Between each kernel, ZeMosaic loads FITS tiles from disk. Even on fast SSDs, those reads interrupt GPU flow. |
| **CPU↔GPU transfers** | Arrays constantly move between NumPy (CPU) and CuPy (GPU), creating PCIe latency gaps. |
| **Memory safety fallback** | If free VRAM < 75 % of required, ZeMosaic automatically falls back to the CPU path for that step. |
| **Windows scheduling** | Windows’ GPU scheduler favors short bursts rather than continuous 100 % compute usage. |

As a result, typical GPU load is:
- 10–30 % during standard mosaics  
- up to 40–70 % during large multi-tile two-pass assemblies  

This is **expected behavior** and not a malfunction.

---

### 🧩 3. Disk speed impact

Disk throughput matters mainly for *latency*, not bandwidth.  
If tiles or the memmap folder are on a **USB drive**, the GPU will wait for files.  
Always keep your memmap and temporary folders on a **local NVMe SSD**.

> **Good practice:**  
> - `Memmap Folder` → set to a local path like `C:\Astro\_temp_memmap`  
> - Avoid `F:` or any removable media.

---

### 🧩 4. How to maximize GPU efficiency

1. ✅ **Use a fast local NVMe SSD** for temp and memmap folders.  
2. ✅ **Enable “Use NVIDIA GPU for Phase 5”** in the GUI.  
3. ✅ **Enable “Two-pass coverage renormalization”** → triggers two consecutive GPU kernels.  
4. ✅ **Ensure VRAM ≥ 6 GB free** (no Chrome tabs, no other GPU tasks).  
5. ⚙️ **Large mosaics benefit more** — GPU load scales with total pixels processed.  
6. ⚙️ (Advanced) Merge several tiles per GPU batch for denser kernels if modifying `gpu_reproject_and_coadd_impl`.

---

### 🧩 5. Typical performance ratios (RTX 3070 Laptop example)

| Phase | Backend | Typical Load | Notes |
|-------|----------|--------------|-------|
| 1–3 | CPU (NumPy) | 25–45 % | Alignment + stacking |
| 4 | CPU | 10–20 % | Grid & metadata |
| **5** | GPU (CuPy) | 10–40 % | Reproject & Coadd |
| **5 (two-pass)** | GPU (CuPy) | 40–70 % | High load, large mosaics |
| I/O (SSD NVMe) | — | 5–10 % | Not a bottleneck |

---

### 🧩 6. Quick diagnostic checklist

| Symptom | Possible cause | Fix |
|----------|----------------|-----|
| GPU load < 5 % | Small mosaic or CPU fallback | Check log for `GPU_AVAILABLE=True, use_gpu=False` |
| GPU idle after Phase 3 | Normal | GPU only used in Phase 5 |
| High CPU, low GPU | Stacking (CPU-bound) | Normal behavior |
| VRAM nearly full, then GPU idle | CuPy fallback to CPU | Close apps, relaunch mosaic |
| Disk LED constantly on | Slow I/O | Move memmap to NVMe SSD |

---

> 💡 *Key takeaway:* ZeMosaic is designed for **hybrid compute** — CPU for precision math, GPU for large-scale reprojection.  
> Low GPU percentage does **not** mean underuse; it means balanced throughput between CPU, GPU, and I/O.

---

        ┌─────────────────────────── PHASE 1–3 ───────────────────────────┐
        │                                                                 │
        │     RAW FITS ──► [Disk I/O] ──► CPU (NumPy) ──► Master Tiles     │
        │                          ▲             │                         │
        │                          │             └─ post-stack ops (RGB eq,│
        │                          │                center-out norm, crop) │
        └──────────────────────────────────────────────────────────────────┘

                         ▼                              │
                         │                              ▼

        ┌─────────────────────────── PHASE 4 ──────────────────────────────┐
        │                     CPU (grid computation, WCS)                  │
        └──────────────────────────────────────────────────────────────────┘

                         ▼
                         │   (load tiles, weights, metadata)
                         ▼

        ┌─────────────────────────── PHASE 5 ──────────────────────────────┐
        │     [Disk I/O] ──► CPU (prep) ──► GPU (CuPy): Reproject & Coadd  │
        │                            ▲                 │                   │
        │                            │                 └─ blends, equalize │
        │        fallback if VRAM low│                                     │
        └────────────────────────────┴──────────────────────────────────────┘

                         ▼
                    Final Mosaic

flowchart TB
  subgraph P1_3[Phase 1–3: Alignment & Stacking]
    RAW[RAW FITS] --> IO1[Disk I/O]
    IO1 --> CPU1[CPU (NumPy)\nstacking/align]
    CPU1 --> OPS[RGB equalize,\ncenter-out norm,\ncropping]
    CPU1 --> MT[Master Tiles]
  end

  subgraph P4[Phase 4: Grid & Metadata]
    CPU4[CPU: grid/WCS]
  end

  subgraph P5[Phase 5: Final Assembly]
    IO2[Disk I/O] --> PREP[CPU prep]
    PREP -->|CuPy| GPU[GPU: Reproject & Coadd]
    GPU --> BLEND[Blend & Photometric Match]
    PREP -->|VRAM low| FALLBACK[CPU fallback]
  end

  MT --> CPU4 --> IO2
  BLEND --> MOSAIC[Final Mosaic]
