<div align="center">

[English](README.md) · [한국어](README.ko.md) · [日本語](README.ja.md) · **中文**

<img src="https://capsule-render.vercel.app/api?type=rect&height=150&color=0:000000,50:0d0221,100:000000&text=PUBG%20FIELD%20GUIDE&fontSize=44&fontColor=00F5D4&desc=9%E5%BC%A0%E5%9C%B0%E5%9B%BE%20%C2%B7%20%E6%AD%A6%E5%99%A8%20%C2%B7%20%E8%BD%A6%E8%BE%86%20%C2%B7%20%E8%A3%85%E5%A4%87&descAlignY=73&descSize=15&stroke=9B5DE5&strokeWidth=1" alt="PUBG FIELD GUIDE" width="100%" />

# 🎯 PUBG 完全指南

**从艾伦格到帕拉莫，9 张地图加上武器、配件、载具和装备，全部收在一页里 —— 一份给新手的 PUBG 入门指南。**

<a href="https://bigad2007.github.io/PUBG/"><img src="https://img.shields.io/badge/%E7%AB%8B%E5%8D%B3%E6%9F%A5%E7%9C%8B-00F5D4?style=for-the-badge&logo=googlechrome&logoColor=000000" alt="Live site" /></a>
<img src="https://img.shields.io/badge/HTML-9B5DE5?style=for-the-badge&logo=html5&logoColor=000000" alt="HTML" />
<img src="https://img.shields.io/badge/%E5%85%8D%E5%AE%89%E8%A3%85-00F5D4?style=for-the-badge&labelColor=000000" alt="No install" />
<img src="https://img.shields.io/badge/%E6%95%99%E8%82%B2%E7%94%A8%E6%8C%87%E5%8D%97-9B5DE5?style=for-the-badge&labelColor=000000" alt="Educational" />

</div>

---

## ✨ 里面有什么

| 版块 | 内容 |
|---|---|
| 🎮 基础概念 | 蓝圈、红区、空投、热门跳点等一开始最容易搞混的规则 |
| 🗺️ 九张地图 | 艾伦格 · 米拉玛 · 萨诺 · 维寒迪 · 泰戈 · 德斯顿 · 卡拉金 · 荣都 · 帕拉莫 |
| 📋 地图详情 | 六张地图的大小、地形、特殊系统、热门与安全跳点 |
| 🔫 武器 | 枪械卡片，按类型筛选 |
| 🔧 配件 | 倍镜 · 枪口 · 弹匣 · 握把 |
| 🚗 载具 | 各类交通工具的特点 |
| 🛡️ 防具 · 医疗 · 投掷物 | 装备与消耗品整理 |

---

## 🧠 页面是怎么动的

这是一张静态页面，但配上图片、筛选和灯箱，让它不像在"读文档"，更像在"翻图鉴"。

```mermaid
flowchart TD
    A["加载 index.html"] --> B["为卡片安排滚动显现<br/>IntersectionObserver"]
    B --> C["进入视口时<br/>opacity 0 → 1 · 从下往上"]
    A --> D["请求图片<br/>jsDelivr CDN"]
    D --> E{"图片加载成功?"}
    E -->|"是"| F["显示"]
    E -->|"否"| G["改用 raw.githubusercontent.com 重试"]
    G --> H{"成功?"}
    H -->|"是"| F
    H -->|"否"| I["加缓存参数重试"]
    I -->|"失败"| J["placehold.co 占位图"]
    A --> K["点击类型筛选标签"]
    K --> L["按 data 属性显示/隐藏卡片"]
    L --> M["重建灯箱分组<br/>只包含可见卡片"]
    A --> N["点击卡片图片"]
    N --> O["打开灯箱<br/>以当前网格中可见的卡片为一组"]
    O --> P["← → 切换 · ESC 关闭"]
```

### 实现要点

1. **图片三级兜底** — 先用 CDN 加载 PUBG 官方素材仓库（`pubg/api-assets`）的图片，失败就走 raw GitHub → 加缓存参数 → 占位图。任何一条路被挡，版面都不会坏。
2. **筛选与灯箱联动** — 被筛选隐藏的卡片也会从灯箱分组里去掉。在"只看轻装备"状态下翻图，出来的就全是轻装备。
3. **键盘支持** — 灯箱打开时 `←` `→` 切换，`ESC` 关闭。
4. **滚动显现** — 卡片不是一进页面就全部出现，而是在进入视口时才浮现，条目多的页面看起轻很多。

---

## 🗂️ 目录结构

```text
PUBG/
├── index.html   # 结构 · 样式 · 灯箱 · 筛选 · 图片兜底（单文件）
└── README.md
```

---

## 🚀 运行

```bash
git clone https://github.com/bigad2007/PUBG.git
cd PUBG
python3 -m http.server 8000
# http://localhost:8000
```

- 不用安装，也不用构建。
- 已部署的页面：<https://bigad2007.github.io/PUBG/>

---

## ⚠️ 版权与出处

- 地图图片使用 PUBG 官方仓库 [`pubg/api-assets`](https://github.com/pubg/api-assets) 的公开素材，使用时须遵守 [PUBG Developer Terms of Service](https://developer.pubg.com/tos)。
- 本页面以**教育目的**制作，禁止未授权复制、再分发和商用。
- PUBG 是 Krafton Inc. 的商标，本项目与 Krafton 无关。
- 游戏平衡每次更新都会变。数值只作参考，请同时核对游戏内实际信息。

---

<div align="center">

### 🔗 制作者

<a href="https://www.youtube.com/@Bigad2007"><img src="https://img.shields.io/badge/YouTube-FF0033?style=for-the-badge&logo=youtube&logoColor=FFFFFF" alt="YouTube" /></a>
<a href="https://discord.gg/bE5fAxyNWj"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=FFFFFF" alt="Discord" /></a>

<sub>© 2026 <b>Bigad</b> · 教育用指南</sub>

</div>
