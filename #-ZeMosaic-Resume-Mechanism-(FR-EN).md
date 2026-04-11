
## 🇬🇧 English

## 1) Purpose

ZeMosaic resume is designed to avoid restarting from scratch after interruptions (manual stop, crash, partial artifact loss).
The core principle is:

- reuse what is still valid,
- rebuild only what is missing/incompatible/corrupted,
- keep invalidation local (never global because of one missing file).

This is especially important for large datasets where a full restart can cost many hours or days.

---

## 2) Resume strategy, from highest reusable level to lowest

Current target decision order is:

1. Final assembly checkpoint (Phase 5 checkpoint, then continue to save/output path),
2. Master tiles reuse (Phase 3 outputs, per-tile validation),
3. Stack/group plan reuse,
4. Phase 1 partial cache reuse (rebuild holes only),
5. Full recompute.

In short, ZeMosaic tries to resume from the most advanced valid stage.

---

## 3) State and manifests (`.zemosaic_state/`)

Resume metadata is stored in a dedicated state folder:

- `.zemosaic_state/run_state.json`
- `.zemosaic_state/phase1_manifest.json`
- `.zemosaic_state/stack_plan_manifest.json`
- `.zemosaic_state/master_tiles_manifest.json`
- `.zemosaic_state/final_assembly_manifest.json` (target architecture)
- `.zemosaic_state/phase5_manifest.json` (current implemented checkpoint path)

Current Phase 5 binary checkpoints (legacy/classic path) include:

- `.zemosaic_state/phase5_mosaic.npy`
- `.zemosaic_state/phase5_coverage.npy`
- `.zemosaic_state/phase5_alpha.npy`

These artifacts allow reusing final assembly buffers when compatible.

---

## 4) Compatibility checks (what must match)

A checkpoint/manifest is reusable only if compatibility checks pass (examples):

- run/input signature coherence,
- processing method coherence (for example final assembly method),
- expected counts and shapes,
- readable artifacts and per-stage integrity checks,
- for master tiles: per-tile validation (readable FITS, WCS/shape/alpha-coverage coherence as applicable).

If a check fails, ZeMosaic invalidates only that local item/stage and rebuilds it.

---

## 5) Local invalidation (non-negotiable behavior)

ZeMosaic resume follows strict locality:

- one missing/corrupted file must not invalidate everything,
- rebuild scope must remain minimal and targeted,
- valid upstream/downstream artifacts should be preserved whenever safe.

This is the key behavior that differentiates progressive resume from all-or-nothing resume.

---

## 6) Atomicity and safety rules

Resume state must be safe and explicit:

- manifests/checkpoints should be written atomically,
- a stage must not be marked completed before outputs are fully written and validated,
- interrupted writes must never be treated as valid completion.

Operationally, this prevents “false done” states after crashes or forced stops.

---

## 7) `resume=auto` behavior

With `resume=auto`, ZeMosaic attempts automatic reuse of compatible progress using manifests/checkpoints, then computes only what is needed.

Practical recommendation validated in operations:

- `resume=auto` is convenient and acceptable,
- use a distinct output directory per run series (K/L/M… style) to avoid ambiguous reuse contexts.

---

## 8) “Quit and Save Progress”

A dedicated **Quit and Save Progress** flow is implemented (priority milestone achieved):

- user-triggered clean stop,
- flushes/updates state so progress can be resumed safely,
- intended to avoid losing long-running progress when you must stop intentionally.

“Pause” semantics are tracked as a separate next-step milestone.

---

## 9) Current implementation status (important)

Implemented in the tracked mission:

- Phase 1 partial resume (hole rebuild instead of global purge),
- stack plan reuse with compatibility validation,
- master tiles reuse with per-tile validation,
- Quit and Save Progress,
- Phase 5 checkpoint save/reuse in legacy/classic path (`phase5_manifest` + `.npy` buffers).

Known scope note:

- Phase 4 grid may still be recomputed before Phase 5 checkpoint validation (cheap step),
- if Phase 5 checkpoint is valid, Phase 5 can be skipped and run proceeds to final save.

---

## 10) Troubleshooting quick guide

If resume does not trigger as expected:

1. Check that `.zemosaic_state/` exists in the run output,
2. verify checkpoint files are present and readable,
3. verify no signature/method mismatch was introduced,
4. inspect logs for explicit reuse/reject reasons,
5. retry with `resume=auto` in the same intended run context.

Typical rejection causes:

- changed input set/signature drift,
- changed assembly method/config compatibility break,
- missing/corrupted checkpoint buffer.

---

## 11) Operational best practices

- Keep `resume=auto` enabled for long jobs.
- Do not manually edit checkpoint/manifests unless debugging.
- Prefer clean stop via **Quit and Save Progress** instead of hard kill.
- Keep output folders organized by run generation to reduce ambiguity.
- Treat resume as deterministic reuse of validated artifacts, not blind cache reuse.

---

## 🇫🇷 Français

## 1) Objectif

Le mécanisme de resume ZeMosaic sert à éviter les redémarrages complets après interruption (arrêt manuel, crash, perte partielle d’artefacts).
Principe central:

- réutiliser ce qui est encore valide,
- reconstruire uniquement ce qui manque / est incompatible / corrompu,
- garder une invalidation locale (jamais globale pour un seul fichier manquant).

C’est crucial sur les gros jeux de données, où un restart complet peut coûter des heures ou des jours.

---

## 2) Stratégie de reprise, du niveau le plus haut au plus bas

Ordre cible de décision:

1. checkpoint d’assemblage final (checkpoint phase 5, puis reprise vers sauvegarde),
2. réutilisation des master tiles (sorties phase 3, validation tuile par tuile),
3. réutilisation du plan de stacks/groupes,
4. réutilisation partielle du cache phase 1 (reconstruction des trous uniquement),
5. recalcul complet.

En clair, ZeMosaic tente de repartir du niveau valide le plus avancé.

---

## 3) État et manifests (`.zemosaic_state/`)

Les métadonnées de reprise sont stockées dans un dossier d’état dédié:

- `.zemosaic_state/run_state.json`
- `.zemosaic_state/phase1_manifest.json`
- `.zemosaic_state/stack_plan_manifest.json`
- `.zemosaic_state/master_tiles_manifest.json`
- `.zemosaic_state/final_assembly_manifest.json` (architecture cible)
- `.zemosaic_state/phase5_manifest.json` (chemin de checkpoint actuellement implémenté)

Checkpoints binaires phase 5 (chemin legacy/classic):

- `.zemosaic_state/phase5_mosaic.npy`
- `.zemosaic_state/phase5_coverage.npy`
- `.zemosaic_state/phase5_alpha.npy`

Ces artefacts permettent de réutiliser les buffers d’assemblage final si compatibles.

---

## 4) Vérifications de compatibilité (ce qui doit matcher)

Un checkpoint/manifest n’est réutilisable que si les contrôles passent (exemples):

- cohérence de signature run/inputs,
- cohérence de méthode de traitement (ex: méthode d’assemblage final),
- cohérence des dimensions/comptages attendus,
- lisibilité des artefacts et intégrité par étape,
- pour les master tiles: validation par tuile (FITS lisible, WCS/shape/cohérence alpha-couverture selon le cas).

Si un contrôle échoue, ZeMosaic invalide uniquement l’élément/étape local(e) concerné(e) et reconstruit.

---

## 5) Invalidation locale (règle non négociable)

Le resume ZeMosaic suit une règle stricte de localité:

- un fichier manquant/corrompu ne doit pas invalider tout le pipeline,
- la reconstruction doit rester minimale et ciblée,
- les artefacts valides doivent être conservés dès que c’est sûr.

C’est le comportement clé qui distingue un resume progressif d’un resume “tout ou rien”.

---

## 6) Atomicité et règles de sûreté

L’état de reprise doit rester sûr et explicite:

- écriture atomique des manifests/checkpoints,
- une étape ne doit jamais être marquée “done” avant écriture complète + validation,
- une écriture interrompue ne doit jamais être considérée comme un succès valide.

But opérationnel: éviter les faux états “terminé” après crash ou arrêt forcé.

---

## 7) Comportement `resume=auto`

Avec `resume=auto`, ZeMosaic tente automatiquement de réutiliser la progression compatible via manifests/checkpoints, puis recalcule uniquement le nécessaire.

Recommandation pratique validée en usage:

- `resume=auto` est pratique et acceptable,
- utiliser un dossier de sortie distinct par série de runs (style K/L/M…) pour éviter les reprises ambiguës.

---

## 8) “Quit and Save Progress”

Un flux dédié **Quit and Save Progress** est implémenté (jalon prioritaire atteint):

- arrêt propre déclenché par l’utilisateur,
- flush/mise à jour de l’état de reprise,
- permet de stopper volontairement sans perdre la progression exploitable.

La sémantique “Pause” est suivie comme jalon suivant séparé.

---

## 9) État actuel de l’implémentation (important)

Implémenté dans la mission suivie:

- resume partiel phase 1 (rebuild des trous au lieu de purge globale),
- réutilisation du plan de stack avec validation de compatibilité,
- réutilisation des master tiles avec validation par tuile,
- Quit and Save Progress,
- sauvegarde/reprise checkpoint phase 5 en mode legacy/classic (`phase5_manifest` + buffers `.npy`).

Note de périmètre connue:

- la grille phase 4 peut encore être recalculée avant check du checkpoint phase 5 (coût faible),
- si checkpoint phase 5 valide, la phase 5 est sautée puis reprise vers sauvegarde finale.

---

## 10) Dépannage rapide

Si la reprise ne se déclenche pas comme prévu:

1. vérifier la présence de `.zemosaic_state/` dans la sortie du run,
2. vérifier la présence et la lisibilité des checkpoints,
3. vérifier qu’aucun mismatch de signature/méthode n’a été introduit,
4. lire les logs de rejet/réutilisation explicites,
5. relancer avec `resume=auto` dans le même contexte de run.

Causes classiques de rejet:

- jeu d’inputs modifié (signature drift),
- méthode d’assemblage/config changée (incompatibilité),
- checkpoint manquant/corrompu.

---

## 11) Bonnes pratiques d’exploitation

- Garder `resume=auto` actif pour les runs longs.
- Éviter l’édition manuelle des manifests/checkpoints (sauf debug).
- Préférer un arrêt propre via **Quit and Save Progress** plutôt qu’un kill brutal.
- Organiser les sorties par génération de run pour limiter les ambiguïtés.
- Considérer le resume comme une réutilisation déterministe d’artefacts validés, pas comme un cache aveugle.