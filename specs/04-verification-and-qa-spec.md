# Verification & QA Release Specification

[README](../README.md) | [First Principles](../knowledge/00-first-principles.md) | [5-Layer Framework](../framework/cx-to-ui-framework.md) | [Live SORA Demo](https://jangtrinh.github.io/cx-driven-design/)

**Status:** Normative  
**Reference Targets:** [`docs/index.html`](../docs/index.html) · [`docs/framework.html`](../docs/framework.html) · [`docs/assets/hairline-kernel.js`](../docs/assets/hairline-kernel.js) · [`docs/sitemap.xml`](../docs/sitemap.xml)

---

## 1. Release Gate Summary

A CX-Driven spatial interface or documentation release passes QA **only** when every deterministic code, layout, link, and visual-proof gate passes **after the final edit**. Self-reported claims or pre-edit test outputs are invalid.

| Gate | Target Scope | Mandatory Pass Threshold |
| --- | --- | --- |
| **Inline JS Syntax (`node --check`)** | Extracted `<script>` blocks in HTML + `.js` assets | Exit `0` across all scripts |
| **Emoji / Glyph Scan (`rg`)** | All HTML, CSS, JS, Markdown, and SVG files | `0` matches (after proving red probe exits `0`) |
| **UI Quality Judge (`ui gate`)** | `docs/index.html`, `docs/framework.html` | `0` errors (`layout`, `a11y`, `taste`, `tell`, `content`, `autofix`) |
| **Anti-Pattern & DS Drift (`slop-detect`)** | File + rendered HTTP URL (`1440`, `375x812`) | `0` unpinned anti-patterns / drift findings |
| **XML Validation (`xmllint`)** | `docs/sitemap.xml` (and standalone SVG files) | Exit `0` (`--noout`) |
| **Rendered Layout Probe (`probe-render`)** | `375`, `768`, `1440` px viewports | `overflow none · truncated 0 · small targets 0 · radius 0 · native 0 · viewport 0` |
| **Link Integrity Audit** | All repo Markdown + HTML (`271+` total links) | `LOCAL_BROKEN=0`, remote `HTTP 200`, `BROKEN=0` |
| **Secret & Local-Path Hygiene** | All authored repository files | `0` local home paths, `0` tokens/secrets, `0` placeholders |
| **5-State Visual Proof Matrix** | Local HTTP build + live deployed GitHub Pages URL | All `5` rendered screenshots visually verified |

---

## 2. Deterministic Machine Gates

### 2.1 JavaScript & XML Syntax Verification

Extract inline `<script>` blocks (excluding `application/ld+json`) from `docs/index.html` and `docs/framework.html`, validate with `node --check`, validate `docs/assets/hairline-kernel.js`, and validate `docs/sitemap.xml`:

```bash
node --check docs/assets/hairline-kernel.js

python3 - <<'PY'
import re, subprocess, tempfile, pathlib
for html_path in ["docs/index.html", "docs/framework.html"]:
    text = pathlib.Path(html_path).read_text(encoding="utf-8")
    scripts = re.findall(r"<script(?:\s+[^>]*)?>([\s\S]*?)</script>", text)
    for idx, body in enumerate(scripts):
        if not body.strip() or body.lstrip().startswith("{"):
            continue
        with tempfile.NamedTemporaryFile("w", suffix=".js", delete=False) as tf:
            tf.write(body)
            tmp = tf.name
        subprocess.run(["node", "--check", tmp], check=True)
print("inline_js_check=PASS")
PY

xmllint --noout docs/sitemap.xml
```

### 2.2 Emoji, Secret & Local-Path Hygiene Scan

Verify ripgrep can detect Unicode emoji/symbol ranges first (red probe), then scan the repository (`0` matches required) and confirm zero local user paths or secrets:

```bash
# 1. Red-probe check (must exit 0)
printf '\xE2\x9C\x93' | rg '[\x{2600}-\x{27BF}]'

# 2. Repo-wide emoji & decorative glyph check (must exit 1 = 0 matches)
! rg -n '[\x{1F300}-\x{1FAFF}\x{2600}-\x{27BF}]' docs/ specs/ framework/ knowledge/ demos/ workflows/ skills/ README.md README.vi.md

# 3. Local path & placeholder check (must exit 1 = 0 matches)
! rg -n '/(?:Users|home)/[A-Za-z0-9_.-]+|\b(?:TO''DO|FIX''ME):' docs/ specs/ framework/ knowledge/ demos/ workflows/ skills/ README.md README.vi.md
```

### 2.3 `ui gate`, `slop-detect`, and `probe-render`

Serve `docs/` over a local static HTTP server on port `4173` (matching [README](../README.md)) before running rendered checks:

```bash
python3 -m http.server 4173 --bind 127.0.0.1 --directory docs &
SERVER_PID=$!
trap "kill $SERVER_PID 2>/dev/null || true" EXIT

# 1. Design/a11y/autofix judge
ui gate docs/index.html
ui gate docs/framework.html

# 2. Rendered anti-pattern & DS scan (desktop + mobile)
slop-detect detect http://127.0.0.1:4173/
slop-detect detect http://127.0.0.1:4173/ --viewport 375x812
slop-detect detect http://127.0.0.1:4173/framework.html
slop-detect detect http://127.0.0.1:4173/framework.html --viewport 375x812

# 3. Rendered Playwright layout & tap-target probe
node <designer-skill>/scripts/probe-render.mjs http://127.0.0.1:4173/ --widths 375,768,1440
node <designer-skill>/scripts/probe-render.mjs http://127.0.0.1:4173/framework.html --widths 375,768,1440
```

**Expected `probe-render` output invariant at every width (`375`, `768`, `1440`):**
`overflow none · truncated 0 · small targets 0 · radius 0 · native 0 · viewport 0`

- `overflow none`: `document.documentElement.scrollWidth <= window.innerWidth` at all widths.
- `truncated 0`: no clipped visible labels or cut-off buttons (intentional ellipsis only where container handles overflow gracefully).
- `small targets 0`: every interactive button/link meets `>= 44 × 44 px` on touch/narrow viewports (`<= 1024px`) and `>= 24 × 24 px` minimum everywhere.
- `native 0`: zero unstyled OS `<select>`, `<input type="date">`, or `title` tooltips exposed directly.
- `viewport 0`: `<meta name="viewport">` never sets `user-scalable=no` or `maximum-scale=1`, and zero `[data-es-harness]` prototype chrome leaks into production builds.
- **Tool Availability Rule:** If `ui`, `slop-detect`, or Playwright is missing in an environment, report `SKIPPED (<reason>)` explicitly—never mark an unexecuted gate as passed.

---

## 3. Link Integrity Verification (`271+` Links, `BROKEN=0`)

Every relative Markdown/HTML link and external HTTPS link across the repository (`README*.md`, `knowledge/*.md`, `framework/*.md`, `workflows/*.md`, `skills/**`, `demos/*.md`, `specs/*.md`, `docs/*.html`, `docs/llms.txt`, `docs/sitemap.xml`) must be checked in a unified pass:

```bash
python3 - <<'PY'
import pathlib, re, urllib.request, urllib.error

root = pathlib.Path(".")
local_broken = []
remote_urls = set()

md_link_re = re.compile(r"\[[^\]]*\]\(([^)\s]+)\)")
html_href_re = re.compile(r"(?:href|src|poster)=(\"|\x27)([^\"\x27]+)\1")
url_re = re.compile(r'https?://[^\s)\]>"]+')

for p in list(root.rglob("*.md")) + list((root / "docs").glob("*.html")):
    if ".git" in p.parts:
        continue
    text = p.read_text(encoding="utf-8", errors="ignore")
    if p.suffix == ".md":
        stripped = re.sub(r"```[\s\S]*?```", "", text)
        targets = md_link_re.findall(stripped)
    else:
        targets = [m[1] for m in html_href_re.findall(text)]
    for t in targets:
        if t.startswith(("http://", "https://")):
            remote_urls.add(t)
        elif t.startswith(("#", "data:", "mailto:")):
            continue
        else:
            clean = t.split("#", 1)[0].split("?", 1)[0]
            if not clean:
                continue
            resolved = (p.parent / clean).resolve()
            if not resolved.exists():
                local_broken.append((str(p), t))
    for u in url_re.findall(text):
        remote_urls.add(u.rstrip(".,;:"))

remote_broken = []
for u in sorted(remote_urls):
    req = urllib.request.Request(u, method="HEAD", headers={"User-Agent": "cx-qa/1.0"})
    try:
        with urllib.request.urlopen(req, timeout=10) as r:
            if r.status >= 400:
                remote_broken.append((u, r.status))
    except urllib.error.HTTPError as e:
        if e.code == 405:
            try:
                with urllib.request.urlopen(urllib.request.Request(u, headers={"User-Agent": "cx-qa/1.0"}), timeout=10) as r2:
                    if r2.status >= 400:
                        remote_broken.append((u, r2.status))
            except Exception as e2:
                remote_broken.append((u, str(e2)))
        else:
            remote_broken.append((u, e.code))
    except Exception as e:
        remote_broken.append((u, str(e)))

print(f"LOCAL_BROKEN={len(local_broken)} REMOTE_CHECKED={len(remote_urls)} REMOTE_BROKEN={len(remote_broken)}")
for item in local_broken + remote_broken:
    print("BROKEN:", item)
assert not local_broken and not remote_broken
PY
```

**Release Criterion:** `LOCAL_BROKEN=0`, `REMOTE_CHECKED` covering all `271+` cross-repo references, `REMOTE_BROKEN=0`, and `BROKEN=0`.

---

## 4. Mandatory 5-State Visual Proof Matrix

No CX-Driven spatial interface may ship on code inspection or unit assertions alone. Render the live application in headless or controlled browser sessions and inspect all 5 visual proof states:

| State # | Query / Viewport Target | Reference Artifact | Mandatory Visual & DOM Assertions |
| --- | --- | --- | --- |
| **1. Hall + Wayfinding** | `?mode=floorplan` (`1440×900`) | [`docs/assets/preview-hall.png`](../docs/assets/preview-hall.png) | Top `32%` Living Horizon (`19:30 Twilight`) + exterior mullions visible (`zone === "window"`); 19-table Hairline floorplan with `ENTRANCE` arrow, `HOST`, `WC`/`RESTROOMS`, `CHEF PASS`, `WINE LOUNGE`, `TERRACE`; single `.bottom-dock`; `#footer-badge` **hidden** (`overall === "good"`). |
| **2. Clash + Smart Fix** | `?mode=arrange&preset=broad4&popover=1` (`1440×900`) | [`docs/assets/preview-seats-clash.png`](../docs/assets/preview-seats-clash.png) | `M1` top banquette (`44 cm` depth limit) + Guest 1 (`192 cm / 118 kg`) highlighted red (`sil clash`); `#bp-fit-pill` and `#footer-badge` visible with `"Booth clash"`; `#seat-popover` open; `#smart-fix-btn` visible offering `"Move to open ends"`. Clicking fix resolves clash and hides badges. |
| **3. Round / Merged Z-Sort** | `?table=M5&guests=6&mode=arrange` and `?preset=overflow7&mode=arrange` (`1440×900`) | [`docs/assets/preview-seats-round.png`](../docs/assets/preview-seats-round.png) | Zero Z-clipping across `M5` (`145 × 145 cm`) round disc (`roundTop`), legs, candle, chairs, and seated silhouettes via `topoSortSolids`; merged slab `M6 + M3` shows split tabletops with `1.2` unit gap and updated chair count; clean fit hides warning pills. |
| **4. Interior / Full-View POV + Mini-HUD** | `?table=L1&guests=4&mode=preview` and `?table=K1&mode=preview` (`1440×900`) | [`docs/assets/preview-lounge.png`](../docs/assets/preview-lounge.png) | `.horizon-layer` expands to `100%`; `povPhotoEl` switches to `interior-lounge.jpg` / `kitchen-pass.jpg`; `.horizon-mullions` hidden (`opacity: 0`); `.sensory-chips` displays `52 dB` / `68 dB`; `.pov-foreground` table rim visible; `.mini-hud` `#mini-svg` switches active table smoothly. |
| **5. Mobile `375px` + Live Deployed URL** | `375×812` & `390×844` + `https://jangtrinh.github.io/cx-driven-design/` | Live browser capture | Zero horizontal overflow (`scrollWidth <= innerWidth`); `CX Playbook` pill collapses text (`>= 44×44 px` tap target); stacked `.bottom-dock`; `#time-tray` / `#seat-popover` sit cleanly at `bottom: 186px` without colliding with `.table-quick-bar`; `confirm-dialog` emits exact `Host Prep Brief`; zero console/page/image errors (`img[data-error="1"] === 0`). |

### 4.1 Operational Handoff Verification Check

Before signing off State 5, trigger `#reserve-btn` across three scenarios and verify `#host-spec` inside `#confirm-dialog`:
1. Default `W2` (`2 guests`, `19:30 Twilight`): `Host Prep Brief: Arrange 2 chairs (95×80 cm). Standard ergonomic spacing.`
2. `broad4` after clicking `Move to open ends`: `Host Prep Brief: Arrange 4 chairs (150×85 cm). Guest 1 (Wide clearance: 81cm / 58cm legroom); Guest 3 (Wide clearance: 76cm / 55cm legroom).`
3. `overflow7` after clicking `Merge M6 + M3` (`325×90 cm`, `7 chairs`): confirms merged IDs `M6 + M3 (Merged)` and `Guest 2 (Extra legroom: 65cm / 54cm legroom)`.

---

**Specs:** [01 Spatial Data Schema](01-spatial-data-schema.md) · [02 Ergonomic & Constraint Engine](02-ergonomic-and-constraint-engine.md) · [03 Interaction & IA Spec](03-interaction-and-ia-spec.md) · [04 Verification & QA Spec](04-verification-and-qa-spec.md)
