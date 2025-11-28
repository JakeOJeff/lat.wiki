<h1 data-start="3892" data-end="3906"><strong data-start="3894" data-end="3906">5. Loops</strong></h1>
<p data-start="3908" data-end="3987">LAT supports a single loop type: the <code data-start="3945" data-end="3951">when</code> loop, which behaves like a <code data-start="3979" data-end="3986">while</code>.</p>
<hr data-start="3989" data-end="3992">
<h2 data-start="3994" data-end="4024"><strong data-start="3997" data-end="4024">5.1 While Loop (<code data-start="4015" data-end="4021">when</code>)</strong></h2>
<pre class="overflow-visible!" data-start="4026" data-end="4067"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-ruby"><span><span><span class="hljs-keyword">when</span></span><span> (condition)
    ...
done
</span></span></code></div></div></pre>
<h3 data-start="4069" data-end="4082"><strong data-start="4073" data-end="4082">Rules</strong></h3>
<ul data-start="4083" data-end="4179">
<li data-start="4083" data-end="4135">
<p data-start="4085" data-end="4135">Condition is checked before every loop iteration</p>
</li>
<li data-start="4136" data-end="4179">
<p data-start="4138" data-end="4179">Loop stops when condition becomes false</p>
</li>
</ul>
<h3 data-start="4181" data-end="4192">Example</h3>
<pre class="overflow-visible!" data-start="4194" data-end="4260"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-lua"><span><span>nat i = </span><span><span class="hljs-number">0</span></span><span>

when (i &lt; </span><span><span class="hljs-number">5</span></span><span>)
    </span><span><span class="hljs-built_in">print</span></span><span>(i)
    i = i + </span><span><span class="hljs-number">1</span></span><span>
done
</span></span></code></div></div></pre>
<hr data-start="4262" data-end="4265">
<h2 data-start="4267" data-end="4299"><strong data-start="4270" data-end="4299">5.2 Infinite Loop Example</strong></h2>
<pre class="overflow-visible!" data-start="4301" data-end="4349"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-lua"><span><span>when (</span><span><span class="hljs-literal">true</span></span><span>)
    </span><span><span class="hljs-built_in">print</span></span><span>(</span><span><span class="hljs-string">"looping"</span></span><span>)
done
</span></span></code></div></div></pre>
<p data-start="4351" data-end="4370">(Use with caution.)</p>
<hr data-start="4372" data-end="4375">
