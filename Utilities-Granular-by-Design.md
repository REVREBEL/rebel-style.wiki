# Utilities Granular by Design

Rebel Style uses a single side in utility-class naming, used consistently in frameworks like Tailwind, Bootstrap, and many other design-system CSS libraries. It follows this pattern below with a belief that utility classes are supposed to be single-responsibility — one thing, done well. 
--

🔤 1. px / mx = established utility naming shorthand

These two-letter prefixes come from popular utility-first frameworks like Tailwind CSS and Bootstrap, and they’re widely recognized:

p → padding

m → margin

x → horizontal (left + right)

y → vertical (top + bottom)

So:

px-7 = padding-left + padding-right

mx-7 = margin-left + margin-right

py-4 = padding-top + padding-bottom

It’s concise, predictable, and easy to scan when you have hundreds of small utilities.
--
<br>

## Common one-side margin/padding utility naming

<div class="_tableContainer_1rjym_1"><div tabindex="-1" class="group _tableWrapper_1rjym_13 flex w-fit flex-col-reverse">
Side | Margin prefix | Padding prefix | Meaning
-- | -- | -- | --
Top | mt-* | pt-* | margin-top / padding-top
Right | mr-* | pr-* | margin-right / padding-right
Bottom | mb-* | pb-* | margin-bottom / padding-bottom
Left | ml-* | pl-* | margin-left / padding-left

</div></div>

<h3 data-start="242" data-end="294">📐 Common one-side margin/padding utility naming</h3>
<div class="_tableContainer_1rjym_1"><div tabindex="-1" class="group _tableWrapper_1rjym_13 flex w-fit flex-col-reverse">
Side | Margin prefix | Padding prefix | Meaning
-- | -- | -- | --
Top | mt-* | pt-* | margin-top / padding-top
Right | mr-* | pr-* | margin-right / padding-right
Bottom | mb-* | pb-* | margin-bottom / padding-bottom
Left | ml-* | pl-* | margin-left / padding-left

--
<br>

</div></div>
<p data-start="731" data-end="742">✅ Examples:</p>
<pre class="overflow-visible!" data-start="743" data-end="994"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-css"><span><span><span class="hljs-selector-class">.mt-4</span></span><span> { </span><span><span class="hljs-attribute">margin-top</span></span><span>: </span><span><span class="hljs-number">4rem</span></span><span>; }
</span><span><span class="hljs-selector-class">.mr-2</span></span><span> { </span><span><span class="hljs-attribute">margin-right</span></span><span>: </span><span><span class="hljs-number">2rem</span></span><span>; }
</span><span><span class="hljs-selector-class">.mb-1</span></span><span> { </span><span><span class="hljs-attribute">margin-bottom</span></span><span>: </span><span><span class="hljs-number">1rem</span></span><span>; }
</span><span><span class="hljs-selector-class">.ml-8</span></span><span> { </span><span><span class="hljs-attribute">margin-left</span></span><span>: </span><span><span class="hljs-number">8rem</span></span><span>; }

</span><span><span class="hljs-selector-class">.pt-4</span></span><span> { </span><span><span class="hljs-attribute">padding-top</span></span><span>: </span><span><span class="hljs-number">4rem</span></span><span>; }
</span><span><span class="hljs-selector-class">.pr-2</span></span><span> { </span><span><span class="hljs-attribute">padding-right</span></span><span>: </span><span><span class="hljs-number">2rem</span></span><span>; }
</span><span><span class="hljs-selector-class">.pb-1</span></span><span> { </span><span><span class="hljs-attribute">padding-bottom</span></span><span>: </span><span><span class="hljs-number">1rem</span></span><span>; }
</span><span><span class="hljs-selector-class">.pl-8</span></span><span> { </span><span><span class="hljs-attribute">padding-left</span></span><span>: </span><span><span class="hljs-number">8rem</span></span><span>; }</span></span></code></div></div></pre>

--
<br>

📊 Quick naming breakdown

m = margin

p = padding

t = top

r = right

b = bottom

l = left
--
<br>

Combine them → mt, pr, pb, etc.
(And for horizontal or vertical pairs, you’d use mx or py as mentioned before.)