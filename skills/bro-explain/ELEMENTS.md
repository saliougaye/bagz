# Elements

Every element is already styled in `template.html`. Copy the markup, change the words. No inline styles except the variables listed (`--h`, `--w`, `--n`, `--a`, `--b`, `--m`).

## A page

```html
<article class="page" id="start" data-guide="Guide title" data-lang="it" data-group="Start here" data-nav="Start">
  <header class="hero"><p class="eyebrow">Guide · topic</p><h1>Title with a <em>key phrase</em></h1><p class="lede">The answer in one or two sentences.</p></header>
  <div class="kpis">…</div>                       <!-- optional, right under the hero -->
  <section><h2>Title that states the conclusion</h2> … </section>
</article>
```

- One `<article class="page">` per page, in reading order. The first one is the home page and is the only one with `data-guide` (guide title, shown in the sidebar and the tab) and `data-lang` (`it`, `en`…).
- `id`: short kebab-case, unique, it becomes the URL (`#volumes`). `data-group`: sidebar group label, repeat it on consecutive pages of the same group. `data-nav`: shorter sidebar label, optional (default: the `h1`).
- Sidebar, section index, section numbers and prev/next build themselves. Section ids are automatic; link a page with `<a href="#page-id">`.
- Escape `<`, `>`, `&` in text and code.

## Text and blocks

| Element | Markup |
| --- | --- |
| Key number | `<div class="kpis"><div class="kpi"><span class="k">Label</span><span class="tag">▼ 8%</span><b>€ 349</b><small>context</small></div>…</div>` |
| Tag | `<span class="tag">` green · `.alt` burgundy · `.info` blue · `.open` ochre · `.flat` grey · `.solid` filled |
| Callout | `<p class="callout">` in short (green) · `.info` note · `.warn` warning · `.open` to decide · `data-label="…"` custom label |
| Pull quote | `<blockquote class="pull">Sentence with a <em>highlighted part</em>.</blockquote>` |
| Steps | `<ol class="steps"><li><b>Action</b><span>detail</span></li>…</ol>` · as cards: `<div class="scards"><div><b>…</b><span>…</span></div>…</div>` |
| Code | `<pre><code>…</code></pre>` · inline `<code>` |
| Image | `<figure class="shot"><img src="…" alt="…"><figcaption>…</figcaption></figure>` |

## Comparing

| Element | Markup |
| --- | --- |
| Table | `<div class="tbl"><table>…</table></div>` · `td.name` dark text · `.r` right-aligned · `tr.best` highlighted row |
| Comparison | `<div class="tbl"><table class="cmp" data-best="2"><tr><th></th><th><b>Name</b><small>note</small></th>…</tr><tr><td>Criterion</td><td><span class="y">✓</span> text</td><td><span class="n">—</span></td></tr></table></div>` · `data-best` = chosen column (2–5) |
| Options | `<div class="options"><article class="opt pick"><span class="tag">Recommended</span><h3>Name</h3><p>One line.</p><ul class="pm"><li>pro</li><li class="no">con</li></ul></article>…</div>` |

## Charts

One accent per chart: the bar that matters in green (`.hi`), the rest neutral.

| Element | Markup |
| --- | --- |
| Vertical bars | `<figure class="chart"><div class="vbars"><div style="--h:75"><b>18</b><span>W3</span></div><div class="hi" style="--h:100">…</div></div><figcaption>…</figcaption></figure>` · `--h` 0–100 |
| Horizontal bars | `<figure class="chart"><div class="hbars"><span>Item</span><i style="--w:66"></i><b>€ 61</b><span>Other</span><i class="hi" style="--w:90"></i><b>€ 83</b></div></figure>` |
| Line | `<figure class="chart line"><svg viewBox="0 0 100 50" preserveAspectRatio="none"><polygon points="0,50 0,30 50,20 100,10 100,50"/><polyline points="0,30 50,20 100,10"/></svg><div class="x"><span>start</span><span>end</span></div></figure>` · y 0 = top |
| Pie | `<figure class="chart pie"><div class="disc" style="background:conic-gradient(var(--accent) 0 46%, var(--c2) 46% 73%, var(--second) 73% 100%)"><span class="on" style="--m:23"><b>46%</b>Name</span>…</div><div><div class="ptotal"><span>Total</span><b>€ 210</b></div><div class="plegend"><i class="c1"></i><span>Name</span><span>€ 96</span>…</div></div></figure>` · `--m` = slice midpoint % · `.on` light text on dark slice |
| Trend in a table | `<svg class="spark" viewBox="0 0 100 30" preserveAspectRatio="none"><polyline points="0,5 50,12 100,25"/></svg>` · `.bad` burgundy · `.flat` grey |

## Diagrams

Pick the one whose shape matches the idea. Each sits in the section right after one line saying what to look at.

| Shows | Element | Markup |
| --- | --- | --- |
| A linear path | Flow | `<div class="flow"><div class="node"><b>Step</b><small>note</small></div><div class="node on">…</div></div>` · 2–5 nodes, arrows add themselves |
| Stacked levels | Layers | `<div class="layers"><div class="layer"><span class="k">Layer</span><div><i>A</i><i class="on">B</i></div></div>…</div>` |
| Phases over time | Phases | `<div class="phases"><div class="phase done"><span class="k">Week 1</span><b>Name</b><small>note</small></div>…</div>` · `.done` · `.now` |
| Who talks to whom | Sequence | see below |
| What runs where | Iso | see below |
| Anything else (branches, cycles, a mechanism) | SVG | see below |

### Sequence

```html
<div class="seq" style="--n:3"><b>Browser</b><b>Server</b><b>DB</b>
  <i style="--a:1;--b:2">GET /</i>
  <i class="on" style="--a:2;--b:3">SELECT</i>
  <i class="r l" style="--a:2;--b:1">200 OK</i></div>
```

`--n` = number of actors (`<b>`, 2–5). Each `<i>` is one message from actor `--a` to actor `--b` (1-based). `.l` when the arrow points left (`--b` < `--a`), `.r` reply (dashed, grey), `.on` the message that matters. 3–8 messages, labels of a few words.

### Iso: system architecture in 3D

Inside a figure, one call. The script lays everything out; you only say what runs where.

```html
<figure class="chart iso-fig"><script>iso({ title: 'Mac mini', zones: [
  { id: 'dev', title: 'Devices' },                                  // on the floor, left to right as a request travels
  { id: 'host', title: 'Mac mini M4' },                             // named by `in` below → becomes a machine
  { id: 'docker', title: 'Docker', in: 'host', tone: 'c1', cols: 3 }, // a coloured group on the machine
  { id: 'data', title: 'Storage', tone: 'c2' } ],
  nodes: [
  { id: 'phone', zone: 'dev', kind: 'device', icon: 'phone', title: 'iPhone', what: 'Uploads photos.' },
  { id: 'proxy', zone: 'host', kind: 'network', icon: 'gateway', title: 'Caddy', sub: ':443', what: 'The only way in.' },
  { id: 'app', zone: 'docker', icon: 'photo', title: 'Immich', what: 'Photos and videos.' },
  { id: 'ssd', zone: 'data', kind: 'data', icon: 'drive', title: 'SSD', what: 'Originals.' },
  { id: 'b2', zone: 'data', kind: 'data', icon: 'cloud', title: 'B2', dashed: true, what: 'Off-site copy.' } ],
  edges: [{ from: 'phone', to: 'proxy', text: 'HTTPS' }, { from: 'proxy', to: 'app' }, { from: 'app', to: 'ssd' }, { from: 'ssd', to: 'b2', text: 'nightly' }] })</script>
<figcaption>Architecture</figcaption></figure>
```

- Zones without `in` stand on the floor; a zone that others name in `in` is a machine holding them as coloured groups (`cols` per row, default 4). Nodes whose zone is the machine itself stand at its left edge: use it for the way in.
- `kind`: `service` (default, slab) · `data` (stack: only what really stores data) · `network` (puck) · `device` (thin slab).
- `icon`: app server db disk drive cloud network gateway globe shield laptop phone desktop user chip media photo doc code api terminal pulse dashboard chart map person search lock key mail queue cache gear bell home.
- `tone`: `c1` green, `c2` blue, `c3` ochre, at most three; leave the outside world and the machine neutral.
- `title` one or two words. `what` one short sentence, shown when the reader selects the block. `dashed: true` for on-demand parts.
- 6–16 blocks. More: split into one map for the whole and one per machine. A spec error shows as a red callout in place of the drawing.

### SVG

For branches, cycles or a mechanism none of the above fits. Draw on a grid, keep it small: 3–8 boxes, labels of one to three words.

```html
<figure class="chart"><svg class="sv" viewBox="0 0 640 200">
  <rect class="b" x="10" y="70" width="150" height="56" rx="10"/><text class="t" x="85" y="98">Upload</text>
  <rect class="b open" x="245" y="70" width="150" height="56" rx="10"/><text class="t" x="320" y="98">Space left?</text>
  <rect class="b on" x="480" y="10" width="150" height="56" rx="10"/><text class="t" x="555" y="38">Save</text>
  <path class="ln" d="M160 98H243"/><path class="ln on" d="M395 90L478 40"/>
  <text class="m" x="420" y="56">yes</text>
</svg><figcaption>…</figcaption></figure>
```

Classes: box `.b` (`.on` green, `.alt` burgundy, `.info` blue, `.open` ochre, `.soft` background, `.ghost` dashed) · label `.t` (centred on x/y) · small caps label `.m` · arrow `.ln` (`.on` green, `.d` dashed, `.no` without head). Colours follow the theme: never write `fill` or `stroke` by hand. Width 640, height as needed; nothing beyond the viewBox.
