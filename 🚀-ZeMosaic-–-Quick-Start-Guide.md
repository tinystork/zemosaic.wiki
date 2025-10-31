
<h1>🪐 ZeMosaic GUI — Hierarchical Mosaic Builder (User Guide)</h1>
<blockquote>
<p><strong>Version 3.2.5 — “diaphanum”</strong></p>
<p>A modular, GPU-accelerated tool for building deep-sky mosaics with automatic WCS solving, clustering, stacking, and coverage-based renormalization.<br>
Designed by <strong>Tinystork</strong> (Lord of the Butter Knives) with his faithful co-developer <strong>J.A.R.V.I.S.</strong>, Grand Master of Code Chiseling 🧠🔧.</p>
</blockquote>
<hr>
<h2>🚀 Quick Start — Your First Mosaic in 5 Steps</h2>
<ol>
<li>
<p><strong>Select Input &amp; Output folders</strong></p>
<ul>
<li>
<p>Input = folder with your Seestar S50 (or FITS) subframes.</p>
</li>
<li>
<p>Output = where ZeMosaic will save master tiles and final mosaic.</p>
</li>
</ul>
</li>
<li>
<p><strong>Set ASTAP paths</strong></p>
<ul>
<li>
<p>Point to your ASTAP executable and data directory (G17/H17).</p>
</li>
</ul>
</li>
<li>
<p><strong>Adjust Mosaic parameters</strong> (or leave defaults):</p>
<ul>
<li>
<p><em>Search radius = 3°, Downsample = 2, Sensitivity = 100.</em></p>
</li>
</ul>
</li>
<li>
<p><strong>Click 🟦 Open Filter</strong> <em>(optional)</em> to review and cluster frames by sky position.</p>
</li>
<li>
<p><strong>Start Hierarchical Mosaic ▶️</strong></p>
<ul>
<li>
<p>ZeMosaic automatically solves, clusters, stacks, normalizes, and assembles your mosaic.</p>
</li>
<li>
<p>Sit back and enjoy the progress logs!</p>
</li>
</ul>
</li>
</ol>
<hr>
<h2>⚙️ Main Window Overview</h2>
<p><img src="https://chatgpt.com/g/g-p-685e696214fc8191b5c9e96fbfccbddb-zemosaic/c/b4f4ba8f-63d1-47dd-ad9f-706c1486ed9d.png" alt="Main window"></p>
<p>The main window gathers all necessary parameters for mosaic creation:</p>
<h3>🗂 Folders</h3>
<ul>
<li>
<p><strong>Input Folder (Raws):</strong> where your FITS files are stored.</p>
</li>
<li>
<p><strong>Output Folder:</strong> results destination (master tiles + final mosaic).</p>
</li>
<li>
<p><strong>Save Final Mosaic as 16-bit:</strong> useful for compatibility with external editors (PixInsight, Photoshop…).</p>
</li>
</ul>
<h3>🔧 ASTAP Configuration</h3>
<ul>
<li>
<p><strong>Executable Path</strong> → points to <code inline="">astap.exe</code>.</p>
</li>
<li>
<p><strong>Data Directory (G17/H17)</strong> → folder containing star catalogs.</p>
</li>
</ul>
<h3>🧮 Mosaic &amp; ASTAP Parameters</h3>

Parameter | Meaning
-- | --
Search Radius (deg) | Sky area around each frame for plate solving
Downsample (-z) | 0 = auto, 1 = 2×2, 2 = 4×4 pix binning
Sensitivity (-sens) | Higher = deeper solve (default 100)
Panel Clustering Threshold (deg) | Angular tolerance between frames in a group
Target Stacks | Desired number of stack groups (0 = auto)
Split by Orientation (deg) | Separate groups by camera rotation (optional)


<hr>
<h3>✨ Credits</h3>
<p>ZeMosaic was crafted by <strong>Tinystork</strong>, seigneur des couteaux à beurre,<br>
with the assistance of <strong>J.A.R.V.I.S.</strong>, Grand Maître du ciselage de code.</p>
<p><em>Forged under pixels and caffeine ☕ — turning photon clouds into astronomical art.</em></p>
<hr>
<p>Souhaites-tu que je te fasse aussi une <strong>version française</strong> harmonisée (style manuel utilisateur FR à mettre dans <code inline="">/docs/FR/README_GUI.md</code>), ou tu préfères n’avoir que l’anglais pour le moment ?</p></body></html><!--EndFragment-->
</body>
</html>