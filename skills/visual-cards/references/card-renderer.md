# Card renderer (Pillow)

Write this code to a temporary file in the working folder (for example `make_cards.py`), install Pillow if it is missing, and run it with `python3 make_cards.py --spec spec.json --out ./cards`. It draws on the user's machine only and makes no network calls.

```python
#!/usr/bin/env python3
"""Render branded social cards / carousel slides from a JSON spec. Needs Pillow."""
import argparse, json, os, glob, textwrap
from PIL import Image, ImageDraw, ImageFont

def font(size, bold=True):
    names = ["DejaVuSans-Bold.ttf", "Arial Bold.ttf", "arialbd.ttf"] if bold else ["DejaVuSans.ttf", "Arial.ttf", "arial.ttf"]
    for n in names:
        for p in glob.glob("/usr/share/fonts/**/" + n, recursive=True) + glob.glob("/Library/Fonts/" + n) + glob.glob("C:/Windows/Fonts/" + n):
            return ImageFont.truetype(p, size)
    return ImageFont.load_default()

def wrap(draw, text, fnt, width):
    words, lines, cur = text.split(), [], ""
    for w in words:
        t = (cur + " " + w).strip()
        if draw.textlength(t, font=fnt) <= width: cur = t
        else:
            if cur: lines.append(cur)
            cur = w
    if cur: lines.append(cur)
    return lines

def fit(draw, text, width, max_h, start, bold=True):
    s = start
    while s > 18:
        f = font(s, bold); ls = wrap(draw, text, f, width)
        if len(ls) * s * 1.25 <= max_h: return f, ls, s
        s -= 4
    f = font(18, bold); return f, wrap(draw, text, f, width), 18

def render(spec, out):
    W, H = map(int, spec.get("size", "1080x1350").split("x"))
    bg, ac, fg = spec.get("bg", "#1A2550"), spec.get("accent", "#F5B731"), spec.get("fg", "#FFFFFF")
    brand = spec.get("brand", ""); slides = spec["slides"]; os.makedirs(out, exist_ok=True); files = []
    m = int(W * 0.08)
    for i, s in enumerate(slides, 1):
        im = Image.new("RGB", (W, H), bg); d = ImageDraw.Draw(im)
        d.rectangle((m, m, m + int(W * 0.12), m + 10), fill=ac)
        ops, y = [], 0
        if s.get("kicker"):
            kf = font(int(W * 0.03)); ops.append((y, s["kicker"].upper(), kf, ac)); y += int(W * 0.06)
        if s.get("stat"):
            sf, sl, ss = fit(d, s["stat"], W - 2 * m, H * 0.2, int(W * 0.18))
            for l in sl: ops.append((y, l, sf, ac)); y += int(ss * 1.2)
        tf, tl, ts = fit(d, s.get("title", ""), W - 2 * m, H * 0.38, int(W * 0.085))
        for l in tl: ops.append((y, l, tf, fg)); y += int(ts * 1.22)
        if s.get("body"):
            y += int(W * 0.03)
            bf, bl, bs = fit(d, s["body"], W - 2 * m, H * 0.4, int(W * 0.045), bold=False)
            for l in bl: ops.append((y, l, bf, fg)); y += int(bs * 1.35)
        top = m + 60; avail = H - top - m - 90
        off = top + max(0, (avail - y) // 2)
        for oy, t, f, c in ops: d.text((m, off + oy), t, font=f, fill=c)
        ff = font(int(W * 0.03)); d.text((m, H - m - int(W * 0.03)), brand, font=ff, fill=ac)
        if len(slides) > 1:
            pg = f"{i}/{len(slides)}"; d.text((W - m - d.textlength(pg, font=ff), H - m - int(W * 0.03)), pg, font=ff, fill=fg)
        p = os.path.join(out, f"slide-{i:02d}.png"); im.save(p, optimize=True); files.append(p)
    if len(files) > 1:
        ims = [Image.open(f).convert("RGB") for f in files]
        ims[0].save(os.path.join(out, "carousel.pdf"), save_all=True, append_images=ims[1:])
    print("\n".join(files))

if __name__ == "__main__":
    a = argparse.ArgumentParser(); a.add_argument("--spec", required=True); a.add_argument("--out", default="cards")
    r = a.parse_args(); render(json.load(open(r.spec, encoding="utf-8")), r.out)
```
