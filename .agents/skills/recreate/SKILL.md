---
name: recreate
description: Recreate a reference (a logo, icon or pattern as PNG, SVG or an image pasted into the chat) as a Geometrica artwork through WebMCP, rebuilding its construction from presets, repetitions and color ramps instead of copying its outline. Use whenever the user pastes or points to a logo or image and wants it rebuilt, recreated, redrawn or imitated in Geometrica or "in this app", even without naming the skill.
argument-hint: [path to reference] [hints]
---

Recreate the reference as a Geometrica artwork. The reference is a file whose path is the first word of `$ARGUMENTS`, or, when that word is no existing path, the picture the user pasted into the conversation. Every other word is a hint from the user and outranks your own analysis.

Your target is the reference's **construction**: the rule that generates it, a shape repeated so many times, at such a distance, turned around such a center. Every reference has one, a company's logo above all. Where likeness and construction conflict, the construction wins: a geometric reinterpretation whose rule shows beats a traced copy. A recreation that shares the construction but misses a color is a success; one that copies the outline without a repetition is not. Name things by [GLOSSARY.md](../../../GLOSSARY.md).

## 1. Read the reference

- **PNG**: look at it. Where a count, a radius or a color decides the construction, measure it (see _Measuring_ in [recipes.md](recipes.md)); scripts go to the scratchpad, with the Python standard library and `sips` only.
- **SVG**: read it as measurements: coordinates, colors, counts, angles, stroke widths.
- **Pasted reference**: there is no file to measure, so read counts, proportions and colors by eye. Where a count or a radius decides the construction and you cannot tell it reliably, ask the user for the file path rather than guess.

Done when you know the background color, every distinct color, and for each shape its count, size and arrangement.

## 2. Find the construction

Read [recipes.md](recipes.md) first: it holds what the engine can and cannot do, learned in earlier recreations.

Write the construction in three to five lines, one per layer: shape (a preset, or a custom shape), repetition (amount, shrink, rotation, rotation center, scale), color ramp. Rules:

- **At most four layers, ideally one per color.** When the reference needs more, say so now and name what each extra layer buys.
- **Presets first.** A custom shape holds exactly one unit the repetition repeats: one petal, one dot, one stroke. From an SVG reference you may take the path of that one unit; the repetition draws the rest.
- **Look for the repetition first.** Most references, a company's logo above all, hide one: n equal petals or spokes around a center (a ring), equal cells in columns and rows (a lattice), nested outlines that shrink, a shape mirrored by a half turn (`amount` 2, `rotation` 180). Find that unit and let the repetition draw the instances, even where the reference's SVG draws each one separately.
- **No repetition to find?** Impose one: at least 3 instances, the first one the reference's form, the others shrinking, scaling or turning inward, set apart by the sequence gradient. List it as a deliberate deviation.
- **Letterforms and wordmarks** are the costliest shape: each glyph is a custom path, and paths eat the link budget (see _Limits_ in recipes.md). Rebuild the symbol; drop the wordmark, or reduce it to a simple preset placeholder, and list it under deviations.
- **Fit a non-square reference** whole and centered into the 1024 px surface; the margin takes the reference's background color. A transparent PNG gets `background.opacity` 0.

Check every layer against these rules before you build; they hold for the finished artwork, not for the build steps of step 4. A rule you break is a construction you missed:

- **(a)** Every layer but at most one has `amount` ≥ 2. That one may be a single instance only for a small accent (a dot in the middle), never the reference's main form.
- **(b)** A custom path holds no part the repetition could draw: parts that one turn, shrink or scale carries into each other come from the repetition, never from the path. Parts that differ may share a path (the cells of one sector, dots at different distances for different colors). The one exception is nesting a layer cannot turn and shrink at once (see _Repetition_ in recipes.md); list it as a deviation.
- **(c)** A custom path stays below 400 characters.

Done when every visible element of the reference belongs to a layer, or is listed as dropped with its reason, and every layer passes (a) to (c).

## 3. Open Geometrica

1. `curl -s -o /dev/null -w '%{http_code}' http://localhost:5173/geometrica/` must print 200. Otherwise start `npm run dev` in the background and repeat until it does.
2. Open `http://localhost:5173/geometrica/` in a new tab with Claude in Chrome (`tabs_context_mcp`, `tabs_create_mcp`, `navigate`).
3. In `javascript_tool`, `(await document.modelContext.getTools()).map((t) => t.name)` lists `get_artwork` and `set_artwork`. Without `document.modelContext` the browser lacks WebMCP: tell the user, and stop.

Done when both artwork tools are listed.

## 4. Build

Call `set_artwork` in `javascript_tool`; `executeTool` takes the tool object and the input as an object:

```js
const mc = document.modelContext;
const tool = (await mc.getTools()).find((t) => t.name === 'set_artwork');
await mc.executeTool(tool, { background: { … }, layers: [ … ] });
```

The field descriptions live in [artworkTools.ts](../../../src/lib/artworkTools.ts), the bounds in [ranges.ts](../../../src/config/ranges.ts), the color ramps in [colorInterPolators.ts](../../../src/config/colorInterPolators.ts) (custom ramps spelled out, the rest from d3-scale-chromatic).

Build the construction step by step, the way it generates the artwork:

1. Set the first layer's shape alone, `amount` 1, and capture it (as in step 5): it must match one unit of the reference.
2. Add its repetition (`amount`, shrink as `distance`, `rotation`, rotation center, `scale`) and capture again.
3. Repeat 1 and 2 for each further layer, on top of the ones already built.

Each step is one `set_artwork` call with the whole artwork so far. Done when the last step returns "Artwork replaced." Any other answer lists the reasons; correct the input and call again.

## 5. Compare and correct

Up to three rounds, not counting the build steps of step 4: read the surface's place with `document.querySelector('svg[viewBox="0 0 1024 1024"]').getBoundingClientRect()` right before each capture (it moves when the panel changes), and capture exactly that region with the `computer` action `zoom`. The region is in the screenshot's coordinate frame, which every `screenshot` reports (e.g. `1568x741`) and which can be smaller than the page: multiply the rect by frame width / `innerWidth`. Set it beside the reference and compare counts, proportions, positions, colors and stroke weights. Correct the largest deviation: `get_artwork` returns the artwork as a JSON string; parse it, drop `selectedLayer`, change what is off, and pass it to `set_artwork`.

Done when the capture shows the reference's construction, or after the third round.

## 6. Report

Leave the tab open, so the user sees the artwork.

1. The link: `location.href` through `javascript_tool`.
2. The construction as built, one line per layer: shape, repetition, color ramp.
3. Every deviation from the reference, each with its reason (an engine limit, the layer budget, a hint).
4. Proposed recipes: what this run taught about the engine, one line each, phrased so it helps with any reference. Add them to [recipes.md](recipes.md) once the user agrees.
