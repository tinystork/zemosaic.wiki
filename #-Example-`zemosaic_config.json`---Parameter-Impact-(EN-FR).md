## 🇬🇧 English

## 1) Config priority (effective order)

For ZeMosaic runtime values, the practical order is:

1. `DEFAULT_CONFIG` in `zemosaic_config.py` (base),
2. `zemosaic_config.json` (persistent overrides),
3. environment overrides for selected keys (`ZEM_ALTALPHA_*`),
4. final normalization/sync in code (GPU aliases, path aliases, Qt backend lock, etc.).

Short version: **Env > JSON > Python defaults**.

---

## 2) Example JSON (based on your current config, production-oriented)

> Change paths first: `input_dir`, `output_dir`, and ASTAP paths.

```json
{
  "input_dir": "/home/tinystork/zemosaic/zemosaic/example/lights",
  "output_dir": "/media/tinystork/WDelements/mosaic/test/resume test",

  "resume": "auto",
  "cache_retention": "run_end",
  "use_existing_master_tiles": false,

  "num_processing_workers": 0,
  "grid_workers": 0,
  "assembly_process_workers": 0,
  "parallel_autotune_enabled": true,
  "chunk_profile_mode": "safe_dynamic_plus",
  "parallel_target_cpu_load": 0.94,
  "parallel_target_ram_fraction": 0.85,
  "parallel_gpu_vram_fraction": 0.75,
  "parallel_max_cpu_workers": 0,

  "phase3_ram_high_pct": 82.0,
  "phase3_ram_critical_pct": 88.0,
  "phase3_chunk_scale_high": 0.7,
  "phase3_chunk_scale_critical": 0.5,

  "winsor_worker_limit": 0,
  "winsor_max_frames_per_pass": 0,
  "winsor_auto_fallback_on_memory_error": true,
  "winsor_min_frames_per_pass": 4,
  "winsor_memmap_fallback": "auto",
  "winsor_split_strategy": "sequential",

  "use_gpu_phase5": true,
  "stack_use_gpu": true,
  "use_gpu_stack": true,
  "use_gpu_grid": true,
  "gpu_id_phase5": 0,
  "gpu_selector": "NVIDIA GeForce MX150",
  "gpu_hybrid_vram_guard": true,
  "phase5_chunk_auto": true,
  "phase5_chunk_mb": 128,

  "stacking_normalize_method": "linear_fit",
  "stacking_weighting_method": "noise_variance",
  "stacking_rejection_algorithm": "winsorized_sigma_clip",
  "stacking_kappa_low": 3.0,
  "stacking_kappa_high": 3.0,
  "stacking_winsor_limits": "0.05,0.05",
  "stacking_final_combine_method": "mean",

  "intertile_photometric_match": true,
  "use_auto_intertile": true,
  "intertile_preview_size": 512,
  "intertile_overlap_min": 0.05,
  "intertile_gain_clip": [0.9, 1.1],
  "intertile_offset_clip": [-2000.0, 2000.0],
  "intertile_pair_gain_clip": [0.5, 2.0],
  "intertile_pair_offset_abs_max": 5000.0,
  "intertile_max_irls_iters": 3,
  "intertile_underconstrained_guard_enabled": true,
  "intertile_underconstrained_force_mode": "offset_only",
  "intertile_underconstrained_max_pairs": 1,
  "intertile_underconstrained_max_active_tiles": 2,

  "final_assembly_method": "incremental",
  "phase5_alpha_soft_weights": true,
  "phase5_alpha_weight_floor": 0.02,

  "patchwork_suppressor_enabled": true,
  "patchwork_suppressor_strength": "strong",
  "patchwork_suppressor_sigma_px": 64.0,
  "patchwork_suppressor_seam_band_px": 320,
  "patchwork_suppressor_max_delta": 0.3,
  "patchwork_suppressor_only_near_seams": true,
  "patchwork_suppressor_protect_stars": false,

  "export_aesthetic_fits": true,
  "scientific_fits_suffix": "_science",
  "aesthetic_fits_suffix": "_aesthetic",
  "aesthetic_fits_use_patchwork": true,
  "aesthetic_hole_fill_enabled": true,
  "aesthetic_hole_fill_max_radius_px": 128,
  "aesthetic_hole_fill_blend": 0.85,
  "aesthetic_hole_fill_only_near_seams": true,
  "aesthetic_hole_fill_protect_stars_details": true,
  "aesthetic_profile_preset": "strong",

  "global_wcs_orientation": "north_up",
  "global_wcs_pixelscale_mode": "median",
  "global_wcs_padding_percent": 2.0,
  "global_wcs_autocrop_enabled": true,
  "global_wcs_autocrop_margin_px": 128,

  "astap_executable_path": "/usr/local/bin/astap",
  "astap_data_directory_path": "/usr/local/bin",
  "astap_default_search_radius": 3.0,
  "astap_default_downsample": 2,
  "astap_default_sensitivity": 100,
  "astap_max_instances": 1,

  "enable_early_filter": true,
  "enable_resource_telemetry": false,
  "logging_level": "DEBUG"
}
```

---

## 3) Parameter influence by block

- **Resume block** (`resume`, `cache_retention`): higher resilience after stop/crash, lower recompute risk.
- **Parallel/chunk block**: biggest speed vs safety lever. `safe_dynamic_plus` is faster but can raise RAM peaks.
- **Winsor memory block**: protects large stacks from OOM by pass splitting and fallback.
- **GPU block**: can speed Phase 3/5, but VRAM guard prevents unsafe spikes.
- **Stacking block**: controls photometric behavior and rejection aggressiveness.
- **Intertile block**: seam consistency between master tiles. Underconstrained guard avoids unstable solves on sparse overlap.
- **Phase 5 + patchwork**: reduces low-frequency patch imprint and seam visibility.
- **Aesthetic block**: dual output with stronger visual cleanup, while preserving scientific branch.
- **WCS block**: geometry, orientation, crop margins, final framing behavior.
- **ASTAP block**: solve reliability and speed depend heavily on valid executable/data paths.
- **Telemetry/logging**: useful for diagnostics, adds minor overhead when enabled.

---

## 🇫🇷 Français

## 1) Priorité de config (ordre effectif)

Ordre pratique des valeurs en runtime:

1. `DEFAULT_CONFIG` dans `zemosaic_config.py` (base),
2. `zemosaic_config.json` (overrides persistants),
3. overrides environnement pour certaines clés (`ZEM_ALTALPHA_*`),
4. normalisation finale côté code (alias GPU, alias chemins, backend Qt, etc.).

Version courte: **Env > JSON > défauts Python**.

---

## 2) JSON d’exemple (basé sur ta config actuelle, orienté prod)

> À modifier en premier: `input_dir`, `output_dir`, chemins ASTAP.

(Le bloc JSON ci-dessus est déjà prêt à copier.)

---

## 3) Influence des paramètres par bloc

- **Bloc resume** (`resume`, `cache_retention`): meilleure reprise après interruption, moins de recalcul inutile.
- **Bloc parallèle/chunk**: levier principal perf vs stabilité mémoire. `safe_dynamic_plus` accélère mais peut monter la RAM.
- **Bloc Winsor mémoire**: réduit le risque OOM sur gros stacks via passes/fallback.
- **Bloc GPU**: accélération possible Phase 3/5, avec garde-fou VRAM.
- **Bloc stacking**: impact direct sur normalisation, pondération, rejet des outliers.
- **Bloc intertile**: cohérence photométrique entre tuiles et réduction des coutures.
- **Bloc Phase 5 + patchwork**: atténue les artefacts basse fréquence et les seams.
- **Bloc esthétique**: sortie duale (science + esthétique) avec traitement visuel renforcé.
- **Bloc WCS**: orientation, cadrage, autocrop, géométrie finale.
- **Bloc ASTAP**: fiabilité de résolution très dépendante des chemins valides.
- **Bloc télémétrie/logs**: utile debug, léger coût perf quand activé.

---
