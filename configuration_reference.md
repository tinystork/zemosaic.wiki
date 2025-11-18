# ZeMosaic configuration reference

## English

ZeMosaic saves every GUI toggle in `zemosaic_config.json` and reuses those settings when running headless. The tables below group the JSON keys by topic, list their types and defaults, and explain when you should touch each value.

These tables merge the base keys from `zemosaic_config.DEFAULT_CONFIG` with the Qt fallback defaults and the filter GUI overrides so you see every key the Qt windows might write into the JSON file.

### Paths & folders

The basic path and WCS keys tell ZeMosaic which directories to scan and where to write the global solution.

| Key | Type / Default | Description | When to change |
| --- | --- | --- | --- |
| `input_dir` | string, `""` | Folder containing the raw FITS files that ZeMosaic will scan first. | Point it at your nightly batch or update it when the inputs move. |
| `output_dir` | string, `""` | Destination directory for master tiles, super-tiles, and the final mosaic exports. | Change per project to keep runs separate. |
| `global_wcs_output_path` | string, `"global_mosaic_wcs.fits"` | Optional path where the cumulative WCS FITS is written. | Set it only when you need the global WCS as a standalone file. |
| `global_wcs_pixelscale_mode` | string, `"median"` | Chooses how the global WCS pixel scale is computed (median vs other heuristics). | Switch to another mode only when you require a fixed scale across runs. |
| `global_wcs_padding_percent` | float, `2.0` | Extra border around the computed mosaic before cropping. | Increase when you need more sky around the edges. |
| `global_wcs_res_override` | number/null, `null` | Force a specific resolution instead of the solver-derived value. | Use only if ASTAP misestimates the pixel size. |
| `global_wcs_orientation` | string, `"north_up"` | Orientation enforced on the saved global WCS (`north_up`, etc.). | Change when the final mosaic must match another orientation. |
| `global_wcs_autocrop_enabled` | bool, `true` | Automatically crop the global WCS to the data bounds. | Disable to keep the grid locked to the initial scan area. |
| `global_wcs_autocrop_margin_px` | int, `128` | Margin added in pixels when the autocrop runs. | Raise it to preserve faint halos when cropping. |
| `astap_executable_path` | string, `""` | Full path to the ASTAP binary used for plate solving. | Set it once per machine or when ASTAP is moved. |
| `astap_data_directory_path` | string, `""` | Directory holding ASTAP index / star data files. | Update whenever you install ASTAP data elsewhere. |
| `astrometry_local_path` | string, `""` | Path to a local Astrometry.net installation (optional). | Specify it when using a self-hosted Astrometry.net service instead of the remote API. |

### GUI & language

These keys capture the GUI preferences, theme, language, and window layout that the Qt front end preserves between runs.

| Key | Type / Default | Description | When to change |
| --- | --- | --- | --- |
| `language` | string, `"en"` | Language code used for both the Qt and legacy Tk interfaces. | Switch it when you prefer a different locale. |
| `preferred_gui_backend` | string, `"tk"` | GUI backend to launch when both Tk and Qt are available. | Choose `qt` to force the preview UI after a restart. |
| `preferred_gui_backend_explicit` | bool, `false` | Keeps the backend selection even if defaults change in a new release. | Set to `true` when you want to lock the backend choice. |
| `qt_theme_mode` | string, `"system"` | Theme mode for the Qt window (`system`, `dark`, `light`). | Change it when the OS setting is not what you want. |
| `qt_main_window_geometry` | string/null, `null` | Serialized geometry of the main window. | Ignore unless you need to hardcode a position for automation. |
| `qt_filter_window_geometry` | string/null, `null` | Saved geometry for the filter dialog. | Manually edit only to pin the dialog on a specific screen. |
| `qt_main_columns_state` | string/null, `null` | Splitter state of the main tab columns. | Leave ZeMosaic to remember it unless you want to share it. |
| `qt_main_left_state` | string/null, `null` | Splitter state of the left column panels. | Same guidance as the columns state. |
| `logging_level` | string, `"INFO"` | Verbosity level used by the GUI logging panel and progress log. | Raise to `DEBUG` only when diagnosing a bug. |

### Solver & ASTAP

These keys configure which plate solver is used and how ASTAP or Astrometry.net behave when ZeMosaic attempts to solve each frame.

| Key | Type / Default | Description | When to change |
| --- | --- | --- | --- |
| `solver_method` | string, `"ansvr"` | Solver choice (`ASTAP`, `ASTROMETRY`, `ANSVR`, `NONE`). | Pick the solver that matches your installation or WCS status. |
| `astrometry_api_key` | string, `""` | API key required for the Astrometry.net web service. | Set it if you vote to use the remote solver. |
| `astrometry_timeout` | int, `60` | Timeout (seconds) for each Astrometry.net request. | Raise it when your network is slow. |
| `astrometry_downsample` | int, `2` | Downsampling factor sent to Astrometry.net to speed blind solves. | Increase for large frames that otherwise take too long. |
| `astap_default_search_radius` | float, `3.0` | Default search radius (degrees) used by ASTAP. | Adjust when you know your field is wider or narrower. |
| `astap_default_downsample` | int, `2` | Default downsampling level ASTAP uses before solving. | Lower it to find more stars, raise it to hurry the solve. |
| `astap_default_sensitivity` | int, `100` | ASTAP sensitivity level controlling extraction thresholds. | Fine-tune when you consistently miss faint stars. |
| `astap_max_instances` | int, `1` | Maximum ASTAP instances launched in parallel. | Raise if you have more CPU cores and enough memory. |
| `sds_mode_default` | bool, `false` | Start SDS (ZeSupaDupStack) mode by default when available. | Enable for Seestar-style wide coverage runs. |
| `sds_coverage_threshold` | float, `0.92` | Coverage fraction that triggers SDS mode. | Lower it if you want SDS to kick in with less overlap. |

### Instrument & Seestar heuristics

These booleans enable the Seestar-specific tuning layers that ZeMosaic applies when it recognizes that you shot with a Seestar camera.

| Key | Type / Default | Description | When to change |
| --- | --- | --- | --- |
| `auto_detect_seestar` | bool, `true` | Let ZeMosaic attempt to recognize Seestar metadata and adjust the workflow. | Keep it on unless you work with mixed hardware and need to force another path. |
| `force_seestar_mode` | bool, `false` | Always treat the run as Seestar data, regardless of detection. | Set it when you know the run is Seestar and detection fails. |

### Master tiles & quality gate

The master tile cropping, ZeQualityMT, and post-stack review keys govern how aggressively ZeMosaic trims or rejects tiles before and after stacking.

| Key | Type / Default | Description | When to change |
| --- | --- | --- | --- |
| `apply_master_tile_crop` | bool, `true` | Crop a percentage of pixels on each master tile edge before assembly. | Toggle when you need to preserve more of the frame or trim problematic borders. |
| `master_tile_crop_percent` | float, `3.0` | Percentage removed from each edge when cropping. | Increase for a stronger crop, decrease when you want more data. |
| `quality_crop_enabled` | bool, `false` | Enable automated quality cropping along the tile borders. | Turn on for noisy runs and adjust the other band parameters. |
| `quality_crop_band_px` | int, `32` | Width of the band used to evaluate quality. | Tune when your data require wider or narrower checks. |
| `quality_crop_k_sigma` | float, `2.0` | K-sigma multiplier used for trimming. | Raise to be conservative, lower to attack border issues. |
| `quality_crop_margin_px` | int, `8` | Extra margin allowed around the crop. | Increase when you need to keep more field. |
| `quality_crop_min_run` | int, `2` | Minimum number of consecutive pixels below the threshold. | Adjust for shorter or longer detail areas. |
| `crop_follow_signal` | bool, `true` | Keep the crop aligned with the brightest signal instead of the geometric center. | Disable if you need fixed crops per tile. |
| `quality_gate_enabled` | bool, `false` | Run ZeQualityMT on each master tile. | Enable when you want automatic rejection of poor tiles. |
| `quality_gate_threshold` | float, `0.48` | Score threshold for rejecting a tile. | Lower to be stricter, raise for more leniency. |
| `quality_gate_edge_band_px` | int, `64` | Bandwidth (px) ignored from the edge when computing metrics. | Increase to avoid contaminants near the edge. |
| `quality_gate_k_sigma` | float, `2.5` | Sigma used in the quality filter’s clipping. | Tune for your data’s noise properties. |
| `quality_gate_erode_px` | int, `3` | Number of pixels added to the rejection mask. | Grow it when you want a wider safety margin around rejects. |
| `quality_gate_move_rejects` | bool, `true` | Move rejected raw files to `rejected_by_quality`. | Turn off if you prefer to keep everything in place. |
| `enable_poststack_anchor_review` | bool, `true` | Run the post-stack anchor review step. | Keep it on unless it slows the run without benefit. |
| `enable_early_filter` | bool, `true` | Run quick per-frame heuristics before master tile creation. | Disable only if you need to skip the early filters. |

### Alt-Az cleanup

These settings control the Alt-Az cleanup mask and the optional delivery of alpha files.

| Key | Type / Default | Description | When to change |
| --- | --- | --- | --- |
| `altaz_cleanup_enabled` | bool, `false` | Enable the Alt-Az cleanup that masks polar trails. | Turn it on for Alt-Az captures that show trails. |
| `altaz_margin_percent` | float, `5.0` | Percentage margin added around the detected Alt-Az regions before masking. | Widen it when trails persist near the edges. |
| `altaz_decay` | float, `0.15` | Smoothing applied to the Alt-Az mask edges. | Increase to soften the mask when it cuts into good signal. |
| `altaz_nanize` | bool, `true` | Replace the masked regions with NaN values. | Disable if you prefer zeroed-out pixels. |
| `altaz_export_alpha_fits` | bool, `true` | Write the Alt-Az mask as a FITS alpha channel. | Keep it on if you need the mask for reference. |
| `altaz_export_alpha_sidecar` | bool, `false` | Export the mask as a separate image (PNG by default). | Enable when you prefer sidecar exports for review. |
| `altaz_alpha_sidecar_format` | string, `"png"` | Format used for the sidecar mask file. | Change when you want a different image format (like `tiff`). |

### Phase 4.5 / Super-tiles

The super-tiles in Phase 4.5 merge master tiles at a higher level; these keys configure that stage.

| Key | Type / Default | Description | When to change |
| --- | --- | --- | --- |
| `inter_master_merge_enable` | bool, `false` | Enable forming inter-master merges (super-tiles). | Switch it on when you want Phase 4.5 behavior. |
| `inter_master_overlap_threshold` | float, `0.6` | Minimum fractional overlap required to merge master tiles. | Raise to merge only very similar tiles, drop to merge more aggressively. |
| `inter_master_min_group_size` | int, `2` | Minimum number of master tiles in a merge group. | Increase to prevent tiny super-tiles. |
| `inter_master_max_group` | int, `64` | Maximum number of master tiles allowed in a group. | Lower it when you want smaller super-tiles. |
| `inter_master_stack_method` | string, `"winsor"` | Stack method for super-tiles (`winsor`, `mean`, `median`). | Try `mean` or `median` when data require different blend behavior. |
| `inter_master_memmap_policy` | string, `"auto"` | Memmap usage policy for super-tile processing. | Force `never` for RAM-only runs or `always` to limit RAM. |
| `inter_master_local_scale` | string, `"final"` | Whether to operate at the final scale or native source scale. | Use `native` when sources have widely varying pixel sizes. |
| `inter_master_photometry_intragroup` | bool, `true` | Run photometry matching inside each group before merging. | Disable to skip this refinement when it is unnecessary. |
| `inter_master_photometry_intersuper` | bool, `true` | Match photometry between super-tiles. | Keep on for smooth wide mosaics. |
| `inter_master_photometry_clip_sigma` | float, `3.0` | Sigma used when clipping photometry clashes. | Raise to be more forgiving, lower to reject more outliers. |

### Coverage renormalization & photometry

This section controls the intertile blending, center-out normalization, and global coadd behavior that keeps the overall mosaic consistent.

| Key | Type / Default | Description | When to change |
| --- | --- | --- | --- |
| `two_pass_coverage_renorm` | bool, `false` | Enable a second pass to equalize coverage. | Enable when coverage variations hurt the final mosaic. |
| `two_pass_cov_sigma_px` | int, `50` | Sigma radius (px) used in the coverage renormalization kernel. | Lower to smooth over smaller structures, raise to preserve detail. |
| `two_pass_cov_gain_clip` | list, `[0.85, 1.18]` | Min/max gain clip range for the second pass. | Expand the range if the algorithm is too aggressive. |
| `intertile_photometric_match` | bool, `true` | Match photometry between adjacent tiles. | Disable only if you need to preserve the original exposures. |
| `use_auto_intertile` | bool, `false` | Let ZeMosaic adjust intertile parameters automatically. | Enable for datasets that deviate from the defaults. |
| `intertile_preview_size` | int, `512` | Preview size (px) used for intertile evaluation. | Change when you need coarser or finer previews. |
| `intertile_overlap_min` | float, `0.05` | Minimum fractional overlap required to run intertile matches. | Increase to skip short overlaps. |
| `intertile_sky_percentile` | list, `[30.0, 70.0]` | Percentiles used to sample sky for matching. | Adjust when the sky histogram is atypical. |
| `intertile_robust_clip_sigma` | float, `2.5` | Sigma for clipping outlier sky samples. | Tweak to handle noisy or clean backgrounds. |
| `intertile_global_recenter` | bool, `true` | Allow a global recenter step after stacking. | Keep on for precise WCS alignment. |
| `intertile_recenter_clip` | list, `[0.85, 1.18]` | Clip range applied during the recenter step. | Narrow the range when you need tighter recentering. |
| `center_out_normalization_p3` | bool, `true` | Enable the center-out normalization phase. | Disable only when you want plain intertile matching. |
| `p3_center_preview_size` | int, `256` | Preview size (px) used for the center-out windows. | Increase when your frames are large. |
| `p3_center_min_overlap_fraction` | float, `0.03` | Minimum overlap fraction between samples used by the center-out method. | Raise if the method picks incorrect overlaps. |
| `p3_center_sky_percentile` | list, `[25.0, 60.0]` | Sky percentiles used to characterize each center sample. | Adjust based on the brightness distribution of your data. |
| `p3_center_robust_clip_sigma` | float, `2.5` | Sigma used when clipping the sky values in the preview. | Tweak for noisy or clean skies. |
| `center_out_anchor_mode` | string, `"auto_central_quality"` | Anchor selection strategy in the center-out step. | Switch to `central_only` when you want a fixed anchor. |
| `anchor_quality_probe_limit` | int, `12` | Number of tiles sampled when searching for the anchor. | Increase to look through more candidates. |
| `anchor_quality_span_range` | list, `[0.02, 6.0]` | Range of brightness spans considered for anchors. | Narrow when you only want central tiles with similar brightness. |
| `anchor_quality_median_clip_sigma` | float, `2.5` | Sigma for clipping during anchor scoring. | Raise to tolerate more variability. |
| `global_coadd_method` | string, `"kappa_sigma"` | Global coadd method used by the final assembly. | Change it to `mean` or another option for different stacking behavior. |
| `global_coadd_k` | float, `2.0` | Parameter used by the global coadd method. | Tune when you select a different method. |
| `force_resolve_existing_wcs` | bool, `false` | Force ZeMosaic to rerun solving even if WCS is already present. | Use when you distrust the embedded WCS. |

### Stacking & rejection

These keys control how master tiles are normalized, weighted, and combined, including the radial feathering knobs.

| Key | Type / Default | Description | When to change |
| --- | --- | --- | --- |
| `stacking_normalize_method` | string, `"linear_fit"` | Normalization strategy (none, linear fit, sky mean). | Switch when you want to target a different sky characteristic. |
| `stacking_weighting_method` | string, `"noise_variance"` | Weighting used during stacking (none, noise variance, noise + FWHM). | Change to emphasize low-noise or sharp exposures. |
| `stacking_rejection_algorithm` | string, `"winsorized_sigma_clip"` | Rejection algorithm applied per stack. | Try `kappa_sigma` for simpler clipping. |
| `stacking_kappa_low` | float, `3.0` | Lower Kappa boundary for sigma clipping. | Lower to include more frames, raise to reject more aggressively. |
| `stacking_kappa_high` | float, `3.0` | Upper Kappa boundary for sigma clipping. | Similar guidance as the lower bound. |
| `stacking_winsor_limits` | string, `"0.05,0.05"` | Winsorized clipping limits for the stack tails. | Shrink when you want to preserve more outliers. |
| `stacking_final_combine_method` | string, `"mean"` | How the final stack is combined after rejection. | Choose `median` when you need robustness. |
| `apply_radial_weight` | bool, `false` | Apply radial weighting in the final stack. | Enable when you want feathered edges. |
| `min_radial_weight_floor` | float, `0.0` | Minimum floor applied to the radial weight. | Raise when the radial taper cuts too much data. |
| `radial_feather_fraction` | float, `0.8` | Fraction used to fade out the edges radially. | Increase to feather more gradually. |
| `radial_shape_power` | float, `2.0` | Power used for the radial falloff curve. | Tweak for sharper or softer falls. |
| `stack_use_gpu` | bool, `false` | (Legacy) use the GPU for stacking operations. | Leave `false` unless you know it still works on your system. |
| `use_gpu_stack` | bool, `false` | (Legacy) another toggle for GPU stacking. | Same as above; most users keep it disabled. |

### Final assembly & output

These keys describe how ZeMosaic stitches the final mosaic, limits frame counts, and exports the archive.

| Key | Type / Default | Description | When to change |
| --- | --- | --- | --- |
| `final_assembly_method` | string, `"reproject_coadd"` | Final assembly strategy (`reproject_coadd` vs. incremental). | Switch when you want to append to an existing mosaic. |
| `match_background_for_final` | bool, `true` | Enable background matching across tiles in the final mosaic. | Leave enabled unless you want to preserve original tile variance. |
| `save_final_as_uint16` | bool, `false` | Save the mosaic as a 16-bit image instead of 32-bit float. | Enable only when file size or downstream tools require uint16. |
| `legacy_rgb_cube` | bool, `false` | Emit the legacy RGB cube layout instead of the modern stack. | Keep `false` unless consuming pipelines still expect the old format. |
| `incremental_feather_parity` | bool, `false` | Keep the feathering parity constant during incremental assembly. | Enable when you need consistent feathering behavior. |
| `auto_limit_frames_per_master_tile` | bool, `true` | Automatically limit the number of raw frames per master tile. | Disable only when you need the worker to use all available frames. |
| `num_processing_workers` | int, `-1` | Number of CPU worker threads for the run (`-1` = automatic). | Override when you need a fixed thread count for benchmarking. |
| `max_raw_per_master_tile` | int, `0` | Absolute cap on the number of raws per tile (`0` = automatic). | Reduce when a master tile becomes too large to process. |

### GPU, memmap & performance

These keys control memmapping, GPU acceleration, cache retention, and the Winsorized rejection pool that keeps the run efficient.

| Key | Type / Default | Description | When to change |
| --- | --- | --- | --- |
| `coadd_use_memmap` | bool, `true` | Store the large sum / covariance arrays on disk via memmap. | Disable when you have enough RAM to keep everything in memory. |
| `coadd_cleanup_memmap` | bool, `true` | Remove the memmap files after the run finishes. | Keep it true to avoid leaving temporary files. |
| `coadd_memmap_dir` | string, `""` | Directory used to store the `.dat` memmap blocks. | Set it to a fast SSD when memmapping is enabled. |
| `use_gpu_phase5` | bool, `true` | Enable GPU acceleration when a compatible card is available. | Turn off on machines with unstable drivers. |
| `gpu_id_phase5` | int, `0` | Index of the GPU used for phase 5 acceleration. | Change when you have multiple GPUs and want a different one. |
| `gpu_selector` | string, `""` | Cached GPU description selected by the GUI. | Only change when you swap GPUs or run headless. |
| `cache_retention` | string, `"run_end"` | When caches are cleared (`run_end`, `per_tile`, `keep`). | Use `keep` for repeated runs on the same data. |
| `assembly_process_workers` | int, `0` | Override the number of assembly processes (0 = auto). | Raise to speed up assembly on multi‑socket systems. |
| `winsor_worker_limit` | int, `10` | Maximum number of workers used during Winsorized rejection. | Increase when you need concurrency, lower when memory is tight. |
| `winsor_max_frames_per_pass` | int, `0` | Frames processed per Winsorized pass (0 = automatic). | Reduce to keep each pass lightweight. |
| `winsor_min_frames_per_pass` | int, `4` | Minimum number of frames processed per pass. | Raise to avoid tiny batches. |
| `winsor_auto_fallback_on_memory_error` | bool, `true` | Allow Winsorized rejection to fall back to simpler modes on OOM. | Leave enabled so runs survive memory pressure. |
| `winsor_memmap_fallback` | string, `"auto"` | Memmap fallback policy for Winsor stages. | Choose `never` or `always` when you prefer disk or RAM. |
| `winsor_split_strategy` | string, `"sequential"` | Strategy for splitting Winsorized passes. | Try `balanced` when you want even workloads. |
| `use_gpu_stack` | bool, `false` | (Legacy) another toggle for GPU stacking. | Same as above; most users keep it disabled. |
## Français

La version française reprend la même organisation que la section anglaise ci-dessus. Tous les libellés et options sont présentés dans le même ordre, avec des explications adaptées aux utilisateurs francophones.

Ces tableaux regroupent les clés de `zemosaic_config.DEFAULT_CONFIG`, les valeurs par défaut de l’interface Qt et les surcharges propres à la fenêtre de filtrage afin de couvrir l’ensemble des paramètres que l’interface Qt peut écrire dans le JSON.

### Chemins & dossiers

Ces clés définissent les répertoires analysés et la manière dont la WCS globale est sauvegardée.

| Key | Type / Défaut | Description | Quand modifier |
| --- | --- | --- | --- |
| `input_dir` | chaîne, `""` | Répertoire des FITS bruts que ZeMosaic va scanner. | Changez-le dès que vos données sources changent de dossier. |
| `output_dir` | chaîne, `""` | Dossier où sont écrits les master tiles, super-tuiles et la mosaïque finale. | Adaptez-le à chaque projet pour séparer les runs. |
| `global_wcs_output_path` | chaîne, `"global_mosaic_wcs.fits"` | Chemin facultatif vers le FITS contenant la WCS globale. | Paramétrez-le uniquement si vous souhaitez l’exporter séparément. |
| `global_wcs_pixelscale_mode` | chaîne, `"median"` | Mode utilisé pour calculer l’échelle en pixels de la WCS globale. | Changez-le lorsque vous avez besoin d’une échelle fixe plutôt que de la médiane. |
| `global_wcs_padding_percent` | réel, `2.0` | Pourcentage de marge ajouté autour de la mosaïque avant de recadrer. | Augmentez-le pour conserver plus de ciel autour du bord. |
| `global_wcs_res_override` | nombre/nul, `null` | Force une résolution spécifique plutôt que celle renvoyée par le solveur. | Utilisez-le quand ASTAP se trompe systématiquement sur le pixel scale. |
| `global_wcs_orientation` | chaîne, `"north_up"` | Orientation appliquée au WCS global. | Modifiez-la si vous devez aligner la mosaïque sur une orientation donnée. |
| `global_wcs_autocrop_enabled` | booléen, `true` | Découpe automatiquement la WCS autour des données. | Désactivez-le pour conserver la grille d’origine. |
| `global_wcs_autocrop_margin_px` | entier, `128` | Marge (pixels) ajoutée lors de l’autocrop. | Augmentez-la pour garder les faibles halos. |
| `astap_executable_path` | chaîne, `""` | Chemin complet vers l’exécutable ASTAP. | Renseignez-le une fois par machine ou après un déplacement d’ASTAP. |
| `astap_data_directory_path` | chaîne, `""` | Dossier contenant les fichiers de données ASTAP. | Modifiez-le dès que vous installez les données ailleurs. |
| `astrometry_local_path` | chaîne, `""` | Chemin vers une instance Astrometry.net locale (facultatif). | Positionnez-le lorsque vous utilisez votre propre serveur Astrometry.net. |
### Interface et langue

Ces clés stockent les préférences de la GUI, le thème, la langue et la géométrie des fenêtres Qt.

| Key | Type / Défaut | Description | Quand modifier |
| --- | --- | --- | --- |
| `language` | chaîne, `"en"` | Code de langue utilisé pour les interfaces Qt et Tk. | Changez-le lorsque vous préférez une autre locale. |
| `preferred_gui_backend` | chaîne, `"tk"` | Backend GUI lancé lorsque Tk et Qt sont disponibles. | Optez pour `qt` pour forcer l’interface d’aperçu après un redémarrage. |
| `preferred_gui_backend_explicit` | booléen, `false` | Garde la sélection de backend même si les valeurs par défaut changent. | Passez-le à `true` pour verrouiller le backend choisi. |
| `qt_theme_mode` | chaîne, `"system"` | Mode du thème Qt (`system`, `dark`, `light`). | Modifiez-le si le réglage système ne vous convient pas. |
| `qt_main_window_geometry` | chaîne/nul, `null` | Géométrie sérialisée de la fenêtre principale. | Éditez-la uniquement pour fixer une position pour l’automatisation. |
| `qt_filter_window_geometry` | chaîne/nul, `null` | Géométrie enregistrée de la fenêtre de filtrage. | Modifiez-là pour que la fenêtre s’ouvre toujours là où vous le souhaitez. |
| `qt_main_columns_state` | chaîne/nul, `null` | État du splitter des colonnes principales. | Laissez ZeMosaic se souvenir de cet état, sauf si vous le partagez manuellement. |
| `qt_main_left_state` | chaîne/nul, `null` | État du splitter de la colonne gauche. | Même consigne que ci-dessus. |
| `logging_level` | chaîne, `"INFO"` | Niveau de verbosité du panneau de journalisation. | Passez à `DEBUG` uniquement en phase de diagnostic. |
### Solveur et ASTAP

Ces clés désignent le solveur utilisé et son comportement (ASTAP ou Astrometry.net).

| Key | Type / Défaut | Description | Quand modifier |
| --- | --- | --- | --- |
| `solver_method` | chaîne, `"ansvr"` | Choix du solveur (`ASTAP`, `ASTROMETRY`, `ANSVR`, `NONE`). | Sélectionnez celui qui correspond à votre installation ou à vos WCS. |
| `astrometry_api_key` | chaîne, `""` | Clé API pour Astrometry.net quand vous utilisez le service en ligne. | Remplissez-la si vous ouvrez le solver distant. |
| `astrometry_timeout` | entier, `60` | Timeout (secondes) pour chaque requête Astrometry.net. | Augmentez-le lorsque votre réseau est lent. |
| `astrometry_downsample` | entier, `2` | Sous-échantillonnage envoyé à Astrometry.net pour accélérer le solve. | Montez-le pour les grands FITS ou diminuez-le si les solves échouent. |
| `astap_default_search_radius` | réel, `3.0` | Rayon de recherche (degrés) par défaut utilisé par ASTAP. | Ajustez-le lorsque vos champs sont plus larges ou plus serrés. |
| `astap_default_downsample` | entier, `2` | Niveau de sous-échantillonnage par défaut d’ASTAP. | Baissez-le pour trouver plus d’étoiles, augmentez-le pour aller plus vite. |
| `astap_default_sensitivity` | entier, `100` | Sensibilité par défaut d’ASTAP. | Modifiez-la quand vous manquez toujours des étoiles faibles. |
| `astap_max_instances` | entier, `1` | Nombre max d’instances ASTAP lancées en parallèle. | Augmentez-le si vous avez assez de cœurs et de mémoire. |
| `sds_mode_default` | booléen, `false` | Active dès le départ le mode ZeSupaDupStack (SDS). | Cochez-le pour les gros runs Seestar. |
| `sds_coverage_threshold` | réel, `0.92` | Fraction de couverture minimale déclenchant SDS. | Diminuez-la si vous voulez que SDS démarre plus tôt. |
### Heuristiques instrument / Seestar

Ces booléens activent les réglages spécifiques Seestar.

| Key | Type / Défaut | Description | Quand modifier |
| --- | --- | --- | --- |
| `auto_detect_seestar` | booléen, `true` | Détection automatique des cadres Seestar. | Conservez-le si vos catalogues contiennent uniquement des Seestar. |
| `force_seestar_mode` | booléen, `false` | Force le flux Seestar même si rien n’est détecté. | Activez-le quand la détection échoue mais que vous êtes certain d’être sur Seestar. |
### Master tiles & contrôle qualité

Ces clés pilotent la découpe des master tiles, le gate ZeQualityMT et la relecture post-stack.

| Key | Type / Défaut | Description | Quand modifier |
| --- | --- | --- | --- |
| `apply_master_tile_crop` | booléen, `true` | Coupe un pourcentage de pixels sur les quatre bords de chaque master tile. | Activez/désactivez cette découpe selon la propreté de vos bordures. |
| `master_tile_crop_percent` | réel, `3.0` | Pourcentage retiré sur chaque bord lors de la découpe. | Montez-le pour nettoyer davantage les bords, baissez-le pour garder plus d’image. |
| `quality_crop_enabled` | booléen, `false` | Active la découpe de qualité qui supprime les zones faibles sur les bords. | Cochez cette case quand la qualité spatiale varie en bordure. |
| `quality_crop_band_px` | entier, `32` | Largeur de la bande analysée pour décider des coupes. | Adaptez-la si vos artefacts sont très larges ou très fins. |
| `quality_crop_k_sigma` | réel, `2.0` | Multiplicateur K-sigma utilisé pour détecter les zones à supprimer. | Baissez-le pour être plus agressif, montez-le pour conserver plus. |
| `quality_crop_margin_px` | entier, `8` | Marge supplémentaire autour de la coupe. | Augmentez-la si vous souhaitez garder plus de ciel. |
| `quality_crop_min_run` | entier, `2` | Longueur minimale de pixels inférieurs au seuil pour déclencher la coupe. | Ajustez-la selon la taille des artefacts que vous voulez enlever. |
| `crop_follow_signal` | booléen, `true` | Découpe alignée sur la zone la plus lumineuse plutôt que le centre. | Désactivez-la si vous voulez un crop géométrique fixe. |
| `quality_gate_enabled` | booléen, `false` | Active une passe ZeQualityMT sur chaque master tile. | Cochez-la pour rejeter automatiquement les tiles gourmandes. |
| `quality_gate_threshold` | réel, `0.48` | Seuil de score au-delà duquel une tile est rejetée. | Abaissez-le pour être plus exigeant, augmentez-le pour davantage de tolérance. |
| `quality_gate_edge_band_px` | entier, `64` | Bande d’arête ignorée lors des mesures de qualité. | Élargissez-la pour éviter les nuisances sur les bords. |
| `quality_gate_k_sigma` | réel, `2.5` | Sigma appliqué pendant la réjection. | Ajustez-le selon le bruit de vos images. |
| `quality_gate_erode_px` | entier, `3` | Nombre de pixels par lesquels on étend le masque de rejection. | Agrandissez-le pour garantir un rejet plus propre. |
| `quality_gate_move_rejects` | booléen, `true` | Déplace les fichiers rejetés dans `rejected_by_quality`. | Décochez si vous préférez les garder à leur place d’origine. |
| `enable_poststack_anchor_review` | booléen, `true` | Lance la relecture post-stack des ancres pour les ajuster. | Désactivez-la seulement si elle ralentit inutilement la fin du run. |
| `enable_early_filter` | booléen, `true` | Active les heuristiques rapides appliquées avant le regroupement. | Coupez-la uniquement pour ignorer les filtres précoces. |
### Nettoyage Alt-Az

Ces paramètres gouvernent le masque Alt-Az et l’export des canaux alpha.

| Key | Type / Défaut | Description | Quand modifier |
| --- | --- | --- | --- |
| `altaz_cleanup_enabled` | booléen, `false` | Active le nettoyage Alt-Az qui masque les traînées polaires. | Cochez-le si vos captures Alt-Az montrent des traînées. |
| `altaz_margin_percent` | réel, `5.0` | Pourcentage de marge ajouté autour des zones détectées avant masquage. | Augmentez-le si des traînées persistent près des bords. |
| `altaz_decay` | réel, `0.15` | Lissage appliqué aux bords du masque Alt-Az. | Montez-le pour adoucir un masque trop agressif. |
| `altaz_nanize` | booléen, `true` | Remplace les zones masquées par des NaN. | Désactivez-le si vous préférez mettre des zéros. |
| `altaz_export_alpha_fits` | booléen, `true` | Écrit le masque Alt-Az en canal alpha dans un FITS. | Laissez activé si vous souhaitez récupérer le masque pour vos archives. |
| `altaz_export_alpha_sidecar` | booléen, `false` | Exporte le masque sous forme d’image séparée. | Activez-le pour visualiser le masque sans toucher aux FITS. |
| `altaz_alpha_sidecar_format` | chaîne, `"png"` | Format de l’image de masquage exportée. | Changez-le (ex : `tiff`) si vous avez besoin d’un autre format. |
### Phase 4.5 / Super-tuiles

Les paramètres ci-dessous définissent la création et le traitement des super-tuiles.

| Key | Type / Défaut | Description | Quand modifier |
| --- | --- | --- | --- |
| `inter_master_merge_enable` | booléen, `false` | Active la fusion des master tiles en super-tuiles. | Cochez-le pour expérimenter Phase 4.5. |
| `inter_master_overlap_threshold` | réel, `0.6` | Recouvrement minimal requis pour fusionner des tiles. | Montez-le pour ne fusionner que les tiles très proches. |
| `inter_master_min_group_size` | entier, `2` | Taille minimale d’un groupe de fusion. | Augmentez-la pour éviter les petits groupes. |
| `inter_master_max_group` | entier, `64` | Taille maximale d’un groupe de fusion. | Réduisez-la pour limiter la taille des super-tuiles. |
| `inter_master_stack_method` | chaîne, `"winsor"` | Méthode d’empilement des super-tuiles (`winsor`, `mean`, `median`). | Choisissez `mean` ou `median` si `winsor` ne suit pas vos données. |
| `inter_master_memmap_policy` | chaîne, `"auto"` | Politique de memmap pour cette phase. | Forcez `never` pour tout garder en RAM ou `always` pour tout déporter. |
| `inter_master_local_scale` | chaîne, `"final"` | Échelle utilisée pour la photométrie (finale ou native). | Adoptez `native` sur des jeux à résolutions mixtes. |
| `inter_master_photometry_intragroup` | booléen, `true` | Calage photométrique au sein d’un groupe. | Désactivez-le lorsqu’il ne semble pas utile. |
| `inter_master_photometry_intersuper` | booléen, `true` | Calage photométrique entre super-tuiles. | Laissez activé pour lisser les mosaïques longues. |
| `inter_master_photometry_clip_sigma` | réel, `3.0` | Sigma de clipping pour les divergences photométriques. | Baissez-le pour être plus strict, augmentez-le pour être tolérant. |
### Renormalisation de couverture & photométrie

Ce groupe contrôle l’harmonisation inter-tuile, la normalisation centre-vers-ext et les réglages globaux de coadd.

| Key | Type / Défaut | Description | Quand modifier |
| --- | --- | --- | --- |
| `two_pass_coverage_renorm` | booléen, `false` | Active une seconde passe de renormalisation de couverture. | Cochez-le quand la couverture varie trop sur la mosaïque. |
| `two_pass_cov_sigma_px` | entier, `50` | Rayon σ (px) utilisé par le filtre de renormalisation. | Diminuez-le pour lisser des détails fins, augmentez-le pour préserver les structures larges. |
| `two_pass_cov_gain_clip` | liste, `[0.85, 1.18]` | Plage de gain utilisée lors de la renormalisation. | Étendez-la si l’algorithme est trop agressif. |
| `intertile_photometric_match` | booléen, `true` | Effectue un recalage photométrique entre tuiles adjacentes. | Désactivez-le si vous voulez garder la variance originale. |
| `use_auto_intertile` | booléen, `false` | Laisse ZeMosaic ajuster automatiquement les paramètres inter-tuile. | Activez-le pour des jeux de données non standards. |
| `intertile_preview_size` | entier, `512` | Taille d’aperçu (px) pour l’évaluation inter-tuile. | Changez-le pour avoir une vue plus précise ou plus rapide. |
| `intertile_overlap_min` | réel, `0.05` | Recouvrement fractionnaire minimum pour lancer l’appairage. | Ajustez-le lorsque les recouvrements sont très courts. |
| `intertile_sky_percentile` | liste, `[30.0, 70.0]` | Percentiles du ciel utilisés pour comparer les zones. | Modifiez-les en fonction de l’histogramme de vos données. |
| `intertile_robust_clip_sigma` | réel, `2.5` | Sigma de clipping pour éliminer les points aberrants. | Augmentez pour gérer du bruit ou baissez pour être plus strict. |
| `intertile_global_recenter` | booléen, `true` | Active un recentrage global après l’empilement. | Laissez sur `true` pour un alignement plus précis. |
| `intertile_recenter_clip` | liste, `[0.85, 1.18]` | Plage de clipping utilisée lors du recentrage. | Rétrécissez-la pour des recenterings plus ciblés. |
| `center_out_normalization_p3` | booléen, `true` | Active la normalisation centre-vers-ext. | Coupez-la uniquement si vous préférez un simple recalage inter-tuile. |
| `p3_center_preview_size` | entier, `256` | Taille des vignettes utilisées pour cette normalisation. | Augmentez-la si vos cadres sont plus grands. |
| `p3_center_min_overlap_fraction` | réel, `0.03` | Fraction minimale d’overlap pour considérer deux régions. | Montez-la si le centre s’accroche à des zones non pertinentes. |
| `p3_center_sky_percentile` | liste, `[25.0, 60.0]` | Percentiles du ciel pour normaliser chaque fenêtre. | Adaptez-les selon la distribution de vos niveaux de gris. |
| `p3_center_robust_clip_sigma` | réel, `2.5` | Sigma utilisé pour éliminer des valeurs extrêmes dans ces échantillons. | Ajustez-le pour des ciels bruyants ou propres. |
| `center_out_anchor_mode` | chaîne, `"auto_central_quality"` | Mode de sélection de l’ancre centrale. | Passez à `central_only` si vous souhaitez un ancrage fixe. |
| `anchor_quality_probe_limit` | entier, `12` | Nombre de tiles sondées pour trouver la meilleure ancre. | Augmentez-le pour chercher plus loin. |
| `anchor_quality_span_range` | liste, `[0.02, 6.0]` | Plage de spans examinée pour les ancres. | Modifiez-la pour restreindre aux spans souhaités. |
| `anchor_quality_median_clip_sigma` | réel, `2.5` | Sigma utilisé pour le clipping durant l’évaluation. | Montez-le pour tolérer la variance. |
| `global_coadd_method` | chaîne, `"kappa_sigma"` | Méthode globale de coadd. | Choisissez `mean` pour un comportement plus classique. |
| `global_coadd_k` | réel, `2.0` | Paramètre utilisé par la méthode globale. | Ajustez-le en fonction de la méthode sélectionnée. |
| `force_resolve_existing_wcs` | booléen, `false` | Force la résolution même si un WCS existe déjà. | Cochez-le quand vous n’avez pas confiance dans le WCS embarqué. |
### Empilement & rejet

Ces clés régulent la normalisation, la pondération, la réjection et le feathering radial des master tiles.

| Key | Type / Défaut | Description | Quand modifier |
| --- | --- | --- | --- |
| `stacking_normalize_method` | chaîne, `"linear_fit"` | Méthode de normalisation (`none`, `linear_fit`, `sky_mean`). | Changez-la pour cibler un autre type de ciel. |
| `stacking_weighting_method` | chaîne, `"noise_variance"` | Stratégi de pondération (`none`, `noise_variance`, `noise_fwhm`). | Adaptez-la pour privilégier les cadres peu bruyants ou les plus nets. |
| `stacking_rejection_algorithm` | chaîne, `"winsorized_sigma_clip"` | Algorithme de rejet appliqué au stack. | Essayez `kappa_sigma` pour un clipping plus simple. |
| `stacking_kappa_low` | réel, `3.0` | Seuil Kappa bas pour le clipping sigma. | Baissez-le pour inclure plus d’images, augmentez pour rejeter davantage. |
| `stacking_kappa_high` | réel, `3.0` | Seuil Kappa haut. | Même guidance que pour Kappa bas. |
| `stacking_winsor_limits` | chaîne, `"0.05,0.05"` | Limites Winsorisées pour les queues. | Réduisez-les pour conserver plus d’extrémités. |
| `stacking_final_combine_method` | chaîne, `"mean"` | Méthode de combinaison finale après rejet. | Sélectionnez `median` pour plus de robustesse. |
| `apply_radial_weight` | booléen, `false` | Applique un poids radial au stack final. | Activez-le pour un feathering progressif. |
| `min_radial_weight_floor` | réel, `0.0` | Plancher minimal pour le poids radial. | Relevez-le si le feathering élimine trop de données. |
| `radial_feather_fraction` | réel, `0.8` | Fraction utilisée pour l’atténuation radiale. | Agrandissez-la pour que la transition soit plus douce. |
| `radial_shape_power` | réel, `2.0` | Puissance utilisée pour la courbe de feathering. | Ajustez-la pour un profil plus pointu ou plus plat. |
| `stack_use_gpu` | booléen, `false` | (Héritage) actif/permet l’usage du GPU pour le stacking. | Laissez-le à `false` sauf si vous savez qu’il fonctionne. |
| `use_gpu_stack` | booléen, `false` | (Héritage) autre bascule GPU pour le stacking. | Idem : la conserver désactivée est plus sûr. |
### Assemblage final & sortie

Ces options définissent la manière dont la mosaïque finale est créée et exportée.

| Key | Type / Défaut | Description | Quand modifier |
| --- | --- | --- | --- |
| `final_assembly_method` | chaîne, `"reproject_coadd"` | Stratégie finale (`reproject_coadd` ou `incremental`). | Passez à l’incrémental si vous ajoutez les données à une mosaïque existante. |
| `match_background_for_final` | booléen, `true` | Harmonise les fonds des master tiles avant la sortie. | Désactivez-le si vous préférez conserver la variance originale. |
| `save_final_as_uint16` | booléen, `false` | Enregistre la mosaïque finale en uint16. | Activez-le uniquement si le format 16 bits est requis. |
| `legacy_rgb_cube` | booléen, `false` | Produit la disposition RGB héritée. | Cochez-le pour des pipelines qui en dépendent encore. |
| `incremental_feather_parity` | booléen, `false` | Maintient des parités de feathering constantes pendant les runs incrémentaux. | Activez-le quand vous avez besoin d’un comportement reproductible. |
| `auto_limit_frames_per_master_tile` | booléen, `true` | Limite automatiquement le nombre de raws par master tile. | Désactivez-le si vous devez utiliser toutes les images disponibles. |
| `num_processing_workers` | entier, `-1` | Nombre de threads CPU utilisés (`-1` = auto). | Fixez-le pour des benchmarks ou des contraintes de ressources. |
| `max_raw_per_master_tile` | entier, `0` | Cap absolu sur les raws par tile (`0` = automatique). | Diminuez-le quand une master tile devient trop lourde. |
### GPU, memmap et performances

Ces clés pilotent le memmap, l’accélération GPU, la rétention des caches et la réjection Winsorisée qui garde l’exécution fluide.

| Key | Type / Défaut | Description | Quand modifier |
| --- | --- | --- | --- |
| `coadd_use_memmap` | booléen, `true` | Stocke les grands tableaux sur disque via memmap. | Désactivez-le si vous avez assez de RAM pour tout garder en mémoire. |
| `coadd_cleanup_memmap` | booléen, `true` | Supprime les fichiers memmap après l’exécution. | Laissez-le activé pour éviter les fichiers temporaires. |
| `coadd_memmap_dir` | chaîne, `""` | Dossier utilisé pour les blocs `.dat`. | Pointez-le vers un SSD rapide lorsque le memmap est activé. |
| `use_gpu_phase5` | booléen, `true` | Active l’accélération GPU pendant la phase 5. | Désactivez-le sur des machines aux pilotes instables. |
| `gpu_id_phase5` | entier, `0` | Index du GPU utilisé. | Changez-le si vous avez plusieurs GPU et que vous voulez un autre. |
| `gpu_selector` | chaîne, `""` | Descripteur du GPU sélectionné par la GUI. | Modifiez-le uniquement lorsque vous remplacez la carte ou exécutez sans GUI. |
| `cache_retention` | chaîne, `"run_end"` | Moment où les caches sont vidés (`run_end`, `per_tile`, `keep`). | Choisissez `keep` pour réutiliser les caches entre les runs. |
| `assembly_process_workers` | entier, `0` | Nombre de processus d’assemblage (0 = auto). | Augmentez-le pour accélérer l’assemblage sur des machines multi-socket. |
| `winsor_worker_limit` | entier, `10` | Nombre maximum de workers pour la réjection Winsorisée. | Montez-le pour plus de parallélisme, baissez-le en cas de mémoire limitée. |
| `winsor_max_frames_per_pass` | entier, `0` | Nombre de cadres traités par passe Winsorisée (0 = auto). | Réduisez-le pour alléger chaque passe. |
| `winsor_min_frames_per_pass` | entier, `4` | Minimum de cadres par passe. | Augmentez-le pour éviter trop de petites passes. |
| `winsor_auto_fallback_on_memory_error` | booléen, `true` | Autorise un retour automatique à une méthode moins gourmande en cas d’OOM. | Gardez-le activé pour garantir la survie du run. |
| `winsor_memmap_fallback` | chaîne, `"auto"` | Politique memmap pour les étapes Winsor. | Choisissez `never` ou `always` selon votre disque/RAM. |
| `winsor_split_strategy` | chaîne, `"sequential"` | Stratégie de partition pour les passes. | Essayez `balanced` pour équilibrer les charges. |
