ZeMosaic n’utilise le GPU **qu’à la Phase 5** (*Reproject & Coadd*), où il s’appuie sur **CuPy** pour la rééchantillonnage, la fusion et la normalisation photométrique.  
Toutes les phases précédentes (alignement, empilement, rognage, normalisation) restent **calculées sur CPU** pour garantir précision et compatibilité.

---

### 🧩 1. Quand le GPU est réellement utilisé

Le GPU s’active uniquement quand ces lignes apparaissent dans le log :
[INFO] Phase 5: Final assembly via Reproject & Coadd
[INFO] Using GPU backend (CuPy) for reproject_and_coadd_impl

Avant cela, le traitement repose entièrement sur le CPU.

---

### 🧩 2. Pourquoi l’utilisation GPU semble faible

| Cause | Explication |
|-------|--------------|
| **Petites charges de travail** | Chaque tuile maîtresse fait environ 1500×1000 px — trop petit pour saturer des milliers de cœurs CUDA. |
| **Pauses d’E/S** | Entre chaque noyau GPU, ZeMosaic charge des fichiers FITS ; même sur un SSD rapide, cela interrompt les calculs. |
| **Transferts CPU↔GPU** | Les tableaux passent souvent de NumPy (CPU) à CuPy (GPU), ajoutant de la latence PCIe. |
| **Bascule automatique vers CPU** | Si la VRAM libre < 75 % du besoin estimé, ZeMosaic repasse en CPU pour éviter les erreurs mémoire. |
| **Ordonnanceur Windows** | Le planificateur GPU de Windows privilégie de courtes rafales de calcul plutôt qu’une charge continue. |

Résultat typique :  
- 10–30 % de charge GPU sur une mosaïque normale  
- jusqu’à 40–70 % sur de grandes mosaïques avec renormalisation en deux passes  

➡️ C’est **un comportement normal**, pas une anomalie.

---

### 🧩 3. Impact de la vitesse du disque

Le débit du disque influence surtout la **latence**, pas la puissance brute.  
Si les tuiles ou le dossier *memmap* sont sur un **disque USB**, le GPU attend les lectures.  
Place toujours le dossier temporaire et *memmap* sur un **SSD NVMe local**.

> **Bon réflexe :**  
> - `Dossier Memmap` → choisis un chemin local comme `C:\Astro\_temp_memmap`  
> - Évite `F:` ou tout support amovible.

---

### 🧩 4. Comment maximiser l’efficacité GPU

1. ✅ Utilise un **SSD NVMe local** pour les fichiers temporaires et memmap.  
2. ✅ Active **“Use NVIDIA GPU for Phase 5”** dans le GUI.  
3. ✅ Active **“Two-pass coverage-based renormalization”** — cela lance deux noyaux CuPy consécutifs.  
4. ✅ Libère de la **VRAM (≥ 6 Go)** avant de démarrer la mosaïque.  
5. ⚙️ **Les grandes mosaïques** saturent mieux le GPU.  
6. ⚙️ *(Avancé)* : fusionner plusieurs tuiles avant reprojection densifie les calculs CuPy.

---

### 🔁 Schéma CPU ↔ GPU ↔ Disque — Vue d’ensemble du pipeline

**ASCII (compatible partout)**  
```text
        ┌─────────────────────────── PHASE 1–3 ───────────────────────────┐
        │                                                                 │
        │     BRUTES FITS ──► [E/S disque] ──► CPU (NumPy) ──► Master Tiles│
        │                          ▲             │                         │
        │                          │             └─ post-stack (RGB eq,    │
        │                          │                centrage, rognage)     │
        └──────────────────────────────────────────────────────────────────┘

                         ▼                              │
                         │                              ▼

        ┌─────────────────────────── PHASE 4 ──────────────────────────────┐
        │             CPU (calcul de la grille et WCS)                     │
        └──────────────────────────────────────────────────────────────────┘

                         ▼
                         │   (charge tuiles, poids, métadonnées)
                         ▼

        ┌─────────────────────────── PHASE 5 ──────────────────────────────┐
        │   [E/S disque] ──► CPU (préparation) ──► GPU (CuPy): Reproj.&Coadd│
        │                            ▲                 │                   │
        │                            │                 └─ blend, égalisation│
        │        fallback si VRAM basse│                                   │
        └────────────────────────────┴──────────────────────────────────────┘

                         ▼
                    Mosaïque finale
flowchart TB
  subgraph P1_3[Phase 1–3 : Alignement & Empilement]
    RAW[Brutes FITS] --> IO1[E/S disque]
    IO1 --> CPU1[CPU (NumPy)\nAlignement / Stack]
    CPU1 --> OPS[Égalisation RGB,\ncentrage,\nrognage]
    CPU1 --> MT[Master Tiles]
  end

  subgraph P4[Phase 4 : Grille & Métadonnées]
    CPU4[CPU : Calcul de la grille / WCS]
  end

  subgraph P5[Phase 5 : Assemblage final]
    IO2[E/S disque] --> PREP[CPU préparation]
    PREP -->|CuPy| GPU[GPU : Reproject & Coadd]
    GPU --> BLEND[Fusion & Correction photométrique]
    PREP -->|VRAM basse| FALLBACK[Retour CPU]
  end

  MT --> CPU4 --> IO2
  BLEND --> MOSAIC[Mosaïque finale]



