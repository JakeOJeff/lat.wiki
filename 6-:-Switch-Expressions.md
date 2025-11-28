<h1 data-start="4377" data-end="4404"><strong data-start="4379" data-end="4404">6. Switch Expressions</strong></h1>
<p data-start="4406" data-end="4452">Switch statements offer clean multi-branching.</p>
<hr data-start="4454" data-end="4457">
<h2 data-start="4459" data-end="4485"><strong data-start="4462" data-end="4485">6.1 Basic Structure</strong></h2>
<pre class="overflow-visible!" data-start="4487" data-end="4574"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-java"><span><span><span class="hljs-keyword">switch</span></span><span> value
    e to case1
        [body]
    to case2
        [body]
done
</span></span></code></div></div></pre>
<h3 data-start="4576" data-end="4597"><strong data-start="4580" data-end="4597">Case Keywords</strong></h3>
<ul data-start="4598" data-end="4657">
<li data-start="4598" data-end="4635">
<p data-start="4600" data-end="4635"><code data-start="4600" data-end="4606">e to</code> = "equals to" (primary case)</p>
</li>
<li data-start="4636" data-end="4657">
<p data-start="4638" data-end="4657"><code data-start="4638" data-end="4642">to</code> = regular case</p>
</li>
</ul>
<h3 data-start="4659" data-end="4672"><strong data-start="4663" data-end="4672">Rules</strong></h3>
<ul data-start="4673" data-end="4820">
<li data-start="4673" data-end="4718">
<p data-start="4675" data-end="4718">Switch compares <code data-start="4691" data-end="4698">value</code> against each case</p>
</li>
<li data-start="4719" data-end="4751">
<p data-start="4721" data-end="4751">First matching case executes</p>
</li>
<li data-start="4752" data-end="4795">
<p data-start="4754" data-end="4795">No fall-through (each case is isolated)</p>
</li>
<li data-start="4796" data-end="4820">
<p data-start="4798" data-end="4820">Must end with <code data-start="4812" data-end="4818">done</code></p>
</li>
</ul>
<hr data-start="4822" data-end="4825">
<h2 data-start="4827" data-end="4845"><strong data-start="4830" data-end="4845">6.2 Example</strong></h2>
<pre class="overflow-visible!" data-start="4847" data-end="4980"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-lua"><span><span>score = </span><span><span class="hljs-number">2</span></span><span>

switch score
    e to </span><span><span class="hljs-number">1</span></span><span>
        </span><span><span class="hljs-built_in">print</span></span><span>(</span><span><span class="hljs-string">"one"</span></span><span>)
    to </span><span><span class="hljs-number">2</span></span><span>
        </span><span><span class="hljs-built_in">print</span></span><span>(</span><span><span class="hljs-string">"two"</span></span><span>)
    to </span><span><span class="hljs-number">3</span></span><span>
        </span><span><span class="hljs-built_in">print</span></span><span>(</span><span><span class="hljs-string">"three"</span></span><span>)
done
</span></span></code></div></div></pre>
<h3 data-start="4982" data-end="4993">Output:</h3>
<pre class="overflow-visible!" data-start="4994" data-end="5005"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span><span class="hljs-attribute">two</span></span><span>
</span></span></code></div></div></pre>
<hr data-start="5007" data-end="5010">
