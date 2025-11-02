When building a large mosaic, each tile may have slight differences in brightness, background level, or atmospheric transparency.  
These variations often result in **visible seams** once the mosaic is assembled.  
ZeMosaic includes several mechanisms to harmonize brightness and color between tiles before the final composition.

---

## 🔹 Inter-tile Photometric Match

This enables **brightness and background correction between tiles**.  
ZeMosaic compares overlapping regions between images to compute, for each tile, a **gain (multiplicative)** and an **offset (additive)** to harmonize their photometric level.

| Parameter | Description | Recommended Value |
|------------|--------------|-------------------|
| **Preview grid size (px)** | Size (in pixels) of the reduced preview used to measure background differences between tiles. A larger size improves stability but increases computation time. | 512 (range 256–1024) |
| **Minimum overlap fraction** | Minimum fraction of overlap between two tiles for them to be included. | 0.05 |
| **Sky percentile range** | Statistical range used to estimate the sky background value (stars and nebulosity are ignored). | 30.0 – 70.0 |
| **Robust clip sigma** | Sigma threshold used to reject outlier values. Lower values mean stricter clipping. | 2.5 |

> 💡 **Tip:**  
> If your mosaic contains extended nebulous regions, increase the preview size (e.g., 768 or 1024 px) for more reliable background measurements.

---

## 🔸 Auto-tune Inter-tile Parameters

When enabled ✅, ZeMosaic **automatically adjusts** the parameters above (overlap fraction, percentiles, sigma, etc.) depending on the total number of tiles and measured photometric dispersion.

- Recommended **for more than 20 tiles**  
- Optimizes stability and accuracy dynamically  
- Prevents over-correction in areas with limited overlap

> 🧠 **In short:**  
> Let ZeMosaic choose the best balance automatically — you don’t need to fine-tune anything manually for typical projects.

---

## 🔹 Two-pass Coverage-based Renormalization

This option improves photometric consistency after the initial inter-tile matching.  
It uses the **coverage map** to smooth residual differences between tiles.

| Parameter | Description | Recommended Value |
|------------|--------------|-------------------|
| **Coverage blur σ (px)** | Gaussian blur radius (in pixels) applied to the coverage map. Larger values produce smoother transitions. | 50 (range 30–100 depending on mosaic density) |
| **Per-tile gain clamp [min, max]** | Limits how much each tile’s gain can vary, avoiding excessive amplification. | 0.85 → 1.18 |

> 🧩 The two-pass renormalization produces **seamless transitions** by weighting each tile’s contribution according to its effective overlap.  
> It’s particularly useful when background gradients or uneven illumination are present.

> ⚠️ **Note:**  
> Keep this option enabled in most cases.  
> You can disable it to save time when all frames are captured under identical conditions (same night, stable sky).

---

## 🔹 Center-out Normalization (Phase 3)

This independent stage runs before the final mosaic assembly.  
ZeMosaic selects a **central reference tile** (closest to the mosaic’s geometric center) and progressively normalizes all other tiles outward from it.

| Parameter | Description | Recommended Value |
|------------|--------------|-------------------|
| **Preview size for overlaps (px)** | Size of the reduced preview used to compare each tile with the reference. | 256 |
| **Minimum overlap fraction** | Minimum fraction of overlap required for comparison. | 0.03 |
| **Sky percentile range** | Range of sky values used for brightness comparison. | 25.0 – 60.0 |
| **Robust clip sigma** | Rejects extreme values before computing gain and offset. | 2.5 |

> 💬 **Concept:**  
> ZeMosaic aligns tiles progressively from the center outward, ensuring a smooth and natural background evolution across the entire mosaic.  
> This greatly reduces brightness jumps on large-scale mosaics.

---

## 🧾 Recommended Combinations

| Mosaic type | Recommended Options |
|--------------|--------------------|
| < 10 uniform tiles | Inter-tile match ✅ |
| 10 – 30 tiles | Inter-tile + Auto-tune ✅✅ |
| > 30 tiles or variable backgrounds | Inter-tile + Auto-tune + Two-pass ✅✅✅ |
| Multi-session mosaic | All enabled (including center-out) ✅✅✅✅ |

---

> 💡 **Remember:**  
> The default settings are already well-balanced and work reliably with most cameras (Seestar S50, C11, etc.).  
> You only need to adjust these values if you’re aiming for fine-tuned transitions in complex mosaics.

---

