<h1 data-start="2329" data-end="2347"><strong data-start="2331" data-end="2347">3. Functions</strong></h1>
<p data-start="2349" data-end="2377">Functions are defined using:</p>
<pre class="overflow-visible!" data-start="2379" data-end="2417"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span>call &lt;name&gt;(args)
    ...
</span><span><span class="hljs-keyword">done</span></span><span>
</span></span></code></div></div></pre>
<p data-start="2419" data-end="2436">and called using:</p>
<pre class="overflow-visible!" data-start="2438" data-end="2456"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span><span class="hljs-built_in">name</span></span><span>(args)
</span></span></code></div></div></pre>
<hr data-start="2458" data-end="2461">
<h2 data-start="2463" data-end="2493"><strong data-start="2466" data-end="2493">3.1 Function Definition</strong></h2>
<pre class="overflow-visible!" data-start="2495" data-end="2547"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-lua"><span><span>call multiply(a, b)
    </span><span><span class="hljs-keyword">return</span></span><span> a * b
done
</span></span></code></div></div></pre>
<h3 data-start="2549" data-end="2562"><strong data-start="2553" data-end="2562">Rules</strong></h3>
<ul data-start="2563" data-end="2714">
<li data-start="2563" data-end="2610">
<p data-start="2565" data-end="2610">A function keyword <strong data-start="2584" data-end="2592">must</strong> start with <code data-start="2604" data-end="2610">call</code></p>
</li>
<li data-start="2611" data-end="2629">
<p data-start="2613" data-end="2629">Ends with <code data-start="2623" data-end="2629">done</code></p>
</li>
<li data-start="2630" data-end="2661">
<p data-start="2632" data-end="2661">Arguments are comma-separated</p>
</li>
<li data-start="2662" data-end="2714">
<p data-start="2664" data-end="2714">Functions return <code data-start="2681" data-end="2686">nil</code> if no <code data-start="2693" data-end="2701">return</code> is specified</p>
</li>
</ul>
<hr data-start="2716" data-end="2719">
<h2 data-start="2721" data-end="2748"><strong data-start="2724" data-end="2748">3.2 Function Calling</strong></h2>
<pre class="overflow-visible!" data-start="2750" data-end="2785"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-lua"><span><span>result = multiply(</span><span><span class="hljs-number">10</span></span><span>, </span><span><span class="hljs-number">3</span></span><span>)
</span></span></code></div></div></pre>
<h3 data-start="2787" data-end="2804"><strong data-start="2791" data-end="2804">Arguments</strong></h3>
<p data-start="2805" data-end="2822">Arguments can be:</p>
<ul data-start="2824" data-end="2871">
<li data-start="2824" data-end="2835">
<p data-start="2826" data-end="2835">Variables</p>
</li>
<li data-start="2836" data-end="2845">
<p data-start="2838" data-end="2845">Numbers</p>
</li>
<li data-start="2846" data-end="2855">
<p data-start="2848" data-end="2855">Strings</p>
</li>
<li data-start="2856" data-end="2871">
<p data-start="2858" data-end="2871">Return values</p>
</li>
</ul>
<pre class="overflow-visible!" data-start="2873" data-end="2946"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-lua"><span><span>call sum(a, b)
    </span><span><span class="hljs-keyword">return</span></span><span> a + b
done

</span><span><span class="hljs-built_in">print</span></span><span>(sum(</span><span><span class="hljs-number">5</span></span><span>, sum(</span><span><span class="hljs-number">2</span></span><span>, </span><span><span class="hljs-number">3</span></span><span>)))
</span></span></code></div></div></pre>
<hr data-start="2948" data-end="2951">
<h2 data-start="2953" data-end="2980"><strong data-start="2956" data-end="2980">3.3 Returning Values</strong></h2>
<pre class="overflow-visible!" data-start="2982" data-end="3007"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-lua"><span><span><span class="hljs-keyword">return</span></span><span> &lt;value&gt;
</span></span></code></div></div></pre>
<h3 data-start="3009" data-end="3023"><strong data-start="3013" data-end="3023">Notes:</strong></h3>
<ul data-start="3024" data-end="3109">
<li data-start="3024" data-end="3056">
<p data-start="3026" data-end="3056">Immediately exits the function</p>
</li>
<li data-start="3057" data-end="3109">
<p data-start="3059" data-end="3109">Returning nothing is equivalent to returning <code data-start="3104" data-end="3109">nil</code></p>
</li>
</ul>
<pre class="overflow-visible!" data-start="3111" data-end="3173"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-lua"><span><span>call test()
    </span><span><span class="hljs-keyword">return</span></span><span>
    </span><span><span class="hljs-built_in">print</span></span><span>(</span><span><span class="hljs-string">"never runs"</span></span><span>)
done
</span></span></code></div></div></pre>
<hr data-start="3175" data-end="3178">
