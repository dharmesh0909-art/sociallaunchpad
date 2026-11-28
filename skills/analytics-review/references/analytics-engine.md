# Analytics engine (Python standard library)

Write this code to `analytics_engine.py` in the working folder and run `python3 analytics_engine.py --csv posts.csv --out ./analytics --brand "Name" --bg "#hex" --accent "#hex"`. It needs no packages, makes no network calls, and writes `metrics.json` and a self-contained `dashboard.html`.

## CSV columns
date (YYYY-MM-DD or with HH:MM), platform, format, pillar, hook, reach, impressions, likes, comments, shares, saves, clicks, followers_gained, video_views. Missing columns are treated as 0; rows without a valid date are skipped.

## What it computes
Totals, engagement rate per post (engagements ÷ reach, else impressions — the dashboard states which), average and median ER, performance by platform, format, pillar and weekday, a weekday × hour best-time heatmap, weekly engagement trend, top and bottom 5 posts, spikes and drops (over 2 standard deviations), and a simple linear ER trend with a next-post estimate.

```python
#!/usr/bin/env python3
"""SocialLaunchpad analytics engine. Reads a CSV of posts, writes metrics.json and a self-contained dashboard.html.
CSV columns (case-insensitive; missing ones are skipped): date (YYYY-MM-DD or YYYY-MM-DD HH:MM), platform, format,
pillar, hook, reach, impressions, likes, comments, shares, saves, clicks, followers_gained, video_views.
No network calls; standard library only."""
import csv, json, sys, argparse, statistics as st, html
from datetime import datetime
from collections import defaultdict

NUM = ["reach", "impressions", "likes", "comments", "shares", "saves", "clicks", "followers_gained", "video_views"]

def num(v):
    try: return float(str(v).replace(",", "").strip() or 0)
    except ValueError: return 0.0

def parse_date(s):
    for f in ("%Y-%m-%d %H:%M", "%Y-%m-%dT%H:%M", "%Y-%m-%d %H:%M:%S", "%Y-%m-%d", "%d/%m/%Y %H:%M", "%d/%m/%Y", "%m/%d/%Y"):
        try: return datetime.strptime(s.strip(), f)
        except Exception: pass
    return None

def load(path):
    rows = []
    with open(path, newline="", encoding="utf-8-sig") as fh:
        for r in csv.DictReader(fh):
            r = {k.strip().lower(): (v or "").strip() for k, v in r.items() if k}
            d = parse_date(r.get("date", ""))
            if not d: continue
            x = {"date": d, "platform": r.get("platform") or "all", "format": r.get("format") or "post",
                 "pillar": r.get("pillar") or "-", "hook": r.get("hook") or r.get("text", "")[:80]}
            for k in NUM: x[k] = num(r.get(k, 0))
            x["engagements"] = x["likes"] + x["comments"] + x["shares"] + x["saves"] + x["clicks"]
            base = x["reach"] or x["impressions"]
            x["er"] = round(100 * x["engagements"] / base, 2) if base else 0.0
            x["base_used"] = "reach" if x["reach"] else ("impressions" if x["impressions"] else "none")
            rows.append(x)
    return sorted(rows, key=lambda r: r["date"])

def group(rows, key):
    g = defaultdict(list)
    for r in rows: g[key(r)].append(r)
    return {k: {"posts": len(v), "avg_er": round(st.mean(x["er"] for x in v), 2),
                "avg_reach": round(st.mean((x["reach"] or x["impressions"]) for x in v)),
                "total_eng": int(sum(x["engagements"] for x in v))} for k, v in g.items()}

def trend(rows):
    if len(rows) < 4: return None
    xs = [(r["date"] - rows[0]["date"]).days for r in rows]; ys = [r["er"] for r in rows]
    mx, my = st.mean(xs), st.mean(ys); den = sum((x - mx) ** 2 for x in xs)
    if not den: return None
    slope = sum((x - mx) * (y - my) for x, y in zip(xs, ys)) / den
    return {"er_change_per_week": round(slope * 7, 3), "next_post_er_estimate": round(my + slope * (xs[-1] + 2 - mx), 2)}

def anomalies(rows):
    ers = [r["er"] for r in rows]
    if len(ers) < 5: return []
    m, sd = st.mean(ers), st.pstdev(ers) or 1
    return [{"date": r["date"].strftime("%Y-%m-%d"), "platform": r["platform"], "hook": r["hook"], "er": r["er"],
             "type": "spike" if r["er"] > m else "drop"} for r in rows if abs(r["er"] - m) > 2 * sd]

def analyse(rows):
    if not rows: return {"error": "no rows with a valid date"}
    heat = defaultdict(list)
    for r in rows: heat[(r["date"].weekday(), r["date"].hour)].append(r["er"])
    heat = {f"{d}-{h}": round(st.mean(v), 2) for (d, h), v in heat.items()}
    top = sorted(rows, key=lambda r: r["er"], reverse=True)
    fmt = lambda r: {"date": r["date"].strftime("%Y-%m-%d %H:%M"), "platform": r["platform"], "format": r["format"],
                     "pillar": r["pillar"], "hook": r["hook"], "er": r["er"], "reach": int(r["reach"] or r["impressions"])}
    weekly = defaultdict(lambda: {"posts": 0, "eng": 0, "reach": 0, "followers": 0})
    for r in rows:
        w = r["date"].strftime("%G-W%V"); weekly[w]["posts"] += 1; weekly[w]["eng"] += r["engagements"]
        weekly[w]["reach"] += r["reach"] or r["impressions"]; weekly[w]["followers"] += r["followers_gained"]
    return {
        "range": [rows[0]["date"].strftime("%Y-%m-%d"), rows[-1]["date"].strftime("%Y-%m-%d")],
        "posts": len(rows), "engagement_rate_basis": sorted({r["base_used"] for r in rows}),
        "totals": {k: int(sum(r[k] for r in rows)) for k in NUM + ["engagements"]},
        "avg_er": round(st.mean(r["er"] for r in rows), 2), "median_er": round(st.median(r["er"] for r in rows), 2),
        "by_platform": group(rows, lambda r: r["platform"]), "by_format": group(rows, lambda r: r["format"]),
        "by_pillar": group(rows, lambda r: r["pillar"]),
        "by_weekday": group(rows, lambda r: ["Mon", "Tue", "Wed", "Thu", "Fri", "Sat", "Sun"][r["date"].weekday()]),
        "heatmap_weekday_hour_er": heat, "weekly": dict(sorted(weekly.items())),
        "top5": [fmt(r) for r in top[:5]], "bottom5": [fmt(r) for r in top[-5:]],
        "trend": trend(rows), "anomalies": anomalies(rows)}

def bars(title, data, key="avg_er", unit="%"):
    if not data: return ""
    mx = max(v[key] for v in data.values()) or 1; out = [f"<h3>{html.escape(title)}</h3><div class='bars'>"]
    for k, v in sorted(data.items(), key=lambda kv: -kv[1][key]):
        out.append(f"<div class='row'><span class='lab'>{html.escape(str(k))}</span><span class='bar' style='width:{max(2, 100 * v[key] / mx):.0f}%'></span>"
                   f"<span class='val'>{v[key]}{unit} · {v['posts']} posts</span></div>")
    return "".join(out) + "</div>"

def line(weekly):
    ks = list(weekly)
    if len(ks) < 2: return ""
    vals = [weekly[k]["eng"] for k in ks]; mx = max(vals) or 1; W, H = 640, 180
    pts = " ".join(f"{20 + i * (W - 40) / (len(ks) - 1):.0f},{H - 20 - (H - 40) * v / mx:.0f}" for i, v in enumerate(vals))
    labels = "".join(f"<text x='{20 + i * (W - 40) / (len(ks) - 1):.0f}' y='{H - 4}' font-size='10' text-anchor='middle'>{k[-3:]}</text>" for i, k in enumerate(ks))
    return (f"<h3>Engagements per week</h3><svg viewBox='0 0 {W} {H}' class='chart'><polyline fill='none' stroke='var(--ac)' stroke-width='3' points='{pts}'/>{labels}</svg>")

def heatmap(heat):
    if not heat: return ""
    mx = max(heat.values()) or 1; days = ["Mon", "Tue", "Wed", "Thu", "Fri", "Sat", "Sun"]
    rows = ["<h3>Best time to post (avg engagement rate by weekday × hour)</h3><table class='heat'><tr><th></th>" + "".join(f"<th>{h}</th>" for h in range(24)) + "</tr>"]
    for d in range(7):
        cells = []
        for h in range(24):
            v = heat.get(f"{d}-{h}")
            cells.append(f"<td title='{v}%' style='background:rgba(245,183,49,{(v / mx) if v else 0:.2f})'>{'' if v is None else ''}</td>")
        rows.append(f"<tr><th>{days[d]}</th>{''.join(cells)}</tr>")
    return "".join(rows) + "</table>"

def dashboard(m, brand, bg, ac):
    if "error" in m: return f"<p>{m['error']}</p>"
    t = m["totals"]; tr = m["trend"] or {}
    kpi = lambda label, val: f"<div class='kpi'><b>{val}</b><span>{label}</span></div>"
    top = "".join(f"<tr><td>{p['date']}</td><td>{html.escape(p['platform'])}</td><td>{html.escape(p['format'])}</td><td>{html.escape(p['hook'])}</td><td>{p['er']}%</td><td>{p['reach']}</td></tr>" for p in m["top5"])
    an = "".join(f"<li>{a['date']} · {html.escape(a['platform'])} · <b>{a['type']}</b> · {a['er']}% — {html.escape(a['hook'])}</li>" for a in m["anomalies"]) or "<li>None</li>"
    return f"""<!DOCTYPE html><html lang="en"><head><meta charset="utf-8"><meta name="viewport" content="width=device-width,initial-scale=1">
<title>{html.escape(brand)} — Social analytics</title><style>
:root{{--bg:{bg};--ac:{ac}}}body{{margin:0;font-family:system-ui,-apple-system,Segoe UI,Roboto,sans-serif;background:#f5f6fa;color:#1d2433}}
header{{background:var(--bg);color:#fff;padding:22px 28px}}header h1{{margin:0;font-size:22px}}header p{{margin:4px 0 0;opacity:.8}}
main{{max-width:1100px;margin:0 auto;padding:20px}}.kpis{{display:grid;grid-template-columns:repeat(auto-fit,minmax(150px,1fr));gap:12px}}
.kpi{{background:#fff;border-radius:12px;padding:14px;box-shadow:0 2px 8px rgba(0,0,0,.05)}}.kpi b{{display:block;font-size:24px;color:var(--bg)}}.kpi span{{font-size:13px;color:#667}}
section{{background:#fff;border-radius:12px;padding:16px 18px;margin-top:16px;box-shadow:0 2px 8px rgba(0,0,0,.05)}}h3{{margin:4px 0 10px;color:var(--bg)}}
.row{{display:grid;grid-template-columns:140px 1fr 160px;align-items:center;gap:8px;margin:6px 0;font-size:14px}}.bar{{height:14px;background:var(--ac);border-radius:7px}}.val{{color:#556}}
table{{border-collapse:collapse;width:100%;font-size:13px}}td,th{{padding:6px;border-bottom:1px solid #eee;text-align:left}}.heat td{{width:3.5%;height:18px;border:1px solid #fff;padding:0}}.heat th{{font-size:10px;padding:2px}}
.chart{{width:100%;height:auto}}</style></head><body><header><h1>{html.escape(brand)} — Social analytics</h1><p>{m['range'][0]} to {m['range'][1]} · {m['posts']} posts · engagement rate on {', '.join(m['engagement_rate_basis'])}</p></header><main>
<div class="kpis">{kpi('Avg engagement rate', str(m['avg_er']) + '%')}{kpi('Median ER', str(m['median_er']) + '%')}{kpi('Reach', f"{(t['reach'] or t['impressions']):,}")}{kpi('Engagements', f"{t['engagements']:,}")}{kpi('Followers gained', f"{t['followers_gained']:,}")}{kpi('ER trend / week', (('+' if tr.get('er_change_per_week', 0) >= 0 else '') + str(tr.get('er_change_per_week', '–'))) )}</div>
<section>{line(m['weekly'])}</section><section>{bars('By platform', m['by_platform'])}{bars('By format', m['by_format'])}{bars('By pillar', m['by_pillar'])}{bars('By weekday', m['by_weekday'])}</section>
<section>{heatmap(m['heatmap_weekday_hour_er'])}</section>
<section><h3>Top 5 posts</h3><table><tr><th>Date</th><th>Platform</th><th>Format</th><th>Hook</th><th>ER</th><th>Reach</th></tr>{top}</table></section>
<section><h3>Spikes and drops (over 2 standard deviations)</h3><ul>{an}</ul><p style="font-size:12px;color:#778">Next-post engagement-rate estimate: {tr.get('next_post_er_estimate', 'needs 4+ posts')}%. Estimates from a simple linear trend; treat as a guide.</p></section>
</main></body></html>"""

if __name__ == "__main__":
    a = argparse.ArgumentParser(); a.add_argument("--csv", required=True); a.add_argument("--out", default="analytics")
    a.add_argument("--brand", default="Brand"); a.add_argument("--bg", default="#1A2550"); a.add_argument("--accent", default="#F5B731")
    r = a.parse_args(); import os; os.makedirs(r.out, exist_ok=True)
    m = analyse(load(r.csv)); json.dump(m, open(os.path.join(r.out, "metrics.json"), "w"), indent=2, default=str)
    open(os.path.join(r.out, "dashboard.html"), "w", encoding="utf-8").write(dashboard(m, r.brand, r.bg, r.accent))
    print(json.dumps({k: m[k] for k in ("range", "posts", "avg_er", "trend")} if "error" not in m else m, default=str))
```
