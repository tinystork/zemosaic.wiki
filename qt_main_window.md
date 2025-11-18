# ZeMosaic Qt Main Window

## English

ZeMosaic's Qt main window keeps the hierarchical mosaic workflow inside one window. Tabs separate solver, system, advanced, skin, and language settings, while the Main tab plus the logging area handle the everyday job setup and live status.

Each tab mirrors a stage in the workflow: the Main tab pinches all folders, clustering, and instrument heuristics into the left column of a two-panel splitter while ongoing assembly, inter-tile, and anchor controls live on the right, and the other tabs let you tweak solvers, system resources, skin, and language without hunting through nested dialogs. The logging area below the tabs keeps you informed of progress and lets you pause or stop the worker when needed.

### Main tab

The Main tab presents a two-column splitter. The left column gathers folders, clustering, and instrument/Seestar heuristics; the right column hosts the final assembly stack and the intertile, center-out, and post-stack groups that refine the photometry before the run.

#### Folders

- `Input folder`: Browse to the directory that contains the raw FITS inputs for this job. The scanner and solver pull files from here.
- `Output folder`: Master tiles, super-tiles, and the final mosaic are written into this location.
- `Global WCS output path`: Optionally point to a FITS file where the unified WCS is saved. Leave blank unless you need a standalone WCS file.

#### Mosaic / clustering

Tweak how frames are aggregated into master tiles.

- `Cluster threshold`: Raises the threshold to merge more frames per cluster (default 0.05); lower it to keep tighter groups when your frames are sparse.
- `Target groups`: Hint for how many clusters to aim for; zero lets ZeMosaic pick the number automatically.
- `Orientation split (°)`: Split master tiles when the telescope rotated by more than this angle (default 0°).

##### Phase 4.5 / Super-tiles

This section (when visible) blends adjacent master tiles into “super-tiles.”

- `Enable inter-master merge`: Let ZeMosaic create super-tiles that combine several master tiles.
- `Overlap = (%)`: Minimum overlap for two master tiles to merge; 60% is typical.
- `Stack method`: Pick `Winsorized` (default), `Mean`, or `Median` stacking for the super-tiles.
- `Minimum group size` / `Maximum group size`: Only merge when a group contains between these numbers of master tiles.
- `Memmap policy`: `Auto` chooses the fastest strategy, `Always` forces disk-backed arrays, `Never` keeps data in RAM.
- `Local scale`: Choose `Final scale` for the mosaic’s resolution or `Native scale` to keep the source pixel size.
- `Intra-group photometry` / `Inter-super photometry`: Match photometry inside each group or between super-tiles.
- `Photometry clip σ`: How aggressively to reject photometry outliers when merging.

#### Instrument / Seestar

Instrument heuristics help ZeMosaic adapt to Seestar runs.

- `Auto-detect Seestar frames`: Let ZeMosaic guess Seestar exposures from headers.
- `Force Seestar workflow`: Always treat the run as Seestar data, even if the auto-detect misses it.
- `Enable SDS mode by default`: ZeSupaDupStack works best on dense Seestar surveys; enable this checkbox to prepare for SDS every time.
- `SDS coverage threshold`: Set the minimum coverage fraction that triggers SDS preparation.

#### Final assembly & output

The right column focuses on output assembly, concurrency limits, and Winsorized rejection.

- `Assembly method`: Choose `Reproject co-add` (default) or `Incremental assembly` when you want new data to append to an existing mosaic.
- `Match background in final mosaic`: Run background matching between master tiles before writing the mosaic.
- `Save final mosaic as uint16`: Force 16-bit output; watch out for clipping on deep exposures.
- `Legacy RGB cube layout`: Emit the older cube layout for compatibility with pre-existing scripts.
- `Force incremental feather parity`: Keep feathering behavior consistent between runs.
- `Auto-limit frames per master tile`: When enabled, ZeMosaic automatically caps frames per tile to avoid overload.
- `Processing Threads`: Zero makes ZeMosaic pick a default (~2× CPU cores); otherwise set a fixed number.
- `Assembly workers (0 = auto)`: Override the number of processes dedicated to the final coadd.
- `Winsor max frames / pass` and `Winsor worker limit`: Tune how many frames/worker are processed during Winsorized rejection; keep defaults unless you see memory pressure.
- `Max raw frames per master tile`: Hard cap the number of raws per tile; set 0 to accept ZeMosaic’s default.

##### Intertile blending

The `Intertile blending` box sits under the general group and adjusts how tiles match each other.

- `Photometric match between tiles`: Enable photometry matching along tile edges.
- `Auto-adjust intertile parameters`: Let ZeMosaic tweak the blending knobs based on the data.
- `Preview size (px)`: Size in pixels for the preview of the intertile blend.
- `Minimum overlap`: Minimum fractional overlap between tiles before ZeMosaic considers matching them.
- `Sky percentile range`: Two numbers define the sky samples used for photometry (default [30%, 70%]).
- `Robust clip σ`: Sigma used to clip outliers when computing sky backgrounds.
- `Global recenter after stacking`: Force a global recenter step at tile level.
- `Recenter clip range`: Clip range applied during the recenter step.

##### Center-out normalization

Center-out normalization tries to lock the photometry to a central anchor.

- `Enable center-out normalization`: Toggle the entire algorithm on.
- `Preview size (px)`: Thumbnail size used for preview and anchor calculations.
- `Minimum overlap fraction`: How much overlap two regions must share to be considered (0.03 default).
- `Sky percentile range`: Controls the sky values used when measuring normalization factors (default [25%, 60%]).
- `Robust clip σ`: Clipping sigma applied to sky samples.
- `Anchor mode`: `Auto central quality` targets the best central master tile, while `Central only` locks to the tile in the detector center.
- `Anchor probe limit`: Number of tiles tested to find the best anchor.
- `Anchor span range` / `Anchor median clip σ`: Range of brightness spans to consider and the clipping applied when evaluating anchors.

##### Post-stack anchor review

This section reruns a final check after stacking.

- `Enable post-stack review`: Run the anchor review after the stack completes.
- `Probe limit`: How many tiles to probe when evaluating improvements.
- `Span range`: Range of spans considered for the review.
- `Median clip σ`: Sigma used to clip the photometry differences.
- `Min. improvement`: Minimum relative improvement before the review accepts the adjustment.
- `Use overlap affine adjustment`: Apply an affine tweak to overlapping regions when moving anchors.

### Logging & Run controls

Below the tabs a logging / progress group keeps you posted while command buttons sit in a row.

- The `Logging level` combo controls how much verbosity is emitted. Use `Info` for normal runs and `Debug` only when troubleshooting.
- The progress bar with ETA, elapsed time, tile counter, files remaining, and current phase lets you follow what ZeMosaic is doing.
- The text area collects log messages emitted by the worker.
- The command row has three buttons:
  - `Filter.` opens the filter dialog (see the filter window documentation) to prune raw frames before launching ZeMosaic.
  - `Start` begins the worker run with the current settings.
  - `Stop` tries to cancel the worker politely; use it when the run stalls.

### Solver tab

Pick the solver and tweak solver-specific defaults.

- The `Preferred solver` combo lets you choose between `ASTAP (recommended)`, `Astrometry.net`, `ANSVR (local server)`, or `None (WCS already present)`. ASTAP is the fastest built-in option, while Astrometry.net uses the online service and ANSVR talks to a local mirror. Choose `None` only when every FITS already contains a reliable WCS.
- `ASTAP configuration`: Fill in the ASTAP executable path and its data directory so ZeMosaic can launch it. `Default search radius`, `Default downsample`, `Default sensitivity`, and `Max ASTAP instances` define how ASTAP scans frames; leave them at defaults unless you need finer control.
- `Astrometry.net configuration`: Provide an API key if you rely on the online service, and pick a `Timeout (s)` plus `Blind-solve downsample`.
- `ANSVR notes`: A reminder that ANSVR requires a running local Astrometry.net server.
- When `None (WCS already present)` is selected a hint reminds you ZeMosaic will skip all plate solving.

### System tab

Control memory and acceleration settings.

- `System resources & cache`: Turn on `Use memory-mapped coadd intermediates` to keep large arrays on disk, and `Clean up memmap files after run` to delete them afterward. `Memmap directory` points to the desired disk. `Cache retention` lets you keep intermediate caches between runs or clear them per tile or at the run end.
- `GPU and acceleration`: Enable `Use GPU acceleration when available` to offload phase 5 to an NVIDIA GPU. The `GPU selector` lists detected devices; leave it blank to let ZeMosaic pick the first GPU. Only enable GPU acceleration if your drivers are stable; otherwise stick to the CPU.

### Advanced tab

Advanced controls live under this tab.

- `Master tile crop`: `Apply master tile crop` trims the edges of each master tile; `Crop percent per edge` sets how many percent of pixels are removed.
- `Quality crop`: `Enable quality crop` removes lower-quality bands along the tile edges. Adjust `Band width (px)`, `K-sigma`, `Minimum run`, and `Margin (px)` to define how aggressive the trimming is. `Follow signal when cropping` keeps the crop aligned with the brightest area.
- `Alt-Az cleanup`: `Enable Alt-Az cleanup` finds and masks the high-frequency trails that often appear in Alt-Az mounts. `Margin (%)`, `Decay`, and `Convert Alt-Az gaps to NaN` control how that mask grows.
- `Master tile quality gate`: `Enable quality gate` runs a ZeQualityMT pass on each master tile. You can `Move rejected frames to subfolder`, set the `Threshold`, the `Edge band (px)`, the `K-sigma` rejection, and the `Erode (px)` growth. This is safe to leave on when you want the GUI to trim bad tiles automatically.
- `Two-pass coverage renormalization`: `Enable two-pass coverage renormalization` to run a second pass that flattens coverage. `Sigma radius (px)` and the `Gain clip range` pair define the sigma and gain limits used during the normalization.
- `Stacking Options (Master Tiles)`: Pick the `Normalization method` (`Linear Fit` is the default because it targets sky backgrounds), the `Weighting method` (`Noise Variance` balances exposures), and the `Rejection algorithm` (`Winsorized Sigma Clip` is the default). Use `Kappa Low` and `Kappa High` to adjust sigma clipping aggressiveness. `Winsorized limits` are two numbers (low/high) that trim the outliers; they default to 0.05/0.05 and should rarely be changed unless you understand which samples are being dropped.

### Skin tab

Choose how the UI looks.

- `Theme mode` offers `System default`, `Dark`, or `Light`; the selection is stored in `qt_theme_mode`.
- `Preferred backend` switches between `Classic Tk GUI (stable)` and the Qt preview. Changes take effect the next time you restart ZeMosaic.

### Language tab

Pick the interface language. The combo lists detected locale files (English, French, etc.), and the selection is saved so the classic Tk GUI uses the same language as the Qt UI.

## Français

La fenêtre principale Qt de ZeMosaic rassemble tout le flux de travail hiérarchique dans une seule fenêtre. Les onglets séparent les réglages du solveur, du système, de l’onglet avancé, du skin et de la langue, tandis que l’onglet principal et la zone de journalisation organisent la préparation quotidienne et le suivi en temps réel.

Chaque onglet suit une étape du workflow : l’onglet principal positionne sur une double colonne à gauche les dossiers, le clustering et les heuristiques instrumentales, et à droite l’assemblage final, les réglages inter-tuile et les revues post-stack ; les autres onglets déposent les préférences solveur, système, skin et langue. La zone de log située en dessous relaye la progression et permet de mettre en pause ou d’arrêter la course si nécessaire.

### Onglet principal

L’onglet principal expose un séparateur à deux colonnes. La colonne de gauche regroupe dossiers, clustering et heuristiques instrumentales/Seestar ; la colonne de droite contient l’assemblage final ainsi que les cadres Intertile, Centre-vers-ext et Relecture post-stack qui affinent la photométrie avant le lancement.

#### Dossiers

- `Dossier d’entrée` : Sélectionnez le répertoire contenant les FITS bruts de cette session. Le scanner et le solveur y puisent les fichiers.
- `Dossier de sortie` : Master tiles, super-tuiles et mosaïque finale seront écrits ici.
- `Chemin de sortie WCS global` : Optionnel, indique un fichier FITS où sauvegarder la solution WCS globale; laissez vide si vous n’en avez pas besoin.

#### Mosaïque / regroupement

Ajustez la façon dont les cadres sont regroupés en master tiles.

- `Seuil de regroupement` : Augmentez ce seuil pour fusionner davantage de cadres par groupe (par défaut 0,05) ; diminuez-le pour rester strict sur la proximité des frames.
- `Groupes cibles` : Indiquez un nombre visé de groupes ; zéro laisse ZeMosaic choisir automatiquement.
- `Découpage orientation (°)` : Sépare les master tiles quand la rotation entre prises dépasse cette valeur (0° par défaut).

##### Phase 4.5 / Super-tuiles

Cette section (visible selon la version) fusionne les master tiles voisines en « super-tuiles ».

- `Activer la fusion inter-master` : Permet la création de super-tuiles regroupant plusieurs master tiles.
- `Chevauchement = (%)` : Pourcentage minimum de recouvrement requis pour fusionner deux master tiles ; 60 % est un bon point de départ.
- `Méthode d’empilement` : Choisissez `Winsorisée` (par défaut), `Moyenne` ou `Médiane`.
- `Taille minimale / maximale de groupe` : Les fusions n’ont lieu que si un groupe contient un nombre de master tiles compris entre ces bornes.
- `Politique de memmap` : `Auto` choisit la stratégie la plus rapide, `Always` force l’usage du disque, `Never` garde les données en RAM.
- `Échelle locale` : `Échelle finale` privilégie la résolution de la mosaïque finale ; `Échelle native` conserve la taille native des sources.
- `Photométrie intra-groupe` / `Photométrie inter-super` : Activez le recalage photométrique à l’intérieur des groupes ou entre les super-tuiles.
- `σ de clip photométrique` : Règle l’agressivité de la suppression des écarts extrêmes.

#### Instrument / Seestar

Les heuristiques instrumentales adaptent ZeMosaic aux données Seestar.

- `Détection automatique des cadres Seestar` : Permet à ZeMosaic de reconnaître les exposures Seestar.
- `Forcer le flux Seestar` : Applique systématiquement les ajustements Seestar, même si la détection échoue.
- `Activer le mode SDS par défaut` : Le mode ZeSupaDupStack (SDS) s’active pour les grands jeux de données Seestar.
- `Seuil de couverture SDS` : Fraction minimale de couverture nécessaire pour déclencher SDS.

#### Assemblage final & sortie

La colonne de droite s’occupe de l’assemblage, des limites de concurrence et de la réjection Winsorisée.

- `Méthode d’assemblage` : Choisissez `Reproject co-add` (par défaut) ou `Assemblage incrémental` pour ajouter des données sur une mosaïque existante.
- `Harmoniser le fond dans la mosaïque finale` : Aligne les fonds des master tiles avant l’écriture.
- `Enregistrer la mosaïque finale en uint16` : Force la sortie sur 16 bits ; attention au clipping sur les brutes profondes.
- `Disposition RGB héritée` : Génère la mise en cube ancienne pour les pipelines existants.
- `Forcer la parité du feathering incrémental` : Maintient un comportement constant entre les runs.
- `Limiter automatiquement les cadres par master tile` : Active un plafond automatique de frames par tile pour éviter les surcharges.
- `Threads de traitement` : 0 laisse ZeMosaic choisir (~2× cœurs CPU) ; autrement, forcez un nombre.
- `Travailleurs d’assemblage (0 = auto)` : Remplace le nombre de processus utilisés pour le coadd final.
- `Max de frames Winsor / passe` et `Limite de workers Winsor` : Ajustent le traitement des blocs de réjection Winsorisée ; laissez les valeurs par défaut sauf en cas de problèmes mémoire.
- `Nombre maximal de raws par master tile` : Plafonne le nombre de cadres par tile ; 0 réactive la valeur interne.

##### Fusion inter-tuile

Le bloc `Fusion inter-tuile` ajuste la concordance entre tuiles.

- `Appairage photométrique entre tuiles` : Active le recalage des photométries le long des joints.
- `Ajuster automatiquement les paramètres inter-tuile` : Laisse ZeMosaic choisir les valeurs d’intertile selon les données.
- `Taille d’aperçu (px)` : Dimension du canevas de prévisualisation.
- `Chevauchement minimum` : Recouvrement fractionnaire requis avant de tenter l’appairage.
- `Intervalle de percentiles du ciel` : Deux valeurs définissent les échantillons de ciel (par défaut [30 %, 70 %]).
- `σ de clip robuste` : Sigma pour exclure les valeurs aberrantes lors du calcul du ciel.
- `Recentrage global après empilement` : Force une étape de recentrage après l’empilement.
- `Intervalle de clip du recentrage` : Clipping appliqué pendant le recentrage.

##### Normalisation centre-vers-ext

La normalisation centre-vers-ext tente de caler la photométrie sur un pivot central.

- `Activer la normalisation centre-vers-ext` : Active ou désactive l’algorithme.
- `Taille d’aperçu (px)` : Taille des vignettes utilisées pour l’ancrage et les aperçus.
- `Fraction d’overlap minimale` : Pourcentage requis entre deux zones (0,03 par défaut).
- `Intervalle de percentiles du ciel` : Définit les valeurs de ciel utilisées (par défaut [25 %, 60 %]).
- `σ de clip robuste` : Sigma pour filtrer les échantillons de ciel.
- `Mode d’ancrage` : `Qualité centrale automatique` vise la meilleure tile centrale ; `Central uniquement` fixe l’ancre au centre du détecteur.
- `Limite de sondage des ancrages` : Nombre de tiles examinées pour trouver l’ancre.
- `Intervalle de spans des ancrages` / `σ de clip médian des ancrages` : Plage de luminosité testée et clipping appliqué à l’évaluation.

##### Relecture post-stack

Ce bloc relance un contrôle final après l’empilement.

- `Activer la relecture post-stack` : Lance la relecture des ancres une fois l’empilement terminé.
- `Limite de sondage` : Nombre de tiles sondées pour détecter les améliorations.
- `Intervalle de spans` : Plage de spans couverte par la relecture.
- `σ de clip médian` : Sigma utilisé pour éliminer les écarts photométriques.
- `Amélioration minimale` : Seuil relatif d’amélioration avant que la correction soit acceptée.
- `Utiliser l’ajustement affine des recouvrements` : Applique une transformation affine aux zones qui se chevauchent lors du déplacement d’ancres.

### Journalisation et commandes

Sous les onglets, un bloc de journalisation/progrès donne un retour pendant que des boutons de commande se trouvent sur une ligne.

- Le combo `Niveau de journalisation` règle la quantité de verbosité. Choisissez `Info` pour les runs normaux et `Debug` uniquement en dépannage.
- La barre de progression, avec ETA, temps écoulé, compteur de tiles, fichiers restants et phase en cours, informe sur l’avancement.
- La zone de texte recueille les messages générés par le worker.
- La ligne de commandes comprend trois boutons :
  - `Filter.` ouvre la fenêtre de filtrage pour trier les cadres avant de lancer ZeMosaic.
  - `Start` lance le worker avec les réglages actuels.
  - `Stop` tente d’interrompre proprement le worker ; utilisez-le quand l’exécution ne progresse plus.

### Onglet Solveur

Choisissez le solveur et ajustez ses valeurs par défaut.

- Le combo `Solveur préféré` propose `ASTAP (recommandé)`, `Astrometry.net`, `ANSVR (serveur local)` ou `None (WCS déjà présent)`. ASTAP est le plus rapide intégré, Astrometry.net utilise le service en ligne, ANSVR parle à un miroir local. Sélectionnez `None` uniquement lorsque chaque FITS contient déjà un WCS fiable.
- `Configuration ASTAP` : Indiquez le chemin de l’exécutable et le dossier de données pour que ZeMosaic puisse lancer ASTAP. Les valeurs `Rayon de recherche par défaut`, `Sous-échantillonnage par défaut`, `Sensibilité par défaut` et `Instances ASTAP max` déterminent comment ASTAP parcourt les cadres ; laissez-les par défaut sauf besoin précis.
- `Configuration Astrometry.net` : Fournissez une clé API si vous comptez sur le service en ligne, et choisissez un `Timeout (s)` et un `Blind-solve downsample`.
- `Notes ANSVR` : Rappelle qu’ANSVR exige un serveur Astrometry.net local en fonctionnement.
- Lorsque `None (WCS déjà présent)` est choisi, un message indique que ZeMosaic sautera toute phase de solving.

### Onglet Système

Gérez la mémoire et l’accélération.

- `Ressources système & cache` : Activez `Utiliser des intermédiaires coadd en mémoire-mappée` pour déporter les tableaux volumineux sur disque, et `Nettoyer les fichiers memmap après l’exécution` pour les supprimer ensuite. `Répertoire memmap` désigne le disque à utiliser. `Rétention des caches` permet de conserver ou libérer les caches entre les runs ou à la fin d’une passe.
- `GPU et accélération` : Cochez `Utiliser l’accélération GPU quand elle est disponible` pour déporter la phase 5 vers un GPU NVIDIA. Le combo `Sélecteur GPU` liste les périphériques détectés ; laissez-le vide pour que ZeMosaic choisisse le premier. N’activez le GPU que si vos pilotes sont stables, autrement restez sur CPU.

### Onglet Avancé

Les réglages avancés se trouvent dans cet onglet.

- `Découpe de la tuile maîtresse` : `Appliquer la découpe des master tiles` supprime une bordure de chacun ; `Pourcentage de découpe par bord` règle la largeur de la bande supprimée.
- `Découpe de qualité` : `Activer la découpe de qualité` élimine les bandes moins fiables au bord. Ajustez `Largeur de la bande (px)`, `K-sigma`, `Longueur min` et `Marge (px)` pour contrôler l’agressivité. `Suivre le signal lors de la découpe` maintient la découpe centrée sur la zone lumineuse.
- `Nettoyage Alt-Az` : `Activer le nettoyage Alt-Az` détecte et masque les traînées typiques des montures Alt-Az. `Marge (%)`, `Décroissance`, `Convertir les trous Alt-Az en NaN` gouvernent la forme du masque.
- `Portail de qualité des master tiles` : `Activer le portail de qualité` exécute une passe ZeQualityMT sur chaque master tile. Vous pouvez `déplacer les cadres rejetés vers un sous-dossier`, régler le `Seuil`, la `Bande d’arête (px)`, le rejet `K-sigma` et l’`Érode (px)` pour étendre la zone rejetée. Laisser cette option cochée est sûr si vous souhaitez que l’interface élimine automatiquement les tiles de mauvaise qualité.
- `Renormalisation de couverture en deux passes` : `Activer la renormalisation en deux passes` applique une deuxième passe qui homogénéise la couverture. `Rayon σ (px)` et la `Plage de clip de gain` définissent les limites appliquées pendant cette étape.
- `Options de stacking (Master Tiles)` : Choisissez la `Méthode de normalisation` (`Linear Fit` est la valeur par défaut car elle cible les fonds de ciel), la `Méthode de pondération` (`Noise Variance` pondère par l’inverse de la variance), et l’`Algorithme de rejet` (`Winsorized Sigma Clip` par défaut). `Kappa bas` et `Kappa haut` modulent la rigidité du clipping sigma. `Limites Winsorisées` sont deux valeurs (bas/haut) qui tronquent les valeurs extrêmes ; elles sont initialement réglées sur 0,05/0,05 et ne doivent être modifiées que si vous savez quelles données sont supprimées.

### Onglet Skin

Définissez l’apparence de l’interface.

- `Mode du thème` propose `Par défaut système`, `Sombre`, ou `Clair` ; la sélection est enregistrée dans `qt_theme_mode`.
- `Backend préféré` bascule entre la `GUI Tk classique (stable)` et l’aperçu Qt. Le changement prend effet au prochain lancement de ZeMosaic.

### Onglet Langue

Choisissez la langue de l’interface. La liste propose les fichiers de locale détectés (anglais, français, etc.), et le choix est mémorisé pour que la GUI Tk traditionnelle parle la même langue.
