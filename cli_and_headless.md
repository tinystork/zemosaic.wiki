# ZeMosaic CLI & Headless

## English

Most astrophotographers use the Qt GUI, but ZeMosaic also exposes CLI entry points for scripted work: the worker handles headless mosaicking, and ZeQualityMT lets you gate master tiles before assembly.

Both the worker and ZeQualityMT respect the `zemosaic_config.json` profile that the GUI can produce, so you can replay saved settings on the command line; ZeQualityMT additionally writes `quality_manifest.json` with the accepted/rejected lists and annotates the FITS headers.

### ZeMosaic worker CLI (`zemosaic_worker.py`)

Use the worker when you want to run ZeMosaic from a script or scheduler. The CLI reuses the same JSON config that the GUI writes so that a saved profile can be replayed.

```text
python -m zemosaic_worker INPUT_FOLDER OUTPUT_FOLDER [options]
```

| Option | Type / Default | Description |
| --- | --- | --- |
| `input_folder` | path | Folder containing the input FITS used for the run. |
| `output_folder` | path | Destination folder for master tiles and the final mosaic. |
| `--config` | path, optional | Load an existing JSON config produced by the GUI, merged on top of the built-in defaults. |
| `--coadd_use_memmap` | flag | Keep sums and covariances on disk via `numpy.memmap` to save RAM. |
| `--coadd_memmap_dir` | path | Directory where memmap `.dat` blocks are stored. |
| `--coadd_cleanup_memmap` | flag (default True) | Remove the memmap files when the run finishes. |
| `--no_auto_limit_frames` | flag | Disable the automatic cap on raw frames per master tile (advanced). |
| `--assembly_process_workers` | int, default None | Override the number of processes used for the final assembly (0 = auto). |
| `-W`, `--winsor-workers` | int, default None | Number of process workers dedicated to Winsorized rejection (1-16). |
| `--max-raw-per-master-tile` | int, default None | Cap the number of raw frames per master tile (0 = auto). |
| `--solver-settings` | path, default None | Path to a `SolverSettings` JSON file (defaults to `solver_settings.json`). |

The worker automatically loads `zemosaic_config.json` (if present) before merging any `--config` override, so building a profile in the GUI is usually enough. The `--solver-settings` path lets you reuse the solver tuning saved by the GUI; when it is omitted ZeMosaic falls back to `SolverSettings.load_default()` and, if that fails, to a new `SolverSettings` instance.

### ZeQualityMT CLI (`zequalityMT.py`)

ZeQualityMT runs a quality gate on master tiles, optionally moving rejects into a `rejected_by_quality` folder and annotating the FITS headers. It also writes a `quality_manifest.json` file with accepted and rejected lists.

```text
python zequalityMT.py PATHS... [options]
```

| Option | Type / Default | Description |
| --- | --- | --- |
| `paths` | one or more files/folders | Master tiles or folders containing master tiles to inspect. |
| `--threshold` | float, default 0.48 | Quality score threshold above which tiles are rejected. |
| `--edge-band` | int, default 64 | Number of border pixels ignored during quality sampling. |
| `--k-sigma` | float, default 2.5 | K-sigma clipping used when measuring the tiles. |
| `--erode-px` | int, default 3 | Number of pixels to erode the rejection mask. |
| `--move-rejects` | flag | Move the rejected files into `rejected_by_quality` under the common parent. |
| `--gui` | flag | Force the Tk GUI instead of running headless (requires Tkinter). |

When no `paths` are provided or `--gui` is set, ZeQualityMT opens its Tk interface to preview scores. Otherwise it runs headless, prints the JSON manifest to stdout, and writes `quality_manifest.json` in the current working directory. It also writes quality metadata (`ZMT_QS`, `ZMT_QBD`, etc.) into FITS headers when updates succeed.

### Lecropper

The `lecropper.py` tool is currently distributed as a Tk GUI only; launch it with `python lecropper.py` or via the GUI, as there is no documented headless command line.

## Français

La plupart des astrophotographes utilisent l'interface Qt, mais ZeMosaic propose aussi des entrées CLI pour l'automatisation : le worker réalise des runs sans interface graphique, et ZeQualityMT contrôle la qualité des master tiles avant d'assembler la mosaïque.

Le worker et ZeQualityMT lisent `zemosaic_config.json` pour retrouver les profils enregistrés par la GUI, ce qui permet de rejouer les mêmes réglages en script ; ZeQualityMT en profite aussi pour écrire `quality_manifest.json` avec les listes acceptées/rejetées et enrichir les en-têtes FITS.

### CLI du worker ZeMosaic (`zemosaic_worker.py`)

Utilisez cette commande depuis un script ou un ordonnanceur. La CLI reprend la même configuration JSON que la GUI écrit, ce qui permet de rejouer un profil enregistré.

```text
python -m zemosaic_worker INPUT_FOLDER OUTPUT_FOLDER [options]
```

| Option | Type / Défault | Description |
| --- | --- | --- |
| `input_folder` | chemin | Répertoire contenant les FITS originaux pour le run. |
| `output_folder` | chemin | Dossier de destination pour les master tiles et la mosaïque finale. |
| `--config` | chemin, optionnel | Charge un fichier JSON produit par la GUI et l’applique aux réglages par défaut. |
| `--coadd_use_memmap` | flag | Conserve les sommes et covariances sur disque via `numpy.memmap` pour économiser la RAM. |
| `--coadd_memmap_dir` | chemin | Dossier des blocs `.dat` memmap. |
| `--coadd_cleanup_memmap` | flag (défaut True) | Supprime les fichiers memmap une fois le run terminé. |
| `--no_auto_limit_frames` | flag | Désactive la limite automatique de raws par master tile (réservé aux experts). |
| `--assembly_process_workers` | int, défaut None | Force le nombre de processus dédiés à l’assemblage final (0 = auto). |
| `-W`, `--winsor-workers` | int, défaut None | Nombre de workers pour la réjection Winsorisée (1-16). |
| `--max-raw-per-master-tile` | int, défaut None | Cap le nombre de cadres par master tile (0 = automatique). |
| `--solver-settings` | chemin | Fichier JSON `SolverSettings` (par défaut `solver_settings.json`). |

Le worker charge automatiquement `zemosaic_config.json` (s’il existe) avant d’appliquer un `--config`. Le chemin `--solver-settings` permet de réutiliser les réglages solveur sauvegardés par la GUI ; sinon ZeMosaic appelle `SolverSettings.load_default()` et, en cas d’échec, instancie un nouvel objet.

### CLI ZeQualityMT (`zequalityMT.py`)

ZeQualityMT applique un gate de qualité aux master tiles, peut déplacer les rejects dans `rejected_by_quality` et annoter les entêtes FITS. Il écrit aussi `quality_manifest.json` avec la liste des fichiers acceptés et rejetés.

```text
python zequalityMT.py PATHS... [options]
```

| Option | Type / Défault | Description |
| --- | --- | --- |
| `paths` | fichiers ou dossiers | Master tiles ou dossiers de master tiles à analyser. |
| `--threshold` | float, 0.48 | Seuil de score au-dessus duquel les tiles sont rejetés. |
| `--edge-band` | int, 64 | Largeur (px) ignorée sur les bordures lors des mesures. |
| `--k-sigma` | float, 2.5 | Sigma de clipping utilisé pour calculer la qualité. |
| `--erode-px` | int, 3 | Nombre de pixels pour éroder le masque de rejet. |
| `--move-rejects` | flag | Déplace les fichiers rejetés dans `rejected_by_quality` sous le parent commun. |
| `--gui` | flag | Force l’interface Tk (nécessite Tkinter). |

Lorsqu’aucun `paths` n’est fourni ou que `--gui` est utilisé, ZeQualityMT affiche son interface Tk. Sinon, il fonctionne en mode ligne de commande, affiche le manifeste JSON sur stdout et écrit `quality_manifest.json` dans le dossier courant. Il inscrit également les métadonnées de qualité (`ZMT_QS`, `ZMT_QBD`, ... ) dans les en-têtes FITS si l’écriture réussit.

### Lecropper

L’outil `lecropper.py` est actuellement distribué comme une GUI Tk uniquement ; lancez-le via `python lecropper.py` ou depuis la GUI car il n’existe pas de rubrique CLI documentée.
