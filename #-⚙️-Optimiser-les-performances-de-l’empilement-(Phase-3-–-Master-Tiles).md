
<img width="2300" height="256" alt="image" src="https://github.com/user-attachments/assets/8753d358-31ce-496e-8df5-9237a8e39203" />


## 🧠 Introduction

La **phase 3** de ZeMosaic correspond à l’alignement et à l’empilement des brutes à l’intérieur de chaque groupe (stack Seestar, par exemple).  
C’est la phase la plus consommatrice en ressources, car elle combine lecture disque, traitement mathématique intensif et gestion mémoire.

Trois paramètres contrôlent son comportement :

| Paramètre | Rôle principal |
|------------|----------------|
| **Processing Threads** | Nombre de threads CPU utilisés pour distribuer les tâches |
| **Winsor worker limit** | Nombre maximum de sous-processus (workers) en parallèle |
| **Winsor frames per pass** | Taille des lots de frames traitées simultanément dans le filtre Winsorized Sigma Clip |

---

## ⚙️ Détail des paramètres

### 🧩 Processing Threads
- `0` = automatique (ZeMosaic utilise ~50-75 % des cœurs disponibles).
- Tu peux fixer manuellement 6–8 sur un CPU 12 threads pour laisser de la marge au GUI et au système.

### 🧩 Winsor worker limit
Nombre maximal de sous-processus parallèles lors de la phase 3.  
Chaque *worker* empile un groupe d’images.

- 1–2 : faible charge mémoire, plus lent.  
- 6–14 : optimum sur CPU multicœur (valeur par défaut : 14).  
- >14 : utile seulement sur stations ≥ 64 Go RAM + NVMe rapide.

💡 **Consommation mémoire approximative**  
> ~25 Mo × `frames_per_pass` × nombre de workers  
> (pour des frames Seestar RGB 1920×1080 float32)

### 🧩 Winsor frames per pass
Taille des sous-lots traités à la fois par le moteur Winsorized Sigma Clip.  
Chaque passe calcule les statistiques et cumule les moyennes pondérées ; le résultat final reste identique quelle que soit la taille du lot.

| Frames / pass | RAM / worker | Vitesse | Qualité | Usage recommandé |
|---------------:|--------------:|---------:|---------:|----------------:|
| 256 | ~12 Go | ++ | ✅ | Stations ≥ 64 Go |
| 100 | ~4.7 Go | = | ✅ | Bon équilibre |
| 64 ⭐ | ~3 Go | = | ✅ | Idéal pour 32–64 Go |
| 32 | ~1.5 Go | – | ✅ | Optimisé RAM moyenne |
| 10 ⭐ | ~0.5 Go | – – | ✅ | Ultra stable, parfait pour laptops |

➡️ La qualité du stack reste **identique** quelle que soit la taille de lot ; seule la vitesse change.  
➡️ Plus le lot est petit, plus le moteur peut lancer de workers en parallèle (meilleure utilisation CPU).

---

## 🚀 Profils conseillés

| Configuration | Threads | Winsor limit | Frames / pass | Commentaire |
|----------------|----------:|--------------:|----------------:|-------------|
| 💻 Laptop 32 Go / SSD NVMe | 0 | 12–14 | **10–32** | Meilleur compromis stabilité / parallélisme |
| 🖥️ PC 64 Go / NVMe | 0 | 14 | 64 | Très bon équilibre global |
| 🧠 Workstation 128 Go / GPU | 0 | 16 | 100–256 | Vitesse maximale |
| 🪶 Mini-PC 16 Go | 0 | 8–10 | 8–16 | RAM limitée, mais stable |

---

## 📊 Lecture du log et interprétation

ZeMosaic ajuste dynamiquement le nombre de workers selon la mémoire disponible.  
Ces lignes du log te disent pourquoi :

RAM_CAP: Phase 3 workers 4 -> 1 (frames/pass=100, per-job~4746.1MB)
WORKERS_PHASE3: Utilisation de 1 worker(s). (Base: 12, Ratio 50%, Groupes: 63)


**Signification :**
- Le moteur avait prévu 4 workers (50 % des 12 threads).
- Chaque job consomme ~4.7 Go → seulement 1 possible dans 8 Go RAM libre.
- Pour débloquer le parallélisme, il faut baisser `frames_per_pass`.

✅ Solution : descendre à **64** ou **32** (voire **10**) → 2–3 workers au lieu d’un.

---

## 🧮 Exemples mémoire – Seestar S50 (1920×1080 RGB float32)

| Frames / pass | RAM approx. / worker | Workers possibles (32 Go RAM) |
|---------------:|----------------------:|----------------:|
| 256 | 12 Go | 1 |
| 100 | 4.7 Go | 1 |
| 64 | 3 Go | 2 |
| 32 | 1.5 Go | 3 |
| 10 | 0.5 Go | 4–5 |

---

## ⚙️ Conseils pratiques

- **Préférence** : plusieurs passes stables > une seule très grande.  
- **Disque NVMe local** pour le *memmap*, jamais un disque USB.  
- **Phase 3 sous Windows** : limitée à 4 workers max (sécurité I/O).  
- Vérifie les messages `IO_ADAPT` / `RAM_CAP` / `WORKERS_PHASE3` dans le log pour comprendre les caps.  
- Ajuste toujours après un test court (10 min d’empilement suffisent à calibrer).

---

## 📘 Résumé pour ton setup (Tinystork)

| Paramètre | Valeur recommandée | Justification |
|------------|------------------:|---------------|
| Threads | 0 (auto) | équilibre CPU/GUI |
| Winsor limit | 14 | plein usage CPU |
| Winsor frames per pass | **10 – 32** | meilleur compromis 32 Go RAM |
| Max raw per master tile | 0 | auto-cap activé |
| Memmap folder | sur SSD NVMe | vitesse I/O |
| Delete *.dat | ✅ | nettoyage post-run |

> 🧠 *“Plus de passes, même résultat — mais moins de crashs !”*

---

© 2025 Tinystork & J.A.R.V.I.S. — *Grands Maîtres du Ciselage de Code* 🪓✨  
