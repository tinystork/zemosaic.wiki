<html>
<body>
<!--StartFragment--><h2 data-start="170" data-end="222">🛠️ Dépendance essentielle : Installation d’ASTAP</h2>
<h3 data-start="224" data-end="251">🔎 Qu’est-ce qu’ASTAP ?</h3>
<p data-start="253" data-end="453"><strong data-start="253" data-end="262">ASTAP</strong> (Astronomy Stack and Astrometric Plate solver) est un logiciel gratuit et puissant utilisé par <strong data-start="358" data-end="370">ZeMosaic</strong> pour déterminer la position céleste de chaque image à partir des étoiles visibles.</p>
<h3 data-start="455" data-end="510">Pourquoi ASTAP est-il indispensable pour ZeMosaic ?</h3>
<p data-start="512" data-end="541">ZeMosaic utilise ASTAP pour :</p>
<ul data-start="543" data-end="695">
<li data-start="543" data-end="591">
<p data-start="545" data-end="591">Aligner précisément les images d’une mosaïque,</p>
</li>
<li data-start="592" data-end="640">
<p data-start="594" data-end="640">Convertir les coordonnées pixels vers le ciel,</p>
</li>
<li data-start="641" data-end="695">
<p data-start="643" data-end="695">Détecter les chevauchements entre tuiles adjacentes.</p>
</li>
</ul>
<blockquote data-start="697" data-end="751">
<p data-start="699" data-end="751">🚫 <strong data-start="702" data-end="751">Sans ASTAP, ZeMosaic ne peut pas fonctionner.</strong></p>
</blockquote>
<hr data-start="753" data-end="756">
<h2 data-start="758" data-end="786">📥 Où télécharger ASTAP ?</h2>
<h3 data-start="788" data-end="810">🔗 Liens officiels</h3>
<ul data-start="812" data-end="1072">
<li data-start="812" data-end="896">
<p data-start="814" data-end="896">🌐 Site web : <a data-start="828" data-end="894" class="" rel="noopener" target="_new" href="https://www.hnsky.org/astap.htm">https://www.hnsky.org/astap.htm</a></p>
</li>
<li data-start="897" data-end="1072">
<p data-start="899" data-end="929">📦 Téléchargements directs :</p>
<ul data-start="932" data-end="1072">
<li data-start="932" data-end="967">
<p data-start="934" data-end="967"><strong data-start="934" data-end="945">Windows</strong> : installeur <code data-start="959" data-end="965">.exe</code></p>
</li>
<li data-start="970" data-end="1002">
<p data-start="972" data-end="1002"><strong data-start="972" data-end="981">Linux</strong> : version AppImage</p>
</li>
<li data-start="1005" data-end="1072">
<p data-start="1007" data-end="1072"><strong data-start="1007" data-end="1016">macOS</strong> : version disponible (non testée par l’équipe ZeMosaic)</p>
</li>
</ul>
</li>
</ul>
<blockquote data-start="1074" data-end="1188">
<p data-start="1076" data-end="1188">⚠️ Utilisez la <strong data-start="1091" data-end="1111">version standard</strong> d’ASTAP (pas les variantes CCD ou FITS natives sauf si vous savez pourquoi).</p>
</blockquote>
<hr data-start="1190" data-end="1193">
<h2 data-start="1195" data-end="1250">📚 Installation des catalogues d’étoiles (D50 / H18)</h2>
<p data-start="1252" data-end="1320">ASTAP nécessite des <strong data-start="1272" data-end="1302">bases de données d’étoiles</strong> pour fonctionner.</p>
<h3 data-start="1322" data-end="1341">📌 Recommandé :</h3>
<ul data-start="1343" data-end="1508">
<li data-start="1343" data-end="1433">
<p data-start="1345" data-end="1433"><strong data-start="1345" data-end="1352">D50</strong> : Adaptée à la plupart des usages, idéale pour Seestar S50 et les champs larges.</p>
</li>
<li data-start="1434" data-end="1508">
<p data-start="1436" data-end="1508"><strong data-start="1436" data-end="1443">H18</strong> : Plus dense, utile pour les focales longues ou le ciel profond.</p>
</li>
</ul>
<blockquote data-start="1510" data-end="1612">
<p data-start="1512" data-end="1612">Les anciennes bases <strong data-start="1532" data-end="1539">G17</strong> et <strong data-start="1543" data-end="1550">H17</strong> ne sont plus maintenues. Merci d’utiliser <strong data-start="1593" data-end="1600">D50</strong> ou <strong data-start="1604" data-end="1611">H18</strong>.</p>
</blockquote>
<h3 data-start="1614" data-end="1634">📦 Télécharger :</h3>
<p data-start="1636" data-end="1770">➡️ <a data-start="1639" data-end="1770" class="cursor-pointer" rel="noopener" target="_new">Page de téléchargement des catalogues ASTAP sur SourceForge</a></p>
<h3 data-start="1772" data-end="1800">📁 Une fois téléchargé :</h3>
<ul data-start="1802" data-end="1946">
<li data-start="1802" data-end="1946">
<p data-start="1804" data-end="1866"><strong data-start="1804" data-end="1820">Décompressez</strong> les fichiers dans un dossier, par exemple :</p>
<ul data-start="1869" data-end="1946">
<li data-start="1869" data-end="1912">
<p data-start="1871" data-end="1912">Windows : <code data-start="1881" data-end="1910">C:\Program Files\astap\data</code></p>
</li>
<li data-start="1915" data-end="1946">
<p data-start="1917" data-end="1946">Linux/macOS : <code data-start="1931" data-end="1946">~/astap_data/</code></p>
</li>
</ul>
</li>
</ul>
<hr data-start="1948" data-end="1951">
<h2 data-start="1953" data-end="1984">⚙️ Intégrer ASTAP à ZeMosaic</h2>
<p data-start="1986" data-end="2028">Depuis l’interface graphique de ZeMosaic :</p>
<ol data-start="2030" data-end="2305">
<li data-start="2030" data-end="2149">
<p data-start="2033" data-end="2149"><strong data-start="2033" data-end="2067">Chemin vers l’exécutable ASTAP</strong><br data-start="2067" data-end="2070">
➜ Cliquez sur <strong data-start="2087" data-end="2106">"Browse &amp; Save"</strong> et sélectionnez <code data-start="2123" data-end="2134">astap.exe</code> ou l’AppImage.</p>
</li>
<li data-start="2151" data-end="2305">
<p data-start="2154" data-end="2305"><strong data-start="2154" data-end="2186">Répertoire des données ASTAP</strong><br data-start="2186" data-end="2189">
➜ Cliquez sur <strong data-start="2206" data-end="2234">"Browse &amp; Save Data Dir"</strong> et sélectionnez le dossier contenant les fichiers <code data-start="2285" data-end="2291">.cat</code> (D50 ou H18).</p>
</li>
</ol>
<hr data-start="2307" data-end="2310">
<h2 data-start="2312" data-end="2343">🧪 Tester si tout fonctionne</h2>
<p data-start="2345" data-end="2441">Lancez une mosaïque test avec quelques images.<br data-start="2391" data-end="2394">
En cas d’échec du plate-solving, vérifiez que :</p>
<ul data-start="2443" data-end="2672">
<li data-start="2443" data-end="2478">
<p data-start="2445" data-end="2478">Le chemin vers ASTAP est correct,</p>
</li>
<li data-start="2479" data-end="2543">
<p data-start="2481" data-end="2543">Les fichiers <code data-start="2494" data-end="2500">.cat</code> sont bien présents dans le dossier choisi,</p>
</li>
<li data-start="2544" data-end="2592">
<p data-start="2546" data-end="2592">Les images contiennent suffisamment d’étoiles,</p>
</li>
<li data-start="2593" data-end="2672">
<p data-start="2595" data-end="2672">Le <strong data-start="2598" data-end="2620">rayon de recherche</strong> (en degrés) n’est pas trop faible (essayez <code data-start="2664" data-end="2670">3.0°</code>).</p>
</li>
</ul>
<hr data-start="2674" data-end="2677">
<h2 data-start="2679" data-end="2691">📎 Résumé</h2>
<div class="_tableContainer_16hzy_1"><div tabindex="-1" class="_tableWrapper_16hzy_14 group flex w-fit flex-col-reverse">
Élément | Obligatoire ? | Remarques
-- | -- | --
Exécutable ASTAP | ✅ Oui | Nécessaire pour aligner les images FITS
Catalogue d’étoiles D50/H18 | ✅ Oui | Indispensable pour le plate-solving
Configuration dans ZeMosaic | ✅ Oui | À faire une seule fois

</div></div><!--EndFragment-->
</body>
</html>