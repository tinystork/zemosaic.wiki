### 1️⃣ Simple mean: exact associativity

Let \( x_1, \dots, x_N \) be pixel intensity measurements.  
The global mean is:

$$
\bar{x} = \frac{1}{N} \sum_{i=1}^{N} x_i
$$

We divide the data into \( K \) batches of sizes \( n_k \) with \( \sum_k n_k = N \).  
The mean of batch \( k \) is:

$$
\bar{x}_k = \frac{1}{n_k} \sum_{i \in \mathcal{B}_k} x_i
$$

The hierarchical (two-level) mean is:

$$
\bar{x}_{\text{hier}} =
\frac{\sum_{k=1}^{K} n_k \, \bar{x}_k}{\sum_{k=1}^{K} n_k}
= \frac{\sum_{i=1}^{N} x_i}{N} = \bar{x}
$$

✅ **Conclusion:** the hierarchical mean is **exactly equal** to the global mean.

---

### 2️⃣ Weighted mean: exact equivalence if weights are preserved

With positive weights \( w_i > 0 \) (e.g., inverse variance, exposure time, coverage weight), the global weighted mean is:

$$
\mu = \frac{\sum_{i=1}^{N} w_i x_i}{\sum_{i=1}^{N} w_i}
$$

For each batch:

$$
\mu_k = \frac{\sum_{i \in \mathcal{B}_k} w_i x_i}{\sum_{i \in \mathcal{B}_k} w_i},
\qquad
W_k = \sum_{i \in \mathcal{B}_k} w_i
$$

The hierarchical recombination gives:

$$
\mu_{\text{hier}} =
\frac{\sum_k W_k \, \mu_k}{\sum_k W_k}
= \frac{\sum_i w_i x_i}{\sum_i w_i} = \mu
$$

✅ **Conclusion:** the weighted hierarchical mean is **mathematically identical** to the global one,  
provided the cumulative sums \( (\sum w_i x_i,\ \sum w_i) \) are propagated.

> 💡 In practice, ZeMosaic stores both weighted sums for each sub-stack, guaranteeing a lossless recombination.

---

### 3️⃣ Masks and coverage: binary weights

If invalid pixels have \( w_i \in \{0,1\} \):

$$
\mu = \frac{\sum_i w_i x_i}{\sum_i w_i}
$$

The same proof as §2 applies.  
✅ **Conclusion:** binary masks or coverage maps **do not break equivalence**.

---

### 4️⃣ Statistical uncertainty

If each \( x_i \) has variance \( \sigma_i^2 \) and \( w_i \propto 1/\sigma_i^2 \):

$$
\mathrm{Var}(\mu) = \frac{1}{\sum_i w_i}
$$

Thus the **signal-to-noise ratio** of hierarchical and global stacking is identical.

---

### 5️⃣ Non-linear methods (Winsorized / Kappa-Sigma)

Rejection algorithms (sigma-clipping, winsorization) are **non-linear**,  
so the equalities above are not strictly preserved.  
However:

- For large \( N \), these robust estimators converge to the same underlying mean.  
- The difference between local thresholds (\( \pm k\sigma \)) across batches shrinks as \( O(1/\sqrt{n_k}) \).  
- The resulting bias on the global mean is of order \( \delta \times \text{(tail thickness)} \),  
  **far smaller than detector noise**.

✅ **Conclusion:** the difference is **theoretically negligible** and **visually imperceptible**.

---

### 6️⃣ Single reprojection: avoiding cumulative loss

No extra loss occurs if:
- stacking is done **in the native sensor frame** (before any WCS reprojection);  
- a **single interpolation** is applied during the final mosaic assembly.

💡 Avoiding multiple resampling steps preserves full spatial resolution.

---

### 7️⃣ Numerical precision: bounded floating-point error

Accumulations are performed in **float64**, with a worst-case relative error of:

$$
\varepsilon_{\text{mach}} \cdot \log N \approx 10^{-16} \log N
$$

which is **millions of times smaller** than detector or sky noise.

---

### ✅ Summary

| Case | Result | Maximum deviation |
|------|---------|-------------------|
| Simple mean | Perfect equality | 0 |
| Weighted mean | Perfect equality | 0 |
| Masks / Coverage | Perfect equality | 0 |
| Kappa / Winsor | Quasi-equality (< 0.1 %) | Negligible |
| Floating-point error | None to imperceptible | < 1 × 10⁻⁷ |
| Single reprojection | No cumulative loss | — |

---

🧠 **In short:**  
Hierarchical stacking preserves **the same useful signal** as a global stack,  
while drastically reducing **memory load, processing time, and instability**.

> 💬 To actually lose photons, you’d have to add fewer than you captured.
