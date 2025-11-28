[ WIP : NOT DEPENDABLE ]

## # 0. Introduction

This guide describes the syntax and behavior of the LAT language.
It covers variables, expressions, functions, control flow, printing, returning values, and additional language rules.

_LAT _is designed to be:

* **Readable **(inspired by Lua, Python, Ruby)

* **Minimal **(few keywords, clear block structures)

* **Safe **(explicit scoping, clean blocks)

* **Easy **to parse (consistent grammar)

This manual is organized into sections for easy Wiki navigation.

## # 1. Variables

LAT supports two main variable types:

* Global variables

* Local variables (nat)

## 1.1 Global Variables

A global variable is created simply by assigning to a name:

x = 10
x = x + 5

### Properties

* Exists for the entire program duration

* Can be accessed by any function

* Can be overwritten without restrictions

* Does not require a type annotation

**Behavior Example**
x = 2

call add()
    x = x + 10
done

add()
print(x)  -- prints 12

## # 1.2 Local Variables (nat)

Local variables must use the nat keyword:

nat score = 0
nat health = 100

### Properties

* Exists only within the current block

* Cannot be accessed outside the function

* Must be initialized at declaration

* Shadowing globals with the same name is allowed

**Example: Shadowing**
x = 50

call test()
    nat x = 5
    print(x)  -- prints 5 (local)
done

test()
print(x)      -- prints 50 (global)

## 2. Expressions

**Expressions **in LAT follow standard precedence:

* Parentheses

* Multiplication, Division

* Addition, Subtraction

* Comparisons

* Logical operators

### Supported operators
* Type	Operators
* Arithmetic	+ - * / %
* Comparison	== != > < >= <=
* Logic	and or not
* Unary	-value

Example Expressions
x = (10 + 2) * 3
check = (x > 20) and (x < 50)

3. Functions

Functions are defined using:

call <name>(args)
    ...
done


and called using:

name(args)

3.1 Function Definition
call multiply(a, b)
    return a * b
done

Rules

A function keyword must start with call

Ends with done

Arguments are comma-separated

Functions return nil if no return is specified

3.2 Function Calling
result = multiply(10, 3)

Arguments

Arguments can be:

Variables

Numbers

Strings

Return values

call sum(a, b)
    return a + b
done

print(sum(5, sum(2, 3)))

3.3 Returning Values
return <value>

Notes:

Immediately exits the function

Returning nothing is equivalent to returning nil

call test()
    return
    print("never runs")
done

4. Conditionals

LAT uses if, elif, and else for branching.

4.1 Basic If Statement
if (condition)
    [body]
done

Rules

Condition must be inside parentheses

Body executes only if true

Ends with done

Example
if (x < 10)
    print("small")
done

4.2 If–Elif–Else Chain
if (cond1)
    ...
elif (cond2)
    ...
else
    ...
done

Notes

You may have multiple elif sections

else must come last

The chain ends with one done

Detailed Example
if (score > 90)
    print("A")
elif (score > 75)
    print("B")
elif (score > 60)
    print("C")
else
    print("Fail")
done

5. Loops

LAT supports a single loop type: the when loop, which behaves like a while.

5.1 While Loop (when)
when (condition)
    ...
done

Rules

Condition is checked before every loop iteration

Loop stops when condition becomes false

Example
nat i = 0

when (i < 5)
    print(i)
    i = i + 1
done

5.2 Infinite Loop Example
when (true)
    print("looping")
done


(Use with caution.)

6. Switch Expressions

Switch statements offer clean multi-branching.

6.1 Basic Structure
switch value
    e to case1
        [body]
    to case2
        [body]
done

Case Keywords

e to = "equals to" (primary case)

to = regular case

Rules

Switch compares value against each case

First matching case executes

No fall-through (each case is isolated)

Must end with done

6.2 Example
score = 2

switch score
    e to 1
        print("one")
    to 2
        print("two")
    to 3
        print("three")
done

Output:
two

7. Print Statements
print(value)

Capabilities

Prints numbers

Prints strings

Prints expressions

Prints function results

print("Hello")
print(5 + 10)
print(sum(3, 4))

8. Return Statement
return value

Notes

Ends function immediately

If value is omitted, defaults to nil<html>
<body>
<!--StartFragment--><h1 data-start="364" data-end="385"><strong data-start="366" data-end="385">0. Introduction</strong></h1>
<p data-start="387" data-end="572">This guide describes the syntax and behavior of the LAT language.<br data-start="452" data-end="455">
It covers variables, expressions, functions, control flow, printing, returning values, and additional language rules.</p>
<p data-start="574" data-end="596">LAT is designed to be:</p>
<ul data-start="598" data-end="782">
<li data-start="598" data-end="644">
<p data-start="600" data-end="644"><strong data-start="600" data-end="612">Readable</strong> (inspired by Lua, Python, Ruby)</p>
</li>
<li data-start="645" data-end="697">
<p data-start="647" data-end="697"><strong data-start="647" data-end="658">Minimal</strong> (few keywords, clear block structures)</p>
</li>
<li data-start="698" data-end="741">
<p data-start="700" data-end="741"><strong data-start="700" data-end="708">Safe</strong> (explicit scoping, clean blocks)</p>
</li>
<li data-start="742" data-end="782">
<p data-start="744" data-end="782"><strong data-start="744" data-end="761">Easy to parse</strong> (consistent grammar)</p>
</li>
</ul>
<p data-start="784" data-end="848">This manual is organized into sections for easy Wiki navigation.</p>
<hr data-start="850" data-end="853">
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
<h1 data-start="5012" data-end="5037"><strong data-start="5014" data-end="5037">7. Print Statements</strong></h1>
<pre class="overflow-visible!" data-start="5039" data-end="5062"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-lua"><span><span><span class="hljs-built_in">print</span></span><span>(value)
</span></span></code></div></div></pre>
<h3 data-start="5064" data-end="5080">Capabilities</h3>
<ul data-start="5081" data-end="5169">
<li data-start="5081" data-end="5099">
<p data-start="5083" data-end="5099">Prints numbers</p>
</li>
<li data-start="5100" data-end="5118">
<p data-start="5102" data-end="5118">Prints strings</p>
</li>
<li data-start="5119" data-end="5141">
<p data-start="5121" data-end="5141">Prints expressions</p>
</li>
<li data-start="5142" data-end="5169">
<p data-start="5144" data-end="5169">Prints function results</p>
</li>
</ul>
<pre class="overflow-visible!" data-start="5171" data-end="5227"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-lua"><span><span><span class="hljs-built_in">print</span></span><span>(</span><span><span class="hljs-string">"Hello"</span></span><span>)
</span><span><span class="hljs-built_in">print</span></span><span>(</span><span><span class="hljs-number">5</span></span><span> + </span><span><span class="hljs-number">10</span></span><span>)
</span><span><span class="hljs-built_in">print</span></span><span>(sum(</span><span><span class="hljs-number">3</span></span><span>, </span><span><span class="hljs-number">4</span></span><span>))
</span></span></code></div></div></pre>
<hr data-start="5229" data-end="5232">
<h1 data-start="5234" data-end="5259"><strong data-start="5236" data-end="5259">8. Return Statement</strong></h1>
<pre class="overflow-visible!" data-start="5261" data-end="5284"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-lua"><span><span><span class="hljs-keyword">return</span></span><span> value
</span></span></code></div></div></pre>
<h3 data-start="5286" data-end="5299"><strong data-start="5290" data-end="5299">Notes</strong></h3>
<ul data-start="5300" data-end="5374">
<li data-start="5300" data-end="5329">
<p data-start="5302" data-end="5329">Ends function immediately</p>
</li>
<li data-start="5330" data-end="5374">
<p data-start="5332" data-end="5374">If <code data-start="5335" data-end="5342">value</code> is omitted, defaults to <code data-start="5367" data-end="5372">nil</code></p></li></ul><!--EndFragment-->
</body>
</html>