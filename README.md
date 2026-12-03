<div align="center">

**English** · [한국어](README.ko.md) · [日本語](README.ja.md) · [中文](README.zh.md)

<img src="https://capsule-render.vercel.app/api?type=rect&height=150&color=0:000000,50:0d0221,100:000000&text=PUBG%20FIELD%20GUIDE&fontSize=44&fontColor=00F5D4&desc=9%20Maps%20%C2%B7%20Weapons%20%C2%B7%20Vehicles%20%C2%B7%20Gear&descAlignY=73&descSize=15&stroke=9B5DE5&strokeWidth=1" alt="PUBG FIELD GUIDE" width="100%" />

# 🎯 PUBG Field Guide

**From Erangel to Paramo — nine maps plus weapons, attachments, vehicles and gear, on one page. A beginner's guide to PUBG.**

<a href="https://bigad2007.github.io/PUBG/"><img src="https://img.shields.io/badge/Open_the_guide-00F5D4?style=for-the-badge&logo=googlechrome&logoColor=000000" alt="Live site" /></a>
<img src="https://img.shields.io/badge/HTML-9B5DE5?style=for-the-badge&logo=html5&logoColor=000000" alt="HTML" />
<img src="https://img.shields.io/badge/No_install-00F5D4?style=for-the-badge&labelColor=000000" alt="No install" />
<img src="https://img.shields.io/badge/Educational_guide-9B5DE5?style=for-the-badge&labelColor=000000" alt="Educational" />

</div>

---

## ✨ What is inside

| Section | Content |
|---|---|
| 🎮 Core concepts | Blue zone, red zone, care packages, hot drops — the rules that confuse people first |
| 🗺️ Nine maps | Erangel · Miramar · Sanhok · Vikendi · Taego · Deston · Karakin · Rondo · Paramo |
| 📋 Map details | Size, terrain, special systems, hot drops and safe drops for six of them |
| 🔫 Weapons | Gun cards with a filter by type |
| 🔧 Attachments | Scopes · muzzles · magazines · grips |
| 🚗 Vehicles | What each kind of transport is good for |
| 🛡️ Armor · healing · throwables | Gear and consumables |

---

## 🧠 How the page moves

It is a static page, but images, filters and a lightbox make it feel less like reading a document and more like browsing a field manual.

```mermaid
flowchart TD
    A["index.html loads"] --> B["Schedule scroll reveal<br/>IntersectionObserver"]
    B --> C["On entering the viewport<br/>opacity 0 → 1 · slides up"]
    A --> D["Image request<br/>jsDelivr CDN"]
    D --> E{"Image loaded?"}
    E -->|"yes"| F["Display"]
    E -->|"no"| G["Retry from raw.githubusercontent.com"]
    G --> H{"Loaded?"}
    H -->|"yes"| F
    H -->|"no"| I["Retry with a cache buster"]
    I -->|"fails"| J["placehold.co placeholder"]
    A --> K["Click a type filter tab"]
    K --> L["Show/hide cards via data attributes"]
    L --> M["Rebuild the lightbox group<br/>visible cards only"]
    A --> N["Click a card image"]
    N --> O["Open the lightbox<br/>grouped by the visible cards in this grid"]
    O --> P["← → to move · ESC to close"]
```

### Implementation notes

1. **Three-step image fallback** — images from PUBG's official asset repository (`pubg/api-assets`) are tried through a CDN first, then raw GitHub, then a cache-busted raw URL, then a placeholder. One blocked path never breaks the layout.
2. **The filter and the lightbox are connected** — a card hidden by a filter is also out of the lightbox group. Browse photos while "light gear only" is active and you get light gear in order.
3. **Keyboard support** — with the lightbox open, `←` `→` move and `ESC` closes.
4. **Scroll reveal** — cards do not appear all at once but as they enter the viewport, which feels much lighter on a page with this many items.

---

## 🗂️ Structure

```text
PUBG/
├── index.html   # markup · styles · lightbox · filter · image fallback (single file)
└── README.md
```

---

## 🚀 Run

```bash
git clone https://github.com/bigad2007/PUBG.git
cd PUBG
python3 -m http.server 8000
# http://localhost:8000
```

- No install, no build.
- Already deployed: <https://bigad2007.github.io/PUBG/>

---

## ⚠️ Copyright & credits

- Map images come from the public assets of PUBG's official repository, [`pubg/api-assets`](https://github.com/pubg/api-assets). Their use is subject to the [PUBG Developer Terms of Service](https://developer.pubg.com/tos).
- Built for **educational purposes**. Unauthorized copying, redistribution and commercial use are not permitted.
- PUBG is a trademark of Krafton Inc. This project is not affiliated with Krafton.
- Balance changes with every patch. Treat the numbers as reference and check the in-game values as well.

---

<div align="center">

### 🔗 Made by

<a href="https://www.youtube.com/@Bigad2007"><img src="https://img.shields.io/badge/YouTube-FF0033?style=for-the-badge&logo=youtube&logoColor=FFFFFF" alt="YouTube" /></a>
<a href="https://discord.gg/bE5fAxyNWj"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=FFFFFF" alt="Discord" /></a>

<sub>© 2026 <b>Bigad</b> · educational guide</sub>

</div>
