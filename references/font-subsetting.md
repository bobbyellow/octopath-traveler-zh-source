# Font subsetting & glyph analysis (fontTools)

When a mod embeds a large CJK font (e.g. Droid Sans Fallback) and you want to shrink it, understand glyph structure before trying to delete glyphs.

## Glyphs ≠ characters
- A font has `numGlyphs` (from `maxp`); only glyphs present in a cmap subtable are "mapped" to codepoints. The rest are "orphans" (no cmap entry).
- Orphans are often NOT junk: they are **component glyphs** referenced by composite glyphs. A hanzi such as 藏 can be a composite of two orphan component glyphs. Measure component references before deleting anything.

## Pitfall: orphan glyphs the subsetter refuses to drop are usually correct
`pyftsubset` / `Subsetter.populate()` silently pulls back any glyph referenced as a component by a kept glyph. If you try to delete orphan glyphs and the output size doesn't drop, the subsetter is correctly keeping needed components — not a bug. Confirm by inspecting components:
```python
from fontTools.ttLib import TTFont
f = TTFont('font.ttf')
g = f.getGlyphOrder()
glyf = f['glyf']
used = set()
for name in g:
    gl = glyf[name]
    if gl.isComposite():
        for c in gl.components:
            used.add(c.glyphName)
mapped = set(f.getBestCmap().values())
orphans = set(g) - mapped - {'.notdef'}
print('orphans:', len(orphans), '| orphans used as components:', len(orphans & used))
```
If `orphans & used` is large, the font is already tight and orphan removal gains little — pivot to dropping whole cmap ranges or to other size levers instead.

## When subsetting DOES help
- Drop cmap ranges you don't need (keep only characters the game actually uses). Measure the game's real character set first; if it is far smaller than the font's cmap, `--unicodes`/`--text-file` subsetting shrinks a lot.
- `--desubroutinize`, `--no-hinting`, and dropping unused tables/languages give modest extra wins.

## Measure, don't guess
- The `glyf` table dominates size; use `loca` offsets for per-glyph byte spans (`head.indexToLocFormat` tells you 16- vs 32-bit offsets).
- Compare FINAL file sizes after each lever; intermediate "compressed" numbers mislead.