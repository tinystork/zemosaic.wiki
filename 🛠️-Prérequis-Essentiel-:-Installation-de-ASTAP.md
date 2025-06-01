<html>
<body>
<!--StartFragment--><h1 data-start="238" data-end="287">🛠️ Prérequis Essentiel : Installation de ASTAP</h1>
<h2 data-start="289" data-end="316">🔎 Qu’est-ce que ASTAP ?</h2>
<p data-start="318" data-end="654"><a data-start="318" data-end="362" class="cursor-pointer" rel="noopener" target="_new"><strong data-start="319" data-end="328">ASTAP</strong></a> (Astronomy Stack and Astrometric Plate solver) est un logiciel libre et performant qui joue un rôle <strong data-start="463" data-end="470">clé</strong> dans ZeMosaic :<br data-start="486" data-end="489">
🧭 Il permet de résoudre automatiquement l’<strong data-start="532" data-end="547">astrométrie</strong> des images, c’est-à-dire de retrouver leur <strong data-start="591" data-end="623">position exacte dans le ciel</strong> à partir des étoiles visibles.</p>
<p data-start="656" data-end="690">ZeMosaic s’appuie sur ASTAP pour :</p>
<ul data-start="692" data-end="865">
<li data-start="692" data-end="746">
<p data-start="694" data-end="746">Aligner les images avec précision dans une mosaïque,</p>
</li>
<li data-start="747" data-end="792">
<p data-start="749" data-end="792">Convertir les coordonnées pixel → célestes,</p>
</li>
<li data-start="793" data-end="865">
<p data-start="795" data-end="865">Calculer des correspondances entre images partiellement chevauchantes.</p>
</li>
</ul>
<p data-start="867" data-end="916"><strong data-start="867" data-end="916">Sans ASTAP, ZeMosaic ne peut pas fonctionner.</strong></p>
<hr data-start="918" data-end="921">
<h2 data-start="923" data-end="951">📥 Où télécharger ASTAP ?</h2>
<h3 data-start="953" data-end="977">🔗 Liens officiels :</h3>
<ul data-start="979" data-end="1365">
<li data-start="979" data-end="1066">
<p data-start="981" data-end="1066">🌐 Site officiel : <a data-start="1000" data-end="1066" class="cursor-pointer" rel="noopener" target="_new">https://www.hnsky.org/astap.htm</a></p>
</li>
<li data-start="1067" data-end="1365">
<p data-start="1069" data-end="1097">📦 Téléchargements directs :</p>
<ul data-start="1100" data-end="1365">
<li data-start="1100" data-end="1197">
<p data-start="1102" data-end="1197"><strong data-start="1102" data-end="1113">Windows</strong> : <a data-start="1116" data-end="1197" rel="noopener" target="_new" class="cursor-pointer">ASTAP pour Windows (zip ou installateur)</a></p>
</li>
<li data-start="1200" data-end="1271">
<p data-start="1202" data-end="1271"><strong data-start="1202" data-end="1211">Linux</strong> : <a data-start="1214" data-end="1271" class="cursor-pointer" rel="noopener" target="_new">ASTAP Linux (AppImage)</a></p>
</li>
<li data-start="1274" data-end="1365">
<p data-start="1276" data-end="1365"><strong data-start="1276" data-end="1285">macOS</strong> : version disponible, mais ZeMosaic est principalement testé sous Windows/Linux</p>
</li>
</ul>
</li>
</ul>
<blockquote data-start="1367" data-end="1482">
<p data-start="1369" data-end="1482">⚠️ <strong data-start="1372" data-end="1402">Prenez la version standard</strong>, <em data-start="1404" data-end="1442">et non la version native FITS ou CCD</em>, sauf si vous savez ce que vous faites.</p>
</blockquote>
<hr data-start="1484" data-end="1487">
<h2 data-start="1489" data-end="1548">📚 Installer les Bases de Données Stellaires (G17 / H17)</h2>
<p data-start="1550" data-end="1634">Pour que ASTAP puisse résoudre les images, il a besoin de <strong data-start="1608" data-end="1632">catalogues d’étoiles</strong> :</p>
<ul data-start="1636" data-end="1801">
<li data-start="1636" data-end="1727">
<p data-start="1638" data-end="1727"><strong data-start="1638" data-end="1645">G17</strong> : Pour les capteurs de type CMOS (ex: Seestar S50) et les images très compressées</p>
</li>
<li data-start="1728" data-end="1801">
<p data-start="1730" data-end="1801"><strong data-start="1730" data-end="1737">H17</strong> : Plus complet, utile pour de grandes focales ou ciels profonds</p>
</li>
</ul>
<h3 data-start="1803" data-end="1826">📦 Téléchargement :</h3>
<ul data-start="1828" data-end="1918">
<li data-start="1828" data-end="1918">
<p data-start="1830" data-end="1918">Depuis le site officiel : <a data-start="1856" data-end="1918" class="cursor-pointer" rel="noopener" target="_new">Catalogue G17/H17</a></p>
</li>
</ul>
<blockquote data-start="1920" data-end="2065">
<p data-start="1922" data-end="2065">📁 Une fois téléchargé, <strong data-start="1946" data-end="1975">décompressez les fichiers</strong> dans un dossier dédié, comme <code data-start="2005" data-end="2034">C:\Program Files\astap\data</code> ou <code data-start="2038" data-end="2053">~/astap_data/</code> sous Linux.</p>
</blockquote>
<hr data-start="2067" data-end="2070">
<h2 data-start="2072" data-end="2103">⚙️ Intégration avec ZeMosaic</h2>
<h3 data-start="2105" data-end="2138">Depuis l’interface ZeMosaic :</h3>
<ol data-start="2140" data-end="2416">
<li data-start="2140" data-end="2271">
<p data-start="2143" data-end="2271"><strong data-start="2143" data-end="2175">Chemin de l’exécutable ASTAP</strong><br data-start="2175" data-end="2178">
➜ Cliquez sur <strong data-start="2195" data-end="2219">"Parcourir &amp; Sauver"</strong> et sélectionnez <code data-start="2236" data-end="2247">astap.exe</code> ou le binaire AppImage.</p>
</li>
<li data-start="2273" data-end="2416">
<p data-start="2276" data-end="2416"><strong data-start="2276" data-end="2304">Dossier de données ASTAP</strong><br data-start="2304" data-end="2307">
➜ Cliquez sur <strong data-start="2324" data-end="2356">"Parcourir &amp; Sauver Données"</strong> et pointez vers le dossier contenant <code data-start="2394" data-end="2401">*.cat</code> (G17, H17...).</p>
</li>
</ol>
<hr data-start="2418" data-end="2421">
<h2 data-start="2423" data-end="2467">🧪 Comment vérifier que tout fonctionne ?</h2>
<ul data-start="2469" data-end="2839">
<li data-start="2469" data-end="2531">
<p data-start="2471" data-end="2531">Lancez un traitement test avec ZeMosaic sur quelques images.</p>
</li>
<li data-start="2532" data-end="2839">
<p data-start="2534" data-end="2573">Si l’<strong data-start="2539" data-end="2561">astrométrie échoue</strong>, vérifiez :</p>
<ul data-start="2576" data-end="2839">
<li data-start="2576" data-end="2620">
<p data-start="2578" data-end="2620">que le chemin vers <code data-start="2597" data-end="2608">astap.exe</code> est correct</p>
</li>
<li data-start="2623" data-end="2676">
<p data-start="2625" data-end="2676">que les <strong data-start="2633" data-end="2657">catalogues d’étoiles</strong> sont bien présents</p>
</li>
<li data-start="2679" data-end="2735">
<p data-start="2681" data-end="2735">que votre image contient suffisamment d’étoiles nettes</p>
</li>
<li data-start="2738" data-end="2839">
<p data-start="2740" data-end="2839">que le <strong data-start="2747" data-end="2769">rayon de recherche</strong> dans les paramètres ASTAP n’est pas trop faible (ex: utilisez <code data-start="2832" data-end="2838">3.0°</code>)</p>
</li>
</ul>
</li>
</ul>
<hr data-start="2841" data-end="2844">
<h2 data-start="2846" data-end="2878">💡 ASTAP est-il obligatoire ?</h2>
<p data-start="2880" data-end="3039">🎯 <strong data-start="2883" data-end="2891">Oui.</strong><br data-start="2891" data-end="2894">
ZeMosaic repose sur une <strong data-start="2918" data-end="2954">résolution astrométrique externe</strong> pour créer les mosaïques :<br data-start="2981" data-end="2984">
il <strong data-start="2987" data-end="3006">ne contient pas</strong> de moteur astrométrique interne.</p>
<hr data-start="3041" data-end="3044">
<h2 data-start="3046" data-end="3061">📎 En résumé</h2>
<div class="_tableContainer_16hzy_1"><div tabindex="-1" class="_tableWrapper_16hzy_14 group flex w-fit flex-col-reverse">
Élément | Requis ? | Remarques
-- | -- | --
ASTAP (exécutable) | ✅ Oui | Nécessaire pour aligner les images
Catalogue G17 ou H17 | ✅ Oui | Nécessaire pour résoudre l’astrométrie
Configuration dans ZeMosaic | ✅ Oui | À renseigner une fois pour toutes via GUI

<div class="sticky end-(--thread-content-margin) h-0 self-end select-none"><div class="absolute end-0 flex items-end"><span class="" data-state="closed"><button class="bg-token-bg-primary hover:bg-token-bg-tertiary text-token-text-secondary my-1 rounded-sm p-1 transition-opacity group-[:not(:hover):not(:focus-within)]:pointer-events-none group-[:not(:hover):not(:focus-within)]:opacity-0"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-md-heavy"><path fill-rule="evenodd" clip-rule="evenodd" d="M7 5C7 3.34315 8.34315 2 10 2H19C20.6569 2 22 3.34315 22 5V14C22 15.6569 20.6569 17 19 17H17V19C17 20.6569 15.6569 22 14 22H5C3.34315 22 2 20.6569 2 19V10C2 8.34315 3.34315 7 5 7H7V5ZM9 7H14C15.6569 7 17 8.34315 17 10V15H19C19.5523 15 20 14.5523 20 14V5C20 4.44772 19.5523 4 19 4H10C9.44772 4 9 4.44772 9 5V7ZM5 9C4.44772 9 4 9.44772 4 10V19C4 19.5523 4.44772 20 5 20H14C14.5523 20 15 19.5523 15 19V10C15 9.44772 14.5523 9 14 9H5Z" fill="currentColor"></path></svg></button></span></div></div></div></div>
<!--EndFragment-->
</body>
</html>