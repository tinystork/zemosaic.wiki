# ZeMosaic Qt Filter Window

## English

The filter dialog is launched from the main window’s `Filter.` button and lets you inspect raw frames before triggering ZeMosaic. It shows a preview, a live activity log, and controls for exclusions, WCS actions, and master tile grouping.

Inside the horizontal splitter the left pane keeps the preview canvas (Sky Preview / Coverage Map tabs plus the helper hint) while the right column stacks the toolbar, the distance/instrument controls, the activity log, the image tree, the WCS helpers, the option toggles, and the action buttons. This keeps the review/selection cycle focused so you can analyze, filter, and accept frames before returning to the main window.

### Preview area

The `Sky preview` group holds a canvas plus an optional coverage map tab. When ZeMosaic has a preview canvas, the tab widget displays `Sky Preview` and, when available, `Coverage Map`. Below the canvas the hint label tells you what to expect (e.g., which frames are currently highlighted).

### Toolbar

The toolbar above the controls keeps you informed and launches the scanning actions.

- The status label starts at `Ready - click Analyse to scan.` before `Analyse` is pressed; it is updated with scanning progress.
- The progress bar sits beside the status label and fills while the analysis runs.
- `Analyse` starts the frame scanner and WCS writer for the selected files.
- `Export CSV` dumps the current filter result to a CSV file to share with others.
- `Maximize` toggles the filter window between its normal size and a maximized state for detailed viewing.

### Exclusion by distance to center

The `Exclude by distance to center` group lets you drop frames far from the mosaic centre.

- `Distance (deg)` spin box selects a radius between 0.1° and 180°.
- `Exclude > X°` removes every row whose computed center is farther than the chosen radius.

### Instrument filter

The `Instrument filter` combo lists all instruments detected in the raw files. Choosing one keeps only exposures recorded with that instrument, so you can focus on a subset.

### Activity log

The activity log group contains a read-only text area that collects messages emitted by the filter process. The placeholder text explains that recent activity will appear there, and the buffer keeps up to 500 lines.

### Images (check to keep)

The tree under this header shows every frame with the columns `File`, `WCS`, and `Instrument`. The `Expand all` and `Collapse all` buttons let you open or close groups, and the tree itself prevents editing while allowing you to toggle each checkbox. A summary label above the select buttons reports how many items are kept so far.

### Selection shortcuts

The action row includes the summary label, `Select all`, and `Select none` buttons, letting you accept or reject every frame in one click.

### WCS / Master tile controls

This group contains a matrix of buttons, combos, and checkboxes for WCS and clustering.

- `Resolve missing WCS` uploads any frames missing a WCS to ASTAP or Astrometry.net.
- `Auto-organize Master Tiles` runs the helper module when it is available (`helpers_ready`). When the helper is missing, the button is disabled and shows a tooltip explaining that the worker module is needed.
- `Max ASTAP instances` is a combo that mirrors the ASTAP slider in the main GUI.
- `Draw group WCS outlines` toggles preview outlines for the detected groups.
- `Write WCS to file` enables writing the solved WCS back into the FITS.
- `Coverage-first clustering` forces the grouping to maximize coverage, which can exceed the pre-set max raws per tile.
- `Over-cap allowance (%)` defines how much coverage can be exceeded before the grouping is reconsidered.
- `Auto split by orientation` rebuilds groups when the orientation changes; use the `Orientation split (deg)` spin box to specify the threshold.
- `Enable ZeSupaDupStack (SDS)` turns on the SDS workflow for this run. The checkbox hooks into `_on_sds_toggled` and updates the preview automatically.

### Filter options

The `Filter options` box holds quick toggles.

- `Auto-group master tiles` requests automatic master tile organization before scanning.
- `Apply Seestar heuristics` gives priority to Seestar-specific defaults.
- `Scan subfolders (recursive)` includes every nested directory under the chosen input path; this checkbox calls `_on_scan_recursive_toggled` to refresh the scan.

### Dialog buttons

A standard dialog button box (OK and Cancel) sits at the bottom, accepting or dismissing the filter result.

## Français

Le dialogue de filtrage s’ouvre en cliquant sur le bouton `Filter.` de la fenêtre principale. Il permet d’inspecter les cadres bruts avant de lancer ZeMosaic, avec un aperçu, un journal d’activité et des contrôles d’exclusions, de WCS et de regroupement.

Dans ce split horizontal, le panneau de gauche garde la prévisualisation (les onglets `Sky Preview` / `Coverage Map` et le petit label d’aide) tandis que la colonne de droite liste la barre d’outils, les contrôles d’exclusion/instrument, le journal, l’arbre d’images, les helpers WCS, les options de filtrage et les boutons d’action. Cela concentre le cycle d’inspection et de sélection pour revenir à la fenêtre principale avec les bons cadres.

### Zone de prévisualisation

Le groupe `Sky preview` contient une toile et, lorsque la carte de couverture est disponible, un onglet `Coverage Map`. Le label d’indication sous les onglets rappelle ce qu’il faut observer (par exemple quels cadres sont surlignés).

### Barre d’outils

La barre d’outils en haut informe et déclenche les actions.

- Le label d’état affiche `Ready - click Analyse to scan.` avant d’appuyer sur `Analyse` et évolue pendant le scan.
- La barre de progression à côté du label suit l’analyse en cours.
- `Analyse` lance le scanner WCS pour les fichiers sélectionnés.
- `Export CSV` écrit les résultats actuels dans un fichier CSV pour le partage.
- `Maximize` bascule la fenêtre entre sa taille normale et un affichage maximisé pour l’inspection.

### Exclusion par distance au centre

Ce groupe permet d’écarter les cadres loin du centre de la mosaïque.

- La spinbox `Distance (deg)` choisit un rayon entre 0,1° et 180°.
- `Exclude > X°` supprime les lignes dont le centre dépasse le rayon choisi.

### Filtre instrument

La combo `Instrument filter` liste les instruments détectés. Sélectionner un instrument conserve uniquement ses exposures.

### Journal d’activité

La zone de texte en lecture seule recueille les messages du filtrage. Le texte fantôme explique que l’activité récente s’y affiche, et la mémoire tampon conserve jusqu’à 500 lignes.

### Images (cocher pour garder)

L’arbre liste chaque cadre avec les colonnes `File`, `WCS` et `Instrument`. Les boutons `Expand all` et `Collapse all` ouvrent ou ferment les groupes, et la sélection se fait uniquement par case à cocher. Un label de synthèse au-dessus des raccourcis indique combien d’éléments sont retenus.

### Raccourcis de sélection

La barre d’actions montre le label de synthèse ainsi que les boutons `Select all` et `Select none`, utiles pour accepter ou refuser tous les cadres d’un geste.

### Contrôles WCS / Master tile

Ce groupe matriciel propose boutons, combos et cases à cocher pour les actions WCS et de regroupement.

- `Resolve missing WCS` envoie les fichiers sans WCS vers ASTAP ou Astrometry.net.
- `Auto-organize Master Tiles` déclenche le module helper quand il est disponible (`helpers_ready`). S’il manque, le bouton est désactivé et un tooltip explique qu’il faut installer le worker module.
- `Max ASTAP instances` reprend le réglage ASTAP de l’interface principale.
- `Draw group WCS outlines` trace les contours des groupes sur l’aperçu.
- `Write WCS to file` écriture la solution dans les FITS.
- `Coverage-first clustering` priorise la couverture, quitte à dépasser le nombre max de raws par tile.
- `Over-cap allowance (%)` indique combien on peut dépasser la couverture avant de recalculer le regroupement.
- `Auto split by orientation` remanie les groupes quand l’orientation change ; utilisez la spinbox `Orientation split (deg)` pour régler le seuil.
- `Enable ZeSupaDupStack (SDS)` active la chaîne SDS pour ce filtrage. La case appelle `_on_sds_toggled` et rafraîchit l’aperçu.

### Options de filtrage

La boîte `Filter options` regroupe trois cases.

- `Auto-group master tiles` demande une organisation automatique préalable.
- `Apply Seestar heuristics` donne la priorité aux réglages Seestar.
- `Scan subfolders (recursive)` inclut tous les sous-dossiers ; cette case appelle `_on_scan_recursive_toggled`.

### Boutons du dialogue

Une boîte de dialogue standard (OK et Cancel) se trouve en bas pour valider ou annuler le filtrage.
