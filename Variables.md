<h1 data-start="855" data-end="873"><strong data-start="857" data-end="873">1. Variables</strong></h1>
<p data-start="875" data-end="912">LAT supports two main variable types:</p>
<ul data-start="914" data-end="966">
<li data-start="914" data-end="936">
<p data-start="916" data-end="936"><strong data-start="916" data-end="936">Global variables</strong></p>
</li>
<li data-start="937" data-end="966">
<p data-start="939" data-end="966"><strong data-start="939" data-end="966">Local variables (<code data-start="958" data-end="963">nat</code>)</strong></p>
</li>
</ul>
<hr data-start="968" data-end="971">
<h2 data-start="973" data-end="1000"><strong data-start="976" data-end="1000">1.1 Global Variables</strong></h2>
<p data-start="1002" data-end="1061">A global variable is created simply by assigning to a name:</p>
<pre class="overflow-visible!" data-start="1063" data-end="1090"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-lua"><span><span>x = </span><span><span class="hljs-number">10</span></span><span>
x = x + </span><span><span class="hljs-number">5</span></span><span>
</span></span></code></div></div></pre>
<h3 data-start="1092" data-end="1110"><strong data-start="1096" data-end="1110">Properties</strong></h3>
<ul data-start="1111" data-end="1272">
<li data-start="1111" data-end="1153">
<p data-start="1113" data-end="1153">Exists for the entire program duration</p>
</li>
<li data-start="1154" data-end="1189">
<p data-start="1156" data-end="1189">Can be accessed by any function</p>
</li>
<li data-start="1190" data-end="1233">
<p data-start="1192" data-end="1233">Can be overwritten without restrictions</p>
</li>
<li data-start="1234" data-end="1272">
<p data-start="1236" data-end="1272">Does not require a type annotation</p>
</li>
</ul>
<h3 data-start="1274" data-end="1298"><strong data-start="1278" data-end="1298">Behavior Example</strong></h3>
<pre class="overflow-visible!" data-start="1300" data-end="1378"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-lua"><span><span>x = </span><span><span class="hljs-number">2</span></span><span>

call add()
    x = x + </span><span><span class="hljs-number">10</span></span><span>
done

add()
</span><span><span class="hljs-built_in">print</span></span><span>(x)  </span><span><span class="hljs-comment">-- prints 12</span></span><span>
</span></span></code></div></div></pre>
<hr data-start="1380" data-end="1383">
<h2 data-start="1385" data-end="1419"><strong data-start="1388" data-end="1419">1.2 Local Variables (<code data-start="1411" data-end="1416">nat</code>)</strong></h2>
<p data-start="1421" data-end="1464">Local variables must use the <code data-start="1450" data-end="1455">nat</code> keyword:</p>
<pre class="overflow-visible!" data-start="1466" data-end="1507"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-lua"><span><span>nat score = </span><span><span class="hljs-number">0</span></span><span>
nat health = </span><span><span class="hljs-number">100</span></span><span>
</span></span></code></div></div></pre>
<h3 data-start="1509" data-end="1527"><strong data-start="1513" data-end="1527">Properties</strong></h3>
<ul data-start="1528" data-end="1705">
<li data-start="1528" data-end="1572">
<p data-start="1530" data-end="1572">Exists <strong data-start="1537" data-end="1570">only within the current block</strong></p>
</li>
<li data-start="1573" data-end="1616">
<p data-start="1575" data-end="1616">Cannot be accessed outside the function</p>
</li>
<li data-start="1617" data-end="1655">
<p data-start="1619" data-end="1655">Must be initialized at declaration</p>
</li>
<li data-start="1656" data-end="1705">
<p data-start="1658" data-end="1705">Shadowing globals with the same name is allowed</p>
</li>
</ul>
<h3 data-start="1707" data-end="1733"><strong data-start="1711" data-end="1733">Example: Shadowing</strong></h3>
<pre class="overflow-visible!" data-start="1735" data-end="1862"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-lua"><span><span>x = </span><span><span class="hljs-number">50</span></span><span>

call test()
    nat x = </span><span><span class="hljs-number">5</span></span><span>
    </span><span><span class="hljs-built_in">print</span></span><span>(x)  </span><span><span class="hljs-comment">-- prints 5 (local)</span></span><span>
done

test()
</span><span><span class="hljs-built_in">print</span></span><span>(x)      </span><span><span class="hljs-comment">-- prints 50 (global)</span></span><span>
</span></span></code></div></div></pre>
<hr data-start="1864" data-end="1867">
