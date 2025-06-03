<html>
<body>
<!--StartFragment--><h2 data-start="132" data-end="176">🛠️ Required Dependency: Installing ASTAP</h2>
<h3 data-start="178" data-end="199">🔎 What is ASTAP?</h3>
<p data-start="201" data-end="398"><strong data-start="201" data-end="210">ASTAP</strong> (Astronomy Stack and Astrometric Plate solver) is a free and powerful astrometric solver used by <strong data-start="308" data-end="320">ZeMosaic</strong> to determine the celestial position of each image based on the visible stars.</p>
<h3 data-start="400" data-end="439">Why is ASTAP required for ZeMosaic?</h3>
<p data-start="441" data-end="469">ZeMosaic relies on ASTAP to:</p>
<ul data-start="471" data-end="627">
<li data-start="471" data-end="514">
<p data-start="473" data-end="514">Precisely align the images of a mosaic,</p>
</li>
<li data-start="515" data-end="579">
<p data-start="517" data-end="579">Convert between pixel coordinates and celestial coordinates,</p>
</li>
<li data-start="580" data-end="627">
<p data-start="582" data-end="627">Detect overlaps between adjacent image tiles.</p>
</li>
</ul>
<blockquote data-start="629" data-end="676">
<p data-start="631" data-end="676">🚫 <strong data-start="634" data-end="676">Without ASTAP, ZeMosaic will not work.</strong></p>
</blockquote>
<hr data-start="678" data-end="681">
<h2 data-start="683" data-end="713">📥 Where to Download ASTAP?</h2>
<h3 data-start="715" data-end="736">🔗 Official links</h3>
<ul data-start="738" data-end="991">
<li data-start="738" data-end="820">
<p data-start="740" data-end="820">🌐 Website: <a data-start="752" data-end="818" class="" rel="noopener" target="_new" href="https://www.hnsky.org/astap.htm">https://www.hnsky.org/astap.htm</a></p>
</li>
<li data-start="821" data-end="991">
<p data-start="823" data-end="843">📦 Direct downloads:</p>
<ul data-start="846" data-end="991">
<li data-start="846" data-end="888">
<p data-start="848" data-end="888"><strong data-start="848" data-end="859">Windows</strong>: Standard <code data-start="870" data-end="876">.exe</code> installer</p>
</li>
<li data-start="891" data-end="922">
<p data-start="893" data-end="922"><strong data-start="893" data-end="902">Linux</strong>: AppImage version</p>
</li>
<li data-start="925" data-end="991">
<p data-start="927" data-end="991"><strong data-start="927" data-end="936">macOS</strong>: Version available (not fully tested by ZeMosaic team)</p>
</li>
</ul>
</li>
</ul>
<blockquote data-start="993" data-end="1103">
<p data-start="995" data-end="1103">⚠️ Use the <strong data-start="1006" data-end="1026">standard version</strong> of ASTAP — do not use CCD or FITS-native builds unless you know exactly why.</p>
</blockquote>
<hr data-start="1105" data-end="1108">
<h2 data-start="1110" data-end="1152">📚 Installing Star Catalogs (D50 / H18)</h2>
<p data-start="1154" data-end="1210">ASTAP requires <strong data-start="1169" data-end="1192">star database files</strong> to work properly.</p>
<h3 data-start="1212" data-end="1231">📌 Recommended:</h3>
<ul data-start="1233" data-end="1403">
<li data-start="1233" data-end="1319">
<p data-start="1235" data-end="1319"><strong data-start="1235" data-end="1242">D50</strong>: Balanced for most use cases, including wide-field and Seestar S50 images.</p>
</li>
<li data-start="1320" data-end="1403">
<p data-start="1322" data-end="1403"><strong data-start="1322" data-end="1329">H18</strong>: High-density catalog, ideal for long focal lengths and deep-sky imaging.</p>
</li>
</ul>
<blockquote data-start="1405" data-end="1501">
<p data-start="1407" data-end="1501">Older catalogs like <strong data-start="1427" data-end="1434">G17</strong> and <strong data-start="1439" data-end="1446">H17</strong> are deprecated. Please use <strong data-start="1474" data-end="1481">D50</strong> or <strong data-start="1485" data-end="1492">H18</strong> instead.</p>
</blockquote>
<h3 data-start="1503" data-end="1519">📦 Download:</h3>
<p data-start="1521" data-end="1643">➡️ <a data-start="1524" data-end="1643" class="cursor-pointer" rel="noopener" target="_new">ASTAP Star Catalog Download Page on SourceForge</a></p>
<h3 data-start="1645" data-end="1670">📁 After downloading:</h3>
<ul data-start="1672" data-end="1796">
<li data-start="1672" data-end="1796">
<p data-start="1674" data-end="1718"><strong data-start="1674" data-end="1685">Extract</strong> the files to a folder such as:</p>
<ul data-start="1721" data-end="1796">
<li data-start="1721" data-end="1763">
<p data-start="1723" data-end="1763">Windows: <code data-start="1732" data-end="1761">C:\Program Files\astap\data</code></p>
</li>
<li data-start="1766" data-end="1796">
<p data-start="1768" data-end="1796">Linux/macOS: <code data-start="1781" data-end="1796">~/astap_data/</code></p>
</li>
</ul>
</li>
</ul>
<hr data-start="1798" data-end="1801">
<h2 data-start="1803" data-end="1840">⚙️ Integrating ASTAP with ZeMosaic</h2>
<p data-start="1842" data-end="1864">From the ZeMosaic GUI:</p>
<ol data-start="1866" data-end="2105">
<li data-start="1866" data-end="1974">
<p data-start="1869" data-end="1974"><strong data-start="1869" data-end="1894">ASTAP Executable Path</strong><br data-start="1894" data-end="1897">
➜ Click <strong data-start="1908" data-end="1927">"Browse &amp; Save"</strong> and locate the <code data-start="1943" data-end="1954">astap.exe</code> or AppImage binary.</p>
</li>
<li data-start="1976" data-end="2105">
<p data-start="1979" data-end="2105"><strong data-start="1979" data-end="2003">ASTAP Data Directory</strong><br data-start="2003" data-end="2006">
➜ Click <strong data-start="2017" data-end="2045">"Browse &amp; Save Data Dir"</strong> and select the folder containing <code data-start="2079" data-end="2085">.cat</code> files (D50 or H18).</p>
</li>
</ol>
<hr data-start="2107" data-end="2110">
<h2 data-start="2112" data-end="2150">🧪 How to Check if Everything Works</h2>
<p data-start="2152" data-end="2225">Run a test mosaic with a few images. If astrometric solving fails, check:</p>
<ul data-start="2227" data-end="2447">
<li data-start="2227" data-end="2263">
<p data-start="2229" data-end="2263">ASTAP executable path is correct</p>
</li>
<li data-start="2264" data-end="2335">
<p data-start="2266" data-end="2335">The star catalog <code data-start="2283" data-end="2289">.cat</code> files are present in the selected directory</p>
</li>
<li data-start="2336" data-end="2380">
<p data-start="2338" data-end="2380">Your images contain enough visible stars</p>
</li>
<li data-start="2381" data-end="2447">
<p data-start="2383" data-end="2447">The <strong data-start="2387" data-end="2404">search radius</strong> isn't too small — try starting with <code data-start="2441" data-end="2447">3.0°</code></p>
</li>
</ul>
<hr data-start="2449" data-end="2452">
<h2 data-start="2454" data-end="2467">📎 Summary</h2>
<div class="_tableContainer_16hzy_1"><div tabindex="-1" class="_tableWrapper_16hzy_14 group flex w-fit flex-col-reverse">
Item | Required? | Notes
-- | -- | --
ASTAP executable | ✅ Yes | Required to align FITS images
Star catalog (D50/H18) | ✅ Yes | Required for plate solving
ZeMosaic GUI config | ✅ Yes | Configure once — paths are saved for reuse

<div class="sticky end-(--thread-content-margin) h-0 self-end select-none"><div class="absolute end-0 flex items-end"><span class="" data-state="closed"><button class="bg-token-bg-primary hover:bg-token-bg-tertiary text-token-text-secondary my-1 rounded-sm p-1 transition-opacity group-[:not(:hover):not(:focus-within)]:pointer-events-none group-[:not(:hover):not(:focus-within)]:opacity-0"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-md-heavy"><path fill-rule="evenodd" clip-rule="evenodd" d="M7 5C7 3.34315 8.34315 2 10 2H19C20.6569 2 22 3.34315 22 5V14C22 15.6569 20.6569 17 19 17H17V19C17 20.6569 15.6569 22 14 22H5C3.34315 22 2 20.6569 2 19V10C2 8.34315 3.34315 7 5 7H7V5ZM9 7H14C15.6569 7 17 8.34315 17 10V15H19C19.5523 15 20 14.5523 20 14V5C20 4.44772 19.5523 4 19 4H10C9.44772 4 9 4.44772 9 5V7ZM5 9C4.44772 9 4 9.44772 4 10V19C4 19.5523 4.44772 20 5 20H14C14.5523 20 15 19.5523 15 19V10C15 9.44772 14.5523 9 14 9H5Z" fill="currentColor"></path></svg></button></span></div></div></div></div>
<!--EndFragment-->
</body>
</html>