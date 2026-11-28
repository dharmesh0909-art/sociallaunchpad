# Card renderer (Pillow)

Write this code to `make_cards.py` in the working folder, install Pillow if missing, and run `python3 make_cards.py --spec spec.json --out ./cards`. It draws on the user's machine only and makes no network calls.

## Templates
- **bold** — solid background, accent bar, kicker, headline, body (default)
- **gradient** — same layout on a bg→bg2 gradient
- **split** — accent-colour top panel with headline, body below (great hook slide)
- **stat** — huge number in accent colour, label and body
- **checklist** — headline plus ✓ items ("items": [..])
- **quote** — centred quote with author (only real quotes from the user)
- **photo** — the user's own photo full-bleed with a dark fade and headline ("photo": path)

Spec keys: size, bg, bg2, accent, fg, brand, handle, logo (PNG path, optional), template (default for all), slides[] with template, kicker, title, body, stat, items, author, photo.

```python
#!/usr/bin/env python3
"""SocialLaunchpad card renderer. Templates: bold, gradient, split, quote, stat, checklist, photo.
Spec JSON: {"size":"1080x1350","bg":"#1A2550","bg2":"#3B4D9A","accent":"#F5B731","fg":"#FFFFFF",
 "brand":"Name","handle":"@name","logo":"logo.png","template":"bold",
 "slides":[{"template":"stat","kicker":"","title":"","body":"","stat":"","items":["..."],"photo":"photo.jpg","author":""}]}"""
import argparse, json, os, glob
from PIL import Image, ImageDraw, ImageFont, ImageFilter

def font(size, bold=True):
    names = (["DejaVuSans-Bold.ttf", "Arial Bold.ttf", "arialbd.ttf", "Helvetica-Bold.ttf"] if bold
             else ["DejaVuSans.ttf", "Arial.ttf", "arial.ttf", "Helvetica.ttf"])
    roots = ["/usr/share/fonts/**/", "/Library/Fonts/", "/System/Library/Fonts/Supplemental/", "C:/Windows/Fonts/"]
    for n in names:
        for r in roots:
            for p in glob.glob(r + n, recursive=True):
                return ImageFont.truetype(p, size)
    return ImageFont.load_default()

def hexrgb(h): h = h.lstrip("#"); return tuple(int(h[i:i + 2], 16) for i in (0, 2, 4))

def wrap(d, text, f, width):
    out = []
    for para in str(text).split("\n"):
        cur = ""
        for w in para.split():
            t = (cur + " " + w).strip()
            if d.textlength(t, font=f) <= width: cur = t
            else:
                if cur: out.append(cur)
                cur = w
        out.append(cur)
    return out

def fit(d, text, width, max_h, start, bold=True, lh=1.22):
    s = start
    while s > 18:
        f = font(s, bold); ls = wrap(d, text, f, width)
        if len(ls) * s * lh <= max_h and all(d.textlength(l, font=f) <= width for l in ls): return f, ls, s
        s -= 3
    f = font(18, bold); return f, wrap(d, text, f, width), 18

def gradient(W, H, c1, c2):
    im = Image.new("RGB", (W, H)); d = ImageDraw.Draw(im); a, b = hexrgb(c1), hexrgb(c2)
    for y in range(H):
        t = y / H; d.line([(0, y), (W, y)], fill=tuple(int(a[i] + (b[i] - a[i]) * t) for i in range(3)))
    return im

def cover(path, W, H):
    p = Image.open(path).convert("RGB"); r = max(W / p.width, H / p.height)
    p = p.resize((int(p.width * r) + 1, int(p.height * r) + 1), Image.LANCZOS)
    x, y = (p.width - W) // 2, (p.height - H) // 2
    return p.crop((x, y, x + W, y + H))

def block(d, ops, x, top, avail, center=False, W=None):
    h = ops[-1][0] + ops[-1][3] if ops else 0
    off = top + max(0, (avail - h) // 2)
    for oy, t, f, size, c in [(o[0], o[1], o[2], o[3], o[4]) for o in ops]:
        tx = (W - d.textlength(t, font=f)) // 2 if center else x
        d.text((tx, off + oy), t, font=f, fill=c)

def render(spec, out):
    W, H = map(int, spec.get("size", "1080x1350").split("x"))
    bg, bg2 = spec.get("bg", "#1A2550"), spec.get("bg2", spec.get("bg", "#1A2550"))
    ac, fg = spec.get("accent", "#F5B731"), spec.get("fg", "#FFFFFF")
    brand, handle = spec.get("brand", ""), spec.get("handle", "")
    slides = spec["slides"]; os.makedirs(out, exist_ok=True); files = []; m = int(W * 0.08); tw = W - 2 * m
    logo = None
    if spec.get("logo") and os.path.exists(spec["logo"]):
        logo = Image.open(spec["logo"]).convert("RGBA"); logo.thumbnail((int(W * 0.12), int(W * 0.12)))
    for i, s in enumerate(slides, 1):
        tpl = s.get("template", spec.get("template", "bold"))
        im = gradient(W, H, bg, bg2) if tpl in ("gradient", "stat", "quote") else Image.new("RGB", (W, H), bg)
        d = ImageDraw.Draw(im); ops = []; y = 0; center = False; top = m + 70; avail = H - top - m - 110
        txt_fg = fg
        if tpl == "photo" and s.get("photo") and os.path.exists(s["photo"]):
            im = cover(s["photo"], W, H); shade = Image.new("RGBA", (W, H), (0, 0, 0, 0)); sd = ImageDraw.Draw(shade)
            for yy in range(H // 3, H):
                sd.line([(0, yy), (W, yy)], fill=(0, 0, 0, int(200 * (yy - H / 3) / (H * 2 / 3))))
            im = Image.alpha_composite(im.convert("RGBA"), shade).convert("RGB"); d = ImageDraw.Draw(im)
            top = int(H * 0.55); avail = H - top - m - 90; txt_fg = "#FFFFFF"
        if tpl == "split":
            d.rectangle((0, 0, W, int(H * 0.42)), fill=ac); kf = font(int(W * 0.035))
            if s.get("kicker"): d.text((m, m), s["kicker"].upper(), font=kf, fill=bg)
            f, ls, sz = fit(d, s.get("title", ""), tw, H * 0.42 - m * 2 - 40, int(W * 0.085))
            yy = int(H * 0.42) - m - len(ls) * int(sz * 1.2)
            for l in ls: d.text((m, yy), l, font=f, fill=bg); yy += int(sz * 1.2)
            if s.get("body"):
                bf, bl, bs = fit(d, s["body"], tw, H * 0.5 - m - 100, int(W * 0.05), bold=False, lh=1.4)
                yy = int(H * 0.42) + m
                for l in bl: d.text((m, yy), l, font=bf, fill=fg); yy += int(bs * 1.4)
        else:
            if tpl != "photo": d.rectangle((m, m, m + int(W * 0.12), m + 10), fill=ac)
            if tpl == "quote":
                center = True; qf = font(int(W * 0.25)); ops.append((y, "\u201c", qf, int(W * 0.2), ac)); y += int(W * 0.16)
            if s.get("kicker"):
                kf = font(int(W * 0.032)); ops.append((y, s["kicker"].upper(), kf, int(W * 0.05), ac)); y += int(W * 0.06)
            if s.get("stat"):
                sf, sl, ss = fit(d, s["stat"], tw, H * 0.22, int(W * 0.2))
                for l in sl: ops.append((y, l, sf, int(ss * 1.15), ac)); y += int(ss * 1.15)
            tsize = int(W * (0.062 if tpl == "quote" else 0.085))
            f, ls, sz = fit(d, s.get("title", ""), tw, H * (0.34 if s.get("body") or s.get("items") else 0.5), tsize, bold=True)
            for l in ls: ops.append((y, l, f, int(sz * 1.22), txt_fg)); y += int(sz * 1.22)
            if s.get("author"):
                af = font(int(W * 0.035), False); y += int(W * 0.03); ops.append((y, "\u2014 " + s["author"], af, int(W * 0.05), ac)); y += int(W * 0.05)
            if s.get("body"):
                y += int(W * 0.03)
                bf, bl, bs = fit(d, s["body"], tw, max(80, avail - y - 20), int(W * 0.046), bold=False, lh=1.38)
                for l in bl: ops.append((y, l, bf, int(bs * 1.38), txt_fg)); y += int(bs * 1.38)
            if s.get("items"):
                y += int(W * 0.03); itf = font(int(W * 0.045), False)
                for it in s["items"]:
                    for j, l in enumerate(wrap(d, it, itf, tw - int(W * 0.08))):
                        ops.append((y, ("\u2713  " if j == 0 else "     ") + l, itf, int(W * 0.062), txt_fg)); y += int(W * 0.062)
            if ops:
                h = ops[-1][0] + ops[-1][3]; off = top + max(0, (avail - h) // 2)
                for oy, t, ff, _, c in ops:
                    tx = (W - d.textlength(t, font=ff)) // 2 if center else m
                    d.text((tx, off + oy), t, font=ff, fill=c)
        ff = font(int(W * 0.03)); by = H - m - int(W * 0.03)
        if logo: im.paste(logo, (m, H - m - logo.height), logo); bx = m + logo.width + 16
        else: bx = m
        d.text((bx, by), (brand + ("  " + handle if handle else "")).strip(), font=ff, fill=ac if tpl != "split" else fg)
        if len(slides) > 1:
            pg = f"{i}/{len(slides)}"; d.text((W - m - d.textlength(pg, font=ff), by), pg, font=ff, fill=fg)
        p = os.path.join(out, f"slide-{i:02d}.png"); im.save(p, optimize=True); files.append(p)
    if len(files) > 1:
        ims = [Image.open(f).convert("RGB") for f in files]
        ims[0].save(os.path.join(out, "carousel.pdf"), save_all=True, append_images=ims[1:])
    print("\n".join(files))

if __name__ == "__main__":
    a = argparse.ArgumentParser(); a.add_argument("--spec", required=True); a.add_argument("--out", default="cards")
    r = a.parse_args(); render(json.load(open(r.spec, encoding="utf-8")), r.out)
```
