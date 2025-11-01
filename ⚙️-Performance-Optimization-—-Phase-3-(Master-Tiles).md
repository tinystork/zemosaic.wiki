
<img width="714" height="227" alt="image" src="https://github.com/user-attachments/assets/8263c30e-5970-42b2-92a9-65aeeb988449" />


## 🧠 Overview

**Phase 3** in ZeMosaic handles the alignment and stacking of raw frames *within each group* (e.g., each Seestar stack).  
It’s the most resource-intensive stage, mixing heavy CPU math, large memory buffers, and fast disk I/O.

Three parameters control its behavior:

| Parameter | Main purpose |
|------------|----------------|
| **Processing Threads** | Number of CPU threads used for task distribution |
| **Winsor worker limit** | Maximum number of parallel subprocesses |
| **Winsor frames per pass** | Number of frames processed per batch in the Winsorized Sigma Clip algorithm |

---

## ⚙️ Parameter Details

### 🧩 Processing Threads
- `0` = automatic (ZeMosaic uses about 50–75 % of available CPU cores).  
- You can set it manually (e.g. 6–8 on a 12-thread CPU) to keep the GUI and OS responsive during large mosaics.

---

### 🧩 Winsor worker limit
Maximum number of subprocesses that run concurrently during Phase 3.  
Each *worker* stacks one image group.

- **1–2** → low memory footprint but slower  
- **6–14** → optimal on multi-core CPUs (default = 14)  
- **> 14** → only useful on 64 GB RAM systems with fast NVMe storage

💡 **Approximate memory usage**  
> ≈ 25 MB × `frames_per_pass` × number of workers  
> (for Seestar S50 RGB 1920 × 1080 float32 frames)

---

### 🧩 Winsor frames per pass
Defines how many frames are processed together in each Winsorized Sigma Clip batch.  
Each pass computes robust statistics and accumulates a weighted mean.  
The **final stacked image is identical** regardless of the batch size.

| Frames / pass | RAM / worker | Speed | Quality | Recommended use |
|---------------:|--------------:|--------:|----------:|----------------:|
| 256 | ≈ 12 GB | ++ | ✅ | Workstations ≥ 64 GB |
| 100 | ≈ 4.7 GB | = | ✅ | Balanced default |
| **64 ⭐** | ≈ 3 GB | = | ✅ | Ideal for 32–64 GB RAM |
| 32 | ≈ 1.5 GB | – | ✅ | RAM-friendly |
| **10 ⭐** | ≈ 0.5 GB | –– | ✅ | Ultra-stable, laptop-friendly |

➡️ Stack quality is **identical** for all values; only performance and memory footprint change.  
➡️ Smaller batches = lower RAM usage = more workers = better CPU utilization.

---

## 🚀 Recommended Profiles

| System Configuration | Threads | Winsor limit | Frames / pass | Notes |
|-----------------------|----------:|--------------:|----------------:|-------|
| 💻 Laptop 32 GB / NVMe SSD | 0 (auto) | 12–14 | **10–32** | Best balance of stability + parallelism |
| 🖥️ Desktop 64 GB / NVMe | 0 | 14 | 64 | Very good global balance |
| 🧠 Workstation 128 GB / GPU | 0 | 16 | 100–256 | Maximum throughput |
| 🪶 Mini-PC 16 GB | 0 | 8–10 | 8–16 | Limited RAM but stable |

---

## 📊 Reading the Logs

ZeMosaic automatically adjusts the number of workers according to available memory.  
Typical log lines look like this:
RAM_CAP: Phase 3 workers 4 -> 1 (frames/pass=100, per-job~4746.1MB)
WORKERS_PHASE3: Using 1 worker(s). (Base: 12, Ratio 50%, Groups: 63)

**Interpretation**
- The engine planned 4 workers (50 % of 12 threads).  
- Each job used ≈ 4.7 GB → only 1 worker fit in the remaining 8 GB RAM.  
- To unlock more parallelism, lower `frames_per_pass`.

✅ Solution: set `Winsor frames per pass` to **64**, **32**, or **10** → 2–3 workers instead of one.

---

## 🧮 Memory Examples — Seestar S50 (1920 × 1080 RGB float32)

| Frames / pass | Approx. RAM / worker | Concurrent workers on 32 GB RAM |
|---------------:|----------------------:|--------------------------------:|
| 256 | 12 GB | 1 |
| 100 | 4.7 GB | 1 |
| 64 | 3 GB | 2 |
| 32 | 1.5 GB | 3 |
| 10 | 0.5 GB | 4–5 |

---

## ⚙️ Practical Tips

- **Prefer** several smaller stable passes over one giant batch.  
- Keep the *memmap folder* on a **local NVMe SSD**, never on USB storage.  
- On **Windows**, Phase 3 is intentionally capped at 4 workers (max) to prevent I/O contention.  
- Watch for log entries like `IO_ADAPT`, `RAM_CAP`, or `WORKERS_PHASE3` to understand bottlenecks.  
- Always benchmark with a short run (≈ 10 min) to fine-tune.

---

## 📘 Recommended Settings for Tinystork (32 GB RAM, RTX 3070 Laptop)

| Parameter | Recommended Value | Reason |
|------------|------------------:|--------|
| Processing Threads | 0 (auto) | Balanced CPU / GUI |
| Winsor worker limit | 14 | Full CPU utilization |
| Winsor frames per pass | **10 – 32** | Best compromise for 32 GB RAM |
| Max raw per master tile | 0 | Auto-cap enabled |
| Memmap folder | Local NVMe SSD | Fast I/O |
| Delete \*.dat after run | ✅ | Automatic cleanup |

> 🧠 *“More passes, same result — but fewer crashes !”*

---

© 2025 Tinystork & J.A.R.V.I.S. — *Grand Masters of Code Chiseling* 🪓✨

