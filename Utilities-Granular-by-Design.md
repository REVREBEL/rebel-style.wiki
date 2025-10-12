# Utilities Granular by Design

Rebel Style uses a single side in utility-class naming, used consistently in frameworks like Tailwind, Bootstrap, and many other design-system CSS libraries. It follows this pattern below with a belief that utility classes are supposed to be single-responsibility — one thing, done well. 
--
<br>
<br>


### 1. px / mx = established utility naming shorthand
<br>
These two-letter prefixes come from popular utility-first frameworks like the ones listed above and they’re widely recognized:<br>

| 1st | 2nd | 3rd |
| ------ | ------- | ----- |
| p → padding | x → horizontal (left + right) | px-7 = padding-left + padding-right |
| m → margin |  y → vertical (top + bottom) | mx-7 = margin-left + margin-right |
| | | py-4 = padding-top + padding-bottom |

<br>
It’s concise, predictable, and easy to scan when you have hundreds of small utilities.
--
<br>
<br>

## Common one-side margin/padding utility naming<br>

| Side | Margin prefix | Padding prefix | Meaning |
| ------ | ------- | ----- | ----- |
| Top | mt-* | pt-* | margin-top / padding-top |
| Right | mr-* | pr-* | margin-right / padding-right |
| Bottom | mb-* | pb-* | margin-bottom / padding-bottom |
| Left | ml-* | pl-* | margin-left / padding-left |
--
<br>
<br>

### Examples:<br>
<pre class="overflow-visible!" data-start="743" data-end="994"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-css"><span><span><span class="hljs-selector-class">.mt-4</span></span><span> { </span><span><span class="hljs-attribute">margin-top</span></span><span>: </span><span><span class="hljs-number">4rem</span></span><span>; }
</span><span><span class="hljs-selector-class">.mr-2</span></span><span> { </span><span><span class="hljs-attribute">margin-right</span></span><span>: </span><span><span class="hljs-number">2rem</span></span><span>; }
</span><span><span class="hljs-selector-class">.mb-1</span></span><span> { </span><span><span class="hljs-attribute">margin-bottom</span></span><span>: </span><span><span class="hljs-number">1rem</span></span><span>; }
</span><span><span class="hljs-selector-class">.ml-8</span></span><span> { </span><span><span class="hljs-attribute">margin-left</span></span><span>: </span><span><span class="hljs-number">8rem</span></span><span>; }

</span><span><span class="hljs-selector-class">.pt-4</span></span><span> { </span><span><span class="hljs-attribute">padding-top</span></span><span>: </span><span><span class="hljs-number">4rem</span></span><span>; }
</span><span><span class="hljs-selector-class">.pr-2</span></span><span> { </span><span><span class="hljs-attribute">padding-right</span></span><span>: </span><span><span class="hljs-number">2rem</span></span><span>; }
</span><span><span class="hljs-selector-class">.pb-1</span></span><span> { </span><span><span class="hljs-attribute">padding-bottom</span></span><span>: </span><span><span class="hljs-number">1rem</span></span><span>; }
</span><span><span class="hljs-selector-class">.pl-8</span></span><span> { </span><span><span class="hljs-attribute">padding-left</span></span><span>: </span><span><span class="hljs-number">8rem</span></span><span>; }</span></span></code></div></div></pre>
<br>


### Quick naming breakdown<br>

| Margin prefix | Side  | Padding prefix | 
| ------ | ------- | ----- |
| m = margin | t = top | {insert-value}x |
| p = padding | b = bottom | {insert-value}x |
| | r = right | {insert-value}x |
| | l = left | {insert-value}x |

<br>
<br>

Combine them → mt, pr, pb, etc.
(And for horizontal or vertical pairs, you’d use mx or py as mentioned before.)