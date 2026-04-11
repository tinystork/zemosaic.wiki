## 🇬🇧 English

### Paths and I/O
- `input_dir` / `input_folder`: input frames directory (aliases kept in sync)
- `output_dir` / `output_folder`: output directory (aliases kept in sync)
- `use_existing_master_tiles`: reuse existing master tiles if available
- `resume`: resume policy (`off` | `auto` | `force`)
- `cache_retention`: Phase 1 cache policy (`run_end` | `per_tile` | `keep`)

### Compute and workers
- `num_processing_workers`: global worker count (`-1` = auto)
- `grid_workers`: grid build workers (`0` = auto)
- `assembly_process_workers`: final assembly workers (`0` = auto)
- `parallel_autotune_enabled`: adaptive parallel tuning
- `chunk_profile_mode`: chunk profile (`baseline` | `safe_dynamic` | `safe_dynamic_plus` | `aggressive`)

### GPU
- `use_gpu_phase5`: main GPU toggle
- `stack_use_gpu` / `use_gpu_stack`: legacy aliases (synchronized)
- `use_gpu_grid`: GPU for grid-related operations
- `gpu_id_phase5`: selected GPU index
- `gpu_selector`: optional GPU selector string
- `gpu_hybrid_vram_guard`: VRAM safety guard
- `phase5_chunk_auto`, `phase5_chunk_mb`: Phase 5 chunking behavior

### Stacking core
- `stacking_normalize_method`: normalization mode (example: `linear_fit`)
- `stacking_weighting_method`: frame weighting mode
- `stacking_rejection_algorithm`: rejection algorithm (example: winsorized sigma clip)
- `stacking_kappa_low`, `stacking_kappa_high`: rejection thresholds
- `stacking_winsor_limits`: winsor clip limits
- `stacking_final_combine_method`: final combine mode

### Memory safety / large stacks
- `winsor_max_frames_per_pass`: pass size cap (`0` = auto)
- `winsor_worker_limit`: worker cap for winsor path
- `winsor_auto_fallback_on_memory_error`: fallback on memory pressure
- `winsor_min_frames_per_pass`: minimum pass size
- `max_raw_per_master_tile`: optional hard cap per master tile
- `auto_limit_frames_per_master_tile`: auto cap logic

### Intertile photometric harmonization
- `intertile_photometric_match`: enable intertile matching
- `intertile_preview_size`, `intertile_overlap_min`: pair sampling controls
- `intertile_gain_clip`, `intertile_offset_clip`: solution clamps
- `intertile_pair_gain_clip`, `intertile_pair_offset_abs_max`: per-pair guards
- `intertile_underconstrained_guard_enabled`: sparse graph protection
- `intertile_underconstrained_force_mode`: fallback mode (`offset_only` / `disable_photometric`)

### Final assembly / mosaic
- `final_assembly_method`: assembly method (`reproject_coadd` / `incremental`)
- `global_wcs_*`: global WCS geometry, orientation, padding, autocrop
- `global_coadd_method`, `global_coadd_k`: global coadd strategy

### Visual seam/patch suppression and aesthetic branch
- `patchwork_suppressor_enabled`: low-frequency tile imprint suppression
- `patchwork_suppressor_strength`: `low` | `normal` | `strong`
- `phase5_alpha_soft_weights`, `phase5_alpha_weight_floor`: soft alpha blending
- `export_aesthetic_fits`: dual-output workflow switch
- `scientific_fits_suffix`, `aesthetic_fits_suffix`: output naming
- `aesthetic_hole_fill_enabled`: seam/hole completion for aesthetic output
- `aesthetic_hole_fill_max_radius_px`, `aesthetic_hole_fill_blend`: fill strength/extent
- `aesthetic_profile_preset`: quick profile (`balanced` / `strong`)

### Quality gates and cropping
- `apply_master_tile_crop`, `master_tile_crop_percent`: master tile geometric crop
- `quality_crop_*`: quality-driven crop controls
- `quality_gate_*`: reject/warn poor master tile quality
- `existing_master_tiles_quality_gate_*`: pre-check for existing masters
- `stack_stat_min_*`: drop statistically dead aligned frames

### Alt-Az cleanup
- `altaz_cleanup_enabled`: Alt-Az cleanup switch
- `altaz_margin_percent`, `altaz_decay`: cleanup shaping
- `altaz_nanize`, `altaz_nanize_threshold`: invalidation behavior
- `altaz_unknown_policy`: handling of unknown EQ mode
- `altaz_strict_overlap_crop_*`: strict overlap crop on Alt-Az masters
- `altaz_export_alpha_fits`, `altaz_export_alpha_sidecar`: alpha export

### Solver / ASTAP
- `solver_method`: solver backend
- `astap_executable_path`, `astap_data_directory_path`: ASTAP paths
- `astap_default_search_radius`, `astap_default_downsample`, `astap_default_sensitivity`
- `astap_max_instances`: ASTAP concurrency

### Output/export
- `save_final_as_uint16`: uint16 export mode
- `legacy_rgb_cube`: legacy cube format compatibility
- `save_display_fits`: save display-oriented FITS
- `preview_png_*`: PNG preview stretch and size controls

### Telemetry and temp artifacts
- `enable_resource_telemetry`, `resource_telemetry_*`: runtime resource logging
- `coadd_use_memmap`, `coadd_memmap_dir`, `coadd_cleanup_memmap`: memmap behavior
- `cleanup_temp_artifacts`: temporary cleanup policy

---

## 🇫🇷 Français

### Chemins et I/O
- `input_dir` / `input_folder`: dossier des brutes (alias synchronisés)
- `output_dir` / `output_folder`: dossier de sortie (alias synchronisés)
- `use_existing_master_tiles`: réutilisation des master tiles existantes
- `resume`: politique de reprise (`off` | `auto` | `force`)
- `cache_retention`: politique cache Phase 1 (`run_end` | `per_tile` | `keep`)

### Calcul et workers
- `num_processing_workers`: workers globaux (`-1` = auto)
- `grid_workers`: workers de grille (`0` = auto)
- `assembly_process_workers`: workers assemblage final (`0` = auto)
- `parallel_autotune_enabled`: autotuning parallèle
- `chunk_profile_mode`: profil de chunk (`baseline` | `safe_dynamic` | `safe_dynamic_plus` | `aggressive`)

### GPU
- `use_gpu_phase5`: toggle GPU principal
- `stack_use_gpu` / `use_gpu_stack`: alias legacy (synchronisés)
- `use_gpu_grid`: GPU pour opérations grille
- `gpu_id_phase5`: index GPU
- `gpu_selector`: sélecteur optionnel
- `gpu_hybrid_vram_guard`: garde-fou VRAM
- `phase5_chunk_auto`, `phase5_chunk_mb`: chunking phase 5

### Noyau de stacking
- `stacking_normalize_method`: méthode de normalisation (ex: `linear_fit`)
- `stacking_weighting_method`: méthode de pondération
- `stacking_rejection_algorithm`: algo de rejet (ex: winsorized sigma clip)
- `stacking_kappa_low`, `stacking_kappa_high`: seuils de rejet
- `stacking_winsor_limits`: limites winsor
- `stacking_final_combine_method`: méthode de combinaison finale

### Sécurité mémoire / gros stacks
- `winsor_max_frames_per_pass`: cap par passe (`0` = auto)
- `winsor_worker_limit`: cap workers pour winsor
- `winsor_auto_fallback_on_memory_error`: fallback sur pression mémoire
- `winsor_min_frames_per_pass`: minimum de frames par passe
- `max_raw_per_master_tile`: cap dur optionnel par master tile
- `auto_limit_frames_per_master_tile`: limitation auto par tuile

### Harmonisation photométrique intertile
- `intertile_photometric_match`: active le matching intertile
- `intertile_preview_size`, `intertile_overlap_min`: contrôle des paires
- `intertile_gain_clip`, `intertile_offset_clip`: bornes de solution
- `intertile_pair_gain_clip`, `intertile_pair_offset_abs_max`: garde-fous par paire
- `intertile_underconstrained_guard_enabled`: protection graphes clairsemés
- `intertile_underconstrained_force_mode`: fallback (`offset_only` / `disable_photometric`)

### Assemblage final / mosaïque
- `final_assembly_method`: méthode d’assemblage (`reproject_coadd` / `incremental`)
- `global_wcs_*`: géométrie WCS globale, orientation, padding, autocrop
- `global_coadd_method`, `global_coadd_k`: stratégie de coadd globale

### Suppression coutures/patchwork et branche esthétique
- `patchwork_suppressor_enabled`: suppression des empreintes basse fréquence
- `patchwork_suppressor_strength`: `low` | `normal` | `strong`
- `phase5_alpha_soft_weights`, `phase5_alpha_weight_floor`: mélange alpha doux
- `export_aesthetic_fits`: active la sortie duale
- `scientific_fits_suffix`, `aesthetic_fits_suffix`: suffixes de sortie
- `aesthetic_hole_fill_enabled`: comblement trous/coutures branche esthétique
- `aesthetic_hole_fill_max_radius_px`, `aesthetic_hole_fill_blend`: portée/intensité
- `aesthetic_profile_preset`: profil rapide (`balanced` / `strong`)

### Quality gates et rognage
- `apply_master_tile_crop`, `master_tile_crop_percent`: crop géométrique master tile
- `quality_crop_*`: crop piloté qualité
- `quality_gate_*`: filtre qualité des master tiles
- `existing_master_tiles_quality_gate_*`: pré-check des masters existantes
- `stack_stat_min_*`: rejet des frames alignées statistiquement “mortes”

### Nettoyage Alt-Az
- `altaz_cleanup_enabled`: active nettoyage Alt-Az
- `altaz_margin_percent`, `altaz_decay`: forme du nettoyage
- `altaz_nanize`, `altaz_nanize_threshold`: politique de NaN
- `altaz_unknown_policy`: gestion EQ mode inconnu
- `altaz_strict_overlap_crop_*`: crop strict de recouvrement Alt-Az
- `altaz_export_alpha_fits`, `altaz_export_alpha_sidecar`: export alpha

### Solveur / ASTAP
- `solver_method`: backend solveur
- `astap_executable_path`, `astap_data_directory_path`: chemins ASTAP
- `astap_default_search_radius`, `astap_default_downsample`, `astap_default_sensitivity`
- `astap_max_instances`: concurrence ASTAP

### Export/sorties
- `save_final_as_uint16`: export uint16
- `legacy_rgb_cube`: compatibilité format legacy
- `save_display_fits`: sauvegarde FITS orienté affichage
- `preview_png_*`: réglages de stretch et taille preview PNG

### Télémétrie et artefacts temporaires
- `enable_resource_telemetry`, `resource_telemetry_*`: logs ressources runtime
- `coadd_use_memmap`, `coadd_memmap_dir`, `coadd_cleanup_memmap`: memmap
- `cleanup_temp_artifacts`: nettoyage temporaire

---
