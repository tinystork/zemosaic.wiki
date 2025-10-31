<h1>🪐 ZeMosaic GUI — Constructeur de Mosaïques Hiérarchique (Guide Utilisateur)</h1>
<blockquote>
<p><strong>Version 3.2.5 — “diaphanum”</strong></p>
<p>Un outil modulaire et accéléré par GPU pour construire des mosaïques astronomiques à partir d’images FITS.<br>
ZeMosaic gère automatiquement la résolution astrométrique (WCS), le regroupement des panneaux (clustering), l’empilement (stacking), la normalisation photométrique et la renormalisation basée sur la <em>coverage map</em>.</p>
<p>Créé par <strong>Tinystork</strong>, seigneur des couteaux à beurre, avec l’aide de <strong>J.A.R.V.I.S.</strong>, Grand Maître du ciselage de code 🧠🔧.</p>
</blockquote>
<hr>
<h2>🚀 Démarrage rapide — Votre première mosaïque en 5 étapes</h2>
<ol>
<li>
<p><strong>Sélectionnez vos dossiers d’entrée et de sortie</strong></p>
<ul>
<li>
<p><strong>Entrée</strong> : dossier contenant vos images brutes FITS (ex. Seestar S50).</p>
</li>
<li>
<p><strong>Sortie</strong> : dossier où seront enregistrées les tuiles maîtresses et la mosaïque finale.</p>
</li>
</ul>
</li>
<li>
<p><strong>Configurez ASTAP</strong></p>
<ul>
<li>
<p>Indiquez le chemin de l’exécutable <code inline="">astap.exe</code>.</p>
</li>
<li>
<p>Indiquez le dossier de données (catalogues G17/H17).</p>
</li>
</ul>
</li>
<li>
<p><strong>Ajustez les paramètres de mosaïque</strong> <em>(ou laissez les valeurs par défaut)</em> :</p>
<ul>
<li>
<p>Rayon de recherche : <code inline="">3°</code></p>
</li>
<li>
<p>Downsample : <code inline="">2</code></p>
</li>
<li>
<p>Sensibilité : <code inline="">100</code></p>
</li>
</ul>
</li>
<li>
<p><strong>Cliquez sur 🟦 <em>Open Filter</em></strong> <em>(optionnel)</em> pour visualiser et regrouper les images par position céleste.</p>
</li>
<li>
<p><strong>Cliquez sur ▶️ <em>Start Hierarchical Mosaic</em></strong></p>
<ul>
<li>
<p>ZeMosaic s’occupe du reste : résolution WCS, regroupement, empilement, normalisation et assemblage final.</p>
</li>
<li>
<p>Vous pouvez suivre la progression en temps réel dans la section <em>Logs</em>.</p>
</li>
</ul>
</li>
</ol>
<hr>
<h2>⚙️ Vue d’ensemble de la fenêtre principale</h2>
<p><img src="https://chatgpt.com/g/g-p-685e696214fc8191b5c9e96fbfccbddb-zemosaic/c/b4f4ba8f-63d1-47dd-ad9f-706c1486ed9d.png" alt="Fenêtre principale"></p>
<p>La fenêtre principale regroupe toutes les options nécessaires à la création d’une mosaïque.</p>
<h3>🗂 Dossiers</h3>
<ul>
<li>
<p><strong>Input Folder (Raws)</strong> : dossier des fichiers FITS à traiter.</p>
</li>
<li>
<p><strong>Output Folder</strong> : dossier où seront enregistrés les résultats.</p>
</li>
<li>
<p><strong>Save Final Mosaic as 16-bit</strong> : utile pour la compatibilité avec PixInsight, Photoshop, etc.</p>
</li>
</ul>
<h3>🔧 Configuration ASTAP</h3>
<ul>
<li>
<p><strong>Executable Path</strong> : chemin complet vers <code inline="">astap.exe</code>.</p>
</li>
<li>
<p><strong>Data Directory (G17/H17)</strong> : dossier contenant les catalogues de référence pour le <em>plate solving</em>.</p>
</li>
</ul>
<h3>🧮 Paramètres Mosaïque &amp; ASTAP</h3>

Paramètre | Description
-- | --
Search Radius (deg) | Rayon de recherche du solveur autour de la position approximative
Downsample (-z) | 0 = auto, 1 = binning 2×2, 2 = binning 4×4
Sensitivity (-sens) | Plus la valeur est haute, plus la détection est sensible
Panel Clustering Threshold (deg) | Distance angulaire maximale entre panneaux d’un même groupe
Target stacks | Nombre cible de groupes (0 = automatique)
Split by orientation (deg) | Sépare les groupes selon la rotation de la caméra


<hr>
<h3>✨ Crédits</h3>
<p><strong>ZeMosaic</strong> a été forgé par <strong>Tinystork</strong>, seigneur des couteaux à beurre,<br>
avec l’assistance du <strong>Grand Maître du ciselage de code</strong>, <strong>J.A.R.V.I.S.</strong> 🧠</p>
<blockquote>
<p>Conçu à la lueur des pixels et de la caféine ☕<br>
pour transformer les nuages de photons en art astronomique.</p>
</blockquote>
