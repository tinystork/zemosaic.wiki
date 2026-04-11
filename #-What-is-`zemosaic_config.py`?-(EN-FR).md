## 🇬🇧 English

### 1) What is `zemosaic_config.py`?

`zemosaic_config.py` is the **configuration engine**.
It defines:

- the full default dictionary (`DEFAULT_CONFIG`),
- where config is stored (`get_config_path()`),
- how config is loaded/merged (`load_config()`),
- how config is saved (`save_config()`),
- normalization/coherence helpers (GPU flags, path aliases, ASTAP path normalization, etc.),
- a few environment-variable overrides.

It is code, not user data.

---

### 2) What is `zemosaic_config.json`?

`zemosaic_config.json` is the **persistent user/runtime state**.
It stores actual values for your machine/session choices (paths, toggles, processing options, UI state, etc.).

In this repo, the JSON is expected **next to** `zemosaic_config.py` (same script directory).

---

### 3) Effective priority order (who wins)

At runtime (`load_config()`), priority is:

1. `DEFAULT_CONFIG` from Python (base values),
2. values from `zemosaic_config.json` override defaults,
3. selected env vars override some loaded values (`ZEM_ALTALPHA_*`),
4. runtime normalization/synchronization may adjust final in-memory values.

So, simplified rule:

**Environment overrides > JSON > Python defaults**

with post-load normalization applied.

---

### 4) Important merge behaviors

- Missing JSON keys fall back to Python defaults.
- Unknown keys present in JSON are preserved in memory and re-saved (power-user keys are not dropped).
- On save, existing JSON is merged first, then incoming config overlays it.
- Known defaults are backfilled for forward compatibility.

---

### 5) Special cases you should know

- **GPU flags synchronization**: `use_gpu_phase5`, `stack_use_gpu`, `use_gpu_stack` are normalized to stay coherent.
- **Input/output aliases**: `input_dir` and `input_folder` are mirrored; same for `output_dir` / `output_folder`.
- **GUI backend**: forced to Qt in official runtime (`preferred_gui_backend="qt"`).
- **ASTAP paths**: invalid paths can be cleared and auto-detected defaults may be applied.
- **Resume key preservation**: save path has logic to avoid accidentally resetting a non-default existing `resume` value.

---

### 6) Practical guidance

- Edit JSON for persistent overrides.
- Edit Python defaults only when changing project-wide baseline behavior.
- Use env vars only for temporary/host-specific forcing (highest priority for those keys).

---

## 🇫🇷 Français

### 1) Rôle de `zemosaic_config.py`

`zemosaic_config.py` est le **moteur de configuration**.
Il contient:

- les valeurs par défaut (`DEFAULT_CONFIG`),
- le chemin du fichier config (`get_config_path()`),
- le chargement/fusion (`load_config()`),
- la sauvegarde (`save_config()`),
- les normalisations (flags GPU, alias de chemins, ASTAP, etc.),
- quelques overrides via variables d’environnement.

C’est du code, pas le stockage utilisateur.

---

### 2) Rôle de `zemosaic_config.json`

`zemosaic_config.json` est le **stockage persistant** des réglages effectifs.
Il garde les valeurs choisies (chemins, options de traitement, états UI, etc.).

Dans ce repo, ce JSON est attendu **dans le même dossier** que `zemosaic_config.py`.

---

### 3) Priorité effective (qui gagne)

Au chargement (`load_config()`), l’ordre est:

1. base = `DEFAULT_CONFIG` (Python),
2. `zemosaic_config.json` écrase les défauts,
3. certaines variables d’environnement écrasent ensuite (`ZEM_ALTALPHA_*`),
4. normalisations/synchronisations finales en mémoire.

Règle simple:

**Overrides environnement > JSON > défauts Python**

puis normalisation finale.

---

### 4) Comportements de fusion importants

- Si une clé manque dans JSON, fallback sur défaut Python.
- Les clés inconnues présentes dans JSON sont conservées (pas perdues au round-trip GUI/save).
- À la sauvegarde, l’ancien JSON est repris puis surchargé par les nouvelles valeurs.
- Les clés par défaut connues sont ajoutées si absentes (compatibilité future).

---

### 5) Cas particuliers à connaître

- **Synchronisation GPU**: cohérence entre `use_gpu_phase5`, `stack_use_gpu`, `use_gpu_stack`.
- **Alias input/output**: `input_dir` ↔ `input_folder`, `output_dir` ↔ `output_folder`.
- **Backend GUI**: forcé sur Qt en runtime officiel.
- **ASTAP**: chemins invalides nettoyés, auto-détection possible.
- **Clé `resume`**: logique de sauvegarde pour éviter un reset accidentel d’une valeur existante non par défaut.

---

### 6) Reco pratique

- Modifier JSON pour des overrides persistants.
- Modifier les défauts Python uniquement pour changer la baseline projet.
- Utiliser les variables d’environnement pour des forçages temporaires/spécifiques machine.

---