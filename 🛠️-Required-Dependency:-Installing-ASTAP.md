<html>
<body>
<!--StartFragment--><h1 data-start="112" data-end="155">🛠️ Required Dependency: Installing ASTAP</h1>
<h2 data-start="157" data-end="177">🔎 What is ASTAP?</h2>
<p data-start="179" data-end="411"><a data-start="179" data-end="223" class="cursor-pointer" rel="noopener" target="_new"><strong data-start="180" data-end="189">ASTAP</strong></a> (Astronomy Stack and Astrometric Plate solver) is a <strong data-start="276" data-end="316">free and powerful astrometric solver</strong> used by ZeMosaic to determine the <strong data-start="351" data-end="373">celestial position</strong> of each image based on visible stars.</p>
<p data-start="413" data-end="442">ZeMosaic depends on ASTAP to:</p>
<ul data-start="444" data-end="577">
<li data-start="444" data-end="487">
<p data-start="446" data-end="487">Precisely align images within a mosaic,</p>
</li>
<li data-start="488" data-end="534">
<p data-start="490" data-end="534">Convert between pixel and sky coordinates,</p>
</li>
<li data-start="535" data-end="577">
<p data-start="537" data-end="577">Detect overlaps between adjacent frames.</p>
</li>
</ul>
<blockquote data-start="579" data-end="630">
<p data-start="581" data-end="630">🚫 <strong data-start="584" data-end="630">Without ASTAP, ZeMosaic will not function.</strong></p>
</blockquote>
<hr data-start="632" data-end="635">
<h2 data-start="637" data-end="667">📥 Where to Download ASTAP?</h2>
<h3 data-start="669" data-end="691">🔗 Official links:</h3>
<ul data-start="693" data-end="1014">
<li data-start="693" data-end="773">
<p data-start="695" data-end="773">🌐 Website: <a data-start="707" data-end="773" class="cursor-pointer" rel="noopener" target="_new">https://www.hnsky.org/astap.htm</a></p>
</li>
<li data-start="774" data-end="1014">
<p data-start="776" data-end="796">📦 Direct downloads:</p>
<ul data-start="799" data-end="1014">
<li data-start="799" data-end="872">
<p data-start="801" data-end="872"><strong data-start="801" data-end="812">Windows</strong>: <a data-start="814" data-end="872" class="cursor-pointer" rel="noopener" target="_new">ASTAP for Windows</a></p>
</li>
<li data-start="875" data-end="937">
<p data-start="877" data-end="937"><strong data-start="877" data-end="886">Linux</strong>: <a data-start="888" data-end="937" class="cursor-pointer" rel="noopener" target="_new">ASTAP AppImage</a></p>
</li>
<li data-start="940" data-end="1014">
<p data-start="942" data-end="1014"><strong data-start="942" data-end="951">macOS</strong>: available, but ZeMosaic is mainly tested on Windows and Linux</p>
</li>
</ul>
</li>
</ul>
<blockquote data-start="1016" data-end="1115">
<p data-start="1018" data-end="1115">⚠️ Use the <strong data-start="1029" data-end="1049">standard version</strong>, not the CCD or FITS-native variants unless you know exactly why.</p>
</blockquote>
<hr data-start="1117" data-end="1120">
<h2 data-start="1122" data-end="1164">📚 Installing Star Catalogs (D50 / H18)</h2>
<p data-start="1166" data-end="1221">To work correctly, ASTAP needs <strong data-start="1197" data-end="1220">star database files</strong>:</p>
<ul data-start="1223" data-end="1364">
<li data-start="1223" data-end="1286">
<p data-start="1225" data-end="1286"><strong data-start="1225" data-end="1232">G17</strong>: Recommended for compressed images (e.g. Seestar S50)</p>
</li>
<li data-start="1287" data-end="1364">
<p data-start="1289" data-end="1364"><strong data-start="1289" data-end="1296">H17</strong>: Larger and more complete, ideal for deep-sky or long focal lengths</p>
</li>
</ul>
<h3 data-start="1366" data-end="1382">📦 Download:</h3>
<ul data-start="1384" data-end="1459">
<li data-start="1384" data-end="1459">
<p data-start="1386" data-end="1459">Visit <a data-start="1392" data-end="1459" class="cursor-pointer" rel="noopener" target="_new">ASTAP Download Section</a></p>
</li>
</ul>
<p data-start="1461" data-end="1476">After download:</p>
<ul data-start="1477" data-end="1587">
<li data-start="1477" data-end="1587">
<p data-start="1479" data-end="1587"><strong data-start="1479" data-end="1490">Extract</strong> the catalogs to a folder like <code data-start="1521" data-end="1550">C:\Program Files\astap\data</code> (Windows) or <code data-start="1564" data-end="1579">~/astap_data/</code> (Linux)</p>
</li>
</ul>
<hr data-start="1589" data-end="1592">
<h2 data-start="1594" data-end="1631">⚙️ Integrating ASTAP with ZeMosaic</h2>
<h3 data-start="1633" data-end="1659">From the ZeMosaic GUI:</h3>
<ol data-start="1661" data-end="1908">
<li data-start="1661" data-end="1770">
<p data-start="1664" data-end="1770"><strong data-start="1664" data-end="1689">ASTAP Executable Path</strong><br data-start="1689" data-end="1692">
➜ Click <strong data-start="1703" data-end="1722">"Browse &amp; Save"</strong>, and locate <code data-start="1735" data-end="1746">astap.exe</code> or the AppImage binary.</p>
</li>
<li data-start="1772" data-end="1908">
<p data-start="1775" data-end="1908"><strong data-start="1775" data-end="1799">ASTAP Data Directory</strong><br data-start="1799" data-end="1802">
➜ Click <strong data-start="1813" data-end="1841">"Browse &amp; Save Data Dir"</strong>, and select the folder containing <code data-start="1876" data-end="1883">*.cat</code> files (e.g. G17 or H17).</p>
</li>
</ol>
<hr data-start="1910" data-end="1913">
<h2 data-start="1915" data-end="1945">🧪 How to Check if It Works</h2>
<p data-start="1947" data-end="1991">Try running a test mosaic with a few images.</p>
<p data-start="1993" data-end="2033">If <strong data-start="1996" data-end="2025">astrometric solving fails</strong>, check:</p>
<ul data-start="2035" data-end="2261">
<li data-start="2035" data-end="2074">
<p data-start="2037" data-end="2074">The <strong data-start="2041" data-end="2055">ASTAP path</strong> is correctly set</p>
</li>
<li data-start="2075" data-end="2129">
<p data-start="2077" data-end="2129">The <strong data-start="2081" data-end="2098">star catalogs</strong> exist in the selected folder</p>
</li>
<li data-start="2130" data-end="2175">
<p data-start="2132" data-end="2175">Your images have <strong data-start="2149" data-end="2173">enough visible stars</strong></p>
</li>
<li data-start="2176" data-end="2261">
<p data-start="2178" data-end="2261">The <strong data-start="2182" data-end="2199">search radius</strong> (in degrees) isn’t too small — try <code data-start="2235" data-end="2241">3.0°</code> as a starting point</p>
</li>
</ul>
<hr data-start="2263" data-end="2266">
<h2 data-start="2268" data-end="2293">💡 Is ASTAP Mandatory?</h2>
<p data-start="2295" data-end="2427">🎯 <strong data-start="2298" data-end="2306">Yes.</strong><br data-start="2306" data-end="2309">
ZeMosaic relies on external astrometric solving for image registration.<br data-start="2380" data-end="2383">
There is <strong data-start="2392" data-end="2414">no built-in solver</strong> in ZeMosaic.</p>
<hr data-start="2429" data-end="2432">
<h2 data-start="2434" data-end="2447">📎 Summary</h2>
<div class="_tableContainer_16hzy_1"><div tabindex="-1" class="_tableWrapper_16hzy_14 group flex w-fit flex-col-reverse">
Item | Required? | Notes
-- | -- | --
ASTAP executable | ✅ Yes | Needed to align FITS images
Star catalog (G17 or H17) | ✅ Yes | Required for plate solving
ZeMosaic GUI configuration | ✅ Yes | Set paths once — reused on next launch

<div class="sticky end-(--thread-content-margin) h-0 self-end select-none"><div class="absolute end-0 flex items-end"><span class="" data-state="closed"><button class="bg-token-bg-primary hover:bg-token-bg-tertiary text-token-text-secondary my-1 rounded-sm p-1 transition-opacity group-[:not(:hover):not(:focus-within)]:pointer-events-none group-[:not(:hover):not(:focus-within)]:opacity-0"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-md-heavy"><path fill-rule="evenodd" clip-rule="evenodd" d="M7 5C7 3.34315 8.34315 2 10 2H19C20.6569 2 22 3.34315 22 5V14C22 15.6569 20.6569 17 19 17H17V19C17 20.6569 15.6569 22 14 22H5C3.34315 22 2 20.6569 2 19V10C2 8.34315 3.34315 7 5 7H7V5ZM9 7H14C15.6569 7 17 8.34315 17 10V15H19C19.5523 15 20 14.5523 20 14V5C20 4.44772 19.5523 4 19 4H10C9.44772 4 9 4.44772 9 5V7ZM5 9C4.44772 9 4 9.44772 4 10V19C4 19.5523 4.44772 20 5 20H14C14.5523 20 15 19.5523 15 19V10C15 9.44772 14.5523 9 14 9H5Z" fill="currentColor"></path></svg></button></span></div></div></div></div>
<!--EndFragment-->
</body>
</html>