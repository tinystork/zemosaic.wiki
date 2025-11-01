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
