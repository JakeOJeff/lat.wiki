<h1 data-start="3180" data-end="3201"><strong data-start="3182" data-end="3201">4. Conditionals</strong></h1>
<p data-start="3203" data-end="3251">LAT uses <code data-start="3212" data-end="3216">if</code>, <code data-start="3218" data-end="3224">elif</code>, and <code data-start="3230" data-end="3236">else</code> for branching.</p>
<hr data-start="3253" data-end="3256">
<h2 data-start="3258" data-end="3287"><strong data-start="3261" data-end="3287">4.1 Basic If Statement</strong></h2>
<pre class="overflow-visible!" data-start="3289" data-end="3330"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-lua"><span><span><span class="hljs-keyword">if</span></span><span> (condition)
    [body]
done
</span></span></code></div></div></pre>
<h3 data-start="3332" data-end="3345"><strong data-start="3336" data-end="3345">Rules</strong></h3>
<ul data-start="3346" data-end="3436">
<li data-start="3346" data-end="3386">
<p data-start="3348" data-end="3386">Condition must be inside parentheses</p>
</li>
<li data-start="3387" data-end="3417">
<p data-start="3389" data-end="3417">Body executes only if true</p>
</li>
<li data-start="3418" data-end="3436">
<p data-start="3420" data-end="3436">Ends with <code data-start="3430" data-end="3436">done</code></p>
</li>
</ul>
<h3 data-start="3438" data-end="3449">Example</h3>
<pre class="overflow-visible!" data-start="3451" data-end="3497"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-lua"><span><span><span class="hljs-keyword">if</span></span><span> (x &lt; </span><span><span class="hljs-number">10</span></span><span>)
    </span><span><span class="hljs-built_in">print</span></span><span>(</span><span><span class="hljs-string">"small"</span></span><span>)
done
</span></span></code></div></div></pre>
<hr data-start="3499" data-end="3502">
<h2 data-start="3504" data-end="3533"><strong data-start="3507" data-end="3533">4.2 If–Elif–Else Chain</strong></h2>
<pre class="overflow-visible!" data-start="3535" data-end="3606"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-python"><span><span><span class="hljs-keyword">if</span></span><span> (cond1)
    ...
</span><span><span class="hljs-keyword">elif</span></span><span> (cond2)
    ...
</span><span><span class="hljs-keyword">else</span></span><span>
    ...
done
</span></span></code></div></div></pre>
<h3 data-start="3608" data-end="3621"><strong data-start="3612" data-end="3621">Notes</strong></h3>
<ul data-start="3622" data-end="3726">
<li data-start="3622" data-end="3663">
<p data-start="3624" data-end="3663">You may have multiple <code data-start="3646" data-end="3652">elif</code> sections</p>
</li>
<li data-start="3664" data-end="3689">
<p data-start="3666" data-end="3689"><code data-start="3666" data-end="3672">else</code> must come last</p>
</li>
<li data-start="3690" data-end="3726">
<p data-start="3692" data-end="3726">The chain ends with <strong data-start="3712" data-end="3719">one</strong> <code data-start="3720" data-end="3726">done</code></p>
</li>
</ul>
<h3 data-start="3728" data-end="3748">Detailed Example</h3>
<pre class="overflow-visible!" data-start="3750" data-end="3885"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-lua"><span><span><span class="hljs-keyword">if</span></span><span> (score &gt; </span><span><span class="hljs-number">90</span></span><span>)
    </span><span><span class="hljs-built_in">print</span></span><span>(</span><span><span class="hljs-string">"A"</span></span><span>)
elif (score &gt; </span><span><span class="hljs-number">75</span></span><span>)
    </span><span><span class="hljs-built_in">print</span></span><span>(</span><span><span class="hljs-string">"B"</span></span><span>)
elif (score &gt; </span><span><span class="hljs-number">60</span></span><span>)
    </span><span><span class="hljs-built_in">print</span></span><span>(</span><span><span class="hljs-string">"C"</span></span><span>)
</span><span><span class="hljs-keyword">else</span></span><span>
    </span><span><span class="hljs-built_in">print</span></span><span>(</span><span><span class="hljs-string">"Fail"</span></span><span>)
done
</span></span></code></div></div></pre>
<hr data-start="3887" data-end="3890">
