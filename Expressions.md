<h1 data-start="1869" data-end="1889"><strong data-start="1871" data-end="1889">2. Expressions</strong></h1>
<p data-start="1891" data-end="1937">Expressions in LAT follow standard precedence:</p>
<ol data-start="1939" data-end="2052">
<li data-start="1939" data-end="1955">
<p data-start="1942" data-end="1955">Parentheses</p>
</li>
<li data-start="1956" data-end="1985">
<p data-start="1959" data-end="1985">Multiplication, Division</p>
</li>
<li data-start="1986" data-end="2012">
<p data-start="1989" data-end="2012">Addition, Subtraction</p>
</li>
<li data-start="2013" data-end="2029">
<p data-start="2016" data-end="2029">Comparisons</p>
</li>
<li data-start="2030" data-end="2052">
<p data-start="2033" data-end="2052">Logical operators</p>
</li>
</ol>
<h3 data-start="2054" data-end="2081"><strong data-start="2058" data-end="2081">Supported operators</strong></h3>
<div class="_tableContainer_1rjym_1"><div tabindex="-1" class="group _tableWrapper_1rjym_13 flex w-fit flex-col-reverse">
Type | Operators
-- | --
Arithmetic | + - * / %
Comparison | == != > < >= <=
Logic | and or not
Unary | -value

</div></div>
<h3 data-start="2236" data-end="2263"><strong data-start="2240" data-end="2263">Example Expressions</strong></h3>
<pre class="overflow-visible!" data-start="2265" data-end="2322"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-lua"><span><span>x = (</span><span><span class="hljs-number">10</span></span><span> + </span><span><span class="hljs-number">2</span></span><span>) * </span><span><span class="hljs-number">3</span></span><span>
check = (x &gt; </span><span><span class="hljs-number">20</span></span><span>) </span><span><span class="hljs-keyword">and</span></span><span> (x &lt; </span><span><span class="hljs-number">50</span></span><span>)
</span></span></code></div></div></pre>
<hr data-start="2324" data-end="2327">
t-->