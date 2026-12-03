<div align="center">

[English](README.md) · [한국어](README.ko.md) · **日本語** · [中文](README.zh.md)

<img src="https://capsule-render.vercel.app/api?type=rect&height=150&color=0:000000,50:0d0221,100:000000&text=PUBG%20FIELD%20GUIDE&fontSize=44&fontColor=00F5D4&desc=9%E3%83%9E%E3%83%83%E3%83%97%20%C2%B7%20%E6%AD%A6%E5%99%A8%20%C2%B7%20%E8%BB%8A%E4%B8%A1%20%C2%B7%20%E8%A3%85%E5%82%99&descAlignY=73&descSize=15&stroke=9B5DE5&strokeWidth=1" alt="PUBG FIELD GUIDE" width="100%" />

# 🎯 PUBG 完全ガイド

**エランゲルからパラモまで、9つのマップと武器・アタッチメント・車両・装備を1ページにまとめた PUBG 入門ガイド。**

<a href="https://bigad2007.github.io/PUBG/"><img src="https://img.shields.io/badge/%E7%AB%8B%E5%8D%B3%E8%A6%8B%E3%82%8B-00F5D4?style=for-the-badge&logo=googlechrome&logoColor=000000" alt="Live site" /></a>
<img src="https://img.shields.io/badge/HTML-9B5DE5?style=for-the-badge&logo=html5&logoColor=000000" alt="HTML" />
<img src="https://img.shields.io/badge/%E3%82%A4%E3%83%B3%E3%82%B9%E3%83%88%E3%83%BC%E3%83%AB%E4%B8%8D%E8%A6%81-00F5D4?style=for-the-badge&labelColor=000000" alt="No install" />
<img src="https://img.shields.io/badge/%E6%95%99%E8%82%B2%E7%94%A8%E3%82%AC%E3%82%A4%E3%83%89-9B5DE5?style=for-the-badge&labelColor=000000" alt="Educational" />

</div>

---

## ✨ 収録内容

| セクション | 内容 |
|---|---|
| 🎮 基本概念 | ブルーゾーン・レッドゾーン・ケアパッケージ・ホットドロップなど、最初に混乱しやすいルール |
| 🗺️ 9つのマップ | エランゲル · ミラマー · サノック · ヴィケンディ · テゴ · デストン · カラキン · ロンド · パラモ |
| 📋 マップ詳細 | 6マップの広さ・地形・特殊システム・ホットドロップ/セーフドロップ |
| 🔫 武器 | 銃器カード＋種類別フィルター |
| 🔧 アタッチメント | スコープ · マズル · マガジン · グリップ |
| 🚗 車両 | 移動手段ごとの特徴 |
| 🛡️ 防具・回復・投擲物 | 装備と消耗品の整理 |

---

## 🧠 ページの動き

静的ページですが、画像とフィルター・ライトボックスを組み合わせて「読む文書」ではなく「眺める図鑑」のように動くようにしました。

```mermaid
flowchart TD
    A["index.html を読み込み"] --> B["カードにスクロールリビールを予約<br/>IntersectionObserver"]
    B --> C["画面に入ると<br/>opacity 0 → 1 · 下から上へ"]
    A --> D["画像リクエスト<br/>jsDelivr CDN"]
    D --> E{"画像の読み込み成功?"}
    E -->|"はい"| F["表示"]
    E -->|"いいえ"| G["raw.githubusercontent.com で再試行"]
    G --> H{"成功?"}
    H -->|"はい"| F
    H -->|"いいえ"| I["キャッシュバスターで再試行"]
    I -->|"失敗"| J["placehold.co の代替画像"]
    A --> K["種類フィルターのタブをクリック"]
    K --> L["data 属性でカードを表示/非表示"]
    L --> M["ライトボックスのグループを再構成<br/>表示中のカードのみ"]
    A --> N["カード画像をクリック"]
    N --> O["ライトボックスを開く<br/>このグリッドで表示中のカードをグループに"]
    O --> P["← → で移動 · ESC で閉じる"]
```

### 実装のポイント

1. **画像の3段フォールバック** — PUBG 公式アセットリポジトリ（`pubg/api-assets`）の画像をまず CDN から読み、失敗すれば raw GitHub → キャッシュバスター → プレースホルダーの順に切り替えます。一つの経路が塞がれてもページは崩れません。
2. **フィルターとライトボックスが連動** — フィルターで隠したカードはライトボックスのグループからも外れます。「軽装備のみ表示」の状態で写真を送ると軽装備だけが順に出ます。
3. **キーボード対応** — ライトボックス表示中に `←` `→` で移動、`ESC` で閉じる。
4. **スクロールリビール** — カードは最初から全部見えず、画面に入ったときに現れます。項目の多いページでも軽く感じます。

---

## 🗂️ 構成

```text
PUBG/
├── index.html   # マークアップ・スタイル・ライトボックス・フィルター・画像フォールバック（単一ファイル）
└── README.md
```

---

## 🚀 実行

```bash
git clone https://github.com/bigad2007/PUBG.git
cd PUBG
python3 -m http.server 8000
# http://localhost:8000
```

- インストールもビルドもありません。
- 公開済みページ: <https://bigad2007.github.io/PUBG/>

---

## ⚠️ 著作権・出典

- マップ画像は PUBG 公式リポジトリ [`pubg/api-assets`](https://github.com/pubg/api-assets) の公開アセットを使用しています。利用時は [PUBG Developer Terms of Service](https://developer.pubg.com/tos) に従ってください。
- このページは**教育目的**で作られています。無断複製・再配布・商用利用を禁じます。
- PUBG は Krafton Inc. の商標です。本プロジェクトは Krafton とは関係ありません。
- ゲームバランスはパッチごとに変わります。数値は参考程度に見て、実際のゲーム内情報も合わせて確認してください。

---

<div align="center">

### 🔗 作った人

<a href="https://www.youtube.com/@Bigad2007"><img src="https://img.shields.io/badge/YouTube-FF0033?style=for-the-badge&logo=youtube&logoColor=FFFFFF" alt="YouTube" /></a>
<a href="https://discord.gg/bE5fAxyNWj"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=FFFFFF" alt="Discord" /></a>

<sub>© 2026 <b>Bigad</b> · 教育用ガイド</sub>

</div>
