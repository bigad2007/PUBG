<div align="center">

<img src="https://capsule-render.vercel.app/api?type=rect&height=150&color=0:000000,50:0d0221,100:000000&text=PUBG%20FIELD%20GUIDE&fontSize=44&fontColor=00F5D4&desc=9%20Maps%20%C2%B7%20Weapons%20%C2%B7%20Vehicles%20%C2%B7%20Gear&descAlignY=73&descSize=15&stroke=9B5DE5&strokeWidth=1" alt="PUBG FIELD GUIDE" width="100%" />

# 🎯 PUBG 완전 정복 가이드

**에란겔부터 파라모까지, 맵 9개와 무기·부착물·차량·장비를 한 페이지에 정리한 배그 입문 가이드.**

<a href="https://bigad2007.github.io/PUBG/"><img src="https://img.shields.io/badge/바로_보기-00F5D4?style=for-the-badge&logo=googlechrome&logoColor=000000" alt="Live site" /></a>
<img src="https://img.shields.io/badge/HTML-9B5DE5?style=for-the-badge&logo=html5&logoColor=000000" alt="HTML" />
<img src="https://img.shields.io/badge/설치-불필요-00F5D4?style=for-the-badge&labelColor=000000" alt="No install" />
<img src="https://img.shields.io/badge/교육용_가이드-9B5DE5?style=for-the-badge&labelColor=000000" alt="Educational" />

</div>

---

## ✨ 무엇이 들어있나

| 섹션 | 내용 |
|---|---|
| 🎮 기초 개념 | 블루존 · 레드존 · 케어패키지 · 핫드롭 등 처음에 헷갈리는 규칙 |
| 🗺️ 맵 9개 | 에란겔 · 미라마 · 산호크 · 비켄디 · 태이고 · 데스톤 · 카라킨 · 론도 · 파라모 |
| 📋 맵 상세 | 6개 맵의 크기 · 지형 · 특수 시스템 · 핫드롭/세이프드롭 |
| 🔫 무기 | 총기 카드 + 유형별 필터 |
| 🔧 부착물 | 스코프 · 총구 · 탄창 · 그립 |
| 🚗 차량 | 이동 수단별 특징 |
| 🛡️ 방어구 · 회복 · 투척물 | 장비와 소모품 정리 |

---

## 🧠 페이지가 움직이는 방식

정적 페이지지만, 이미지와 필터·라이트박스를 붙여 "읽는 문서"가 아니라 "둘러보는 도감"처럼 동작하도록 만들었습니다.

```mermaid
flowchart TD
    A["index.html 로드"] --> B["카드 요소에 스크롤 리빌 예약<br/>IntersectionObserver"]
    B --> C["화면에 들어오면<br/>opacity 0 → 1 · 아래에서 위로"]
    A --> D["이미지 요청<br/>jsDelivr CDN"]
    D --> E{"이미지 로드 성공?"}
    E -->|"예"| F["표시"]
    E -->|"아니오"| G["raw.githubusercontent.com 으로 재시도"]
    G --> H{"성공?"}
    H -->|"예"| F
    H -->|"아니오"| I["캐시 버스터 재시도"]
    I -->|"실패"| J["placehold.co 대체 이미지"]
    A --> K["유형 필터 탭 클릭"]
    K --> L["data 속성으로 카드 show/hide"]
    L --> M["라이트박스 그룹 재구성<br/>보이는 카드만 대상"]
    A --> N["카드 이미지 클릭"]
    N --> O["라이트박스 열기<br/>현재 그리드의 보이는 카드들을 그룹으로"]
    O --> P["← → 로 이동 · ESC 로 닫기"]
```

### 구현 포인트

1. **이미지 3단 폴백** — PUBG 공식 에셋 저장소(`pubg/api-assets`)의 이미지를 CDN으로 먼저 불러오고, 실패하면 raw GitHub → 캐시 버스터 → 자리표시자 순서로 넘어갑니다. 한 경로가 막혀도 페이지가 깨지지 않습니다.
2. **필터와 라이트박스가 연결되어 있습니다** — 필터로 숨긴 카드는 라이트박스 그룹에서도 빠집니다. "경장비만 보기" 상태에서 사진을 넘기면 경장비만 순서대로 나옵니다.
3. **키보드 지원** — 라이트박스가 열려 있을 때 `←` `→` 이동, `ESC` 닫기.
4. **스크롤 리빌** — 카드가 처음부터 다 보이지 않고 화면에 들어올 때 나타납니다. 항목이 많은 페이지에서 훨씬 가볍게 느껴집니다.

---

## 🗂️ 구조

```text
PUBG/
├── index.html   # 마크업 · 스타일 · 라이트박스 · 필터 · 이미지 폴백 (단일 파일)
└── README.md
```

---

## 🚀 실행

```bash
git clone https://github.com/bigad2007/PUBG.git
cd PUBG
python3 -m http.server 8000
# http://localhost:8000
```

- 설치도 빌드도 없습니다.
- 이미 배포된 페이지: <https://bigad2007.github.io/PUBG/>

---

## ⚠️ 저작권 · 출처

- 맵 이미지는 PUBG 공식 저장소 [`pubg/api-assets`](https://github.com/pubg/api-assets)의 공개 에셋을 사용합니다. 사용 시 [PUBG Developer Terms of Service](https://developer.pubg.com/tos)를 따라야 합니다.
- 이 페이지는 **교육 목적**으로 제작되었습니다. 무단 복제·재배포·상업적 사용을 금합니다.
- PUBG는 Krafton Inc.의 상표입니다. 이 프로젝트는 Krafton과 무관합니다.
- 게임 밸런스는 패치마다 바뀝니다. 수치는 참고용으로 보고, 실제 인게임 정보를 함께 확인하세요.

---

<div align="center">

### 🔗 만든 사람

<a href="https://www.youtube.com/@Bigad2007"><img src="https://img.shields.io/badge/YouTube-FF0033?style=for-the-badge&logo=youtube&logoColor=FFFFFF" alt="YouTube" /></a>
<a href="https://discord.gg/bE5fAxyNWj"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=FFFFFF" alt="Discord" /></a>

<sub>© 2026 <b>Bigad</b> (비가드) · 교육용 가이드</sub>

</div>

<details>
<summary><b>🇺🇸 English summary</b></summary>

### PUBG Field Guide

A single-file, no-install guide for new PUBG players: the core concepts (blue zone, red zone, care packages, hot drops), all nine maps with detailed notes on six of them, plus weapons, attachments, vehicles, armor, healing items, and throwables.

**How it works** — cards reveal as they scroll into view (`IntersectionObserver`). Item and vehicle images come from the official `pubg/api-assets` repository through jsDelivr, with a three-step fallback chain (raw GitHub → cache-busted raw → placeholder) so a blocked CDN never breaks the layout. Filter tabs hide cards by `data-*` attributes, and the lightbox is rebuilt from **only the visible cards**, so ← → browsing follows the current filter. `ESC` closes, arrow keys navigate.

**Run** — open `index.html` or the GitHub Pages link; nothing to install.

> Educational fan guide. Map assets belong to PUBG/Krafton and are used under the PUBG Developer Terms of Service. Balance numbers change with patches.

</details>
