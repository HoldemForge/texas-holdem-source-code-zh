<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/logo-dark-bg.svg">
    <img src="assets/logo-light-bg.svg" alt="HoldemForge" width="460">
  </picture>
</p>

<h1 align="center">德州撲克源碼：完整的俱樂部平台</h1>

<p align="center">
  自主部署 · 多人牌桌 · 私人俱樂部 · 管理後台 · Docker 一鍵部署<br>
  純娛樂玩法，不涉及充值、提現和兌換
</p>

<p align="center">
  <a href="#聯絡我們"><b>聯絡我們</b></a> ·
  <a href="https://holdemforge.com/zh-hant/texas-holdem-source-code/">官網</a> ·
  <a href="#交付內容">交付內容</a> ·
  <a href="https://github.com/holdemforge/holdem-core">開源工具庫</a> ·
  <a href="README.md">简体中文</a> ·
  <a href="https://github.com/HoldemForge/texas-holdem-source-code">English</a>
</p>

<p align="center">
  <img src="assets/table-all-in.gif" alt="德州撲克源碼實際運行畫面：九人牌桌，四人全下，翻出公共牌，贏家收走底池" width="260">
</p>

<p align="center">
  🎮 想先看看實際效果？<a href="#聯絡我們"><b>聯絡我們</b></a>開通專屬演示帳號，線上試玩完整的俱樂部和牌桌。
</p>

---

## 簡介

HoldemForge 是一套開箱即用的**德州撲克俱樂部平台源碼**。玩家可以建立俱樂部、邀請好友組局；運營方在後台管理玩家、俱樂部和內容。我們交付完整源碼，在你自己的伺服器上執行一個腳本即可完成部署。

這裡是 HoldemForge 的繁體中文介紹；完整源碼在購買後交付。更詳細的說明見官網：[德州撲克源碼](https://holdemforge.com/zh-hant/texas-holdem-source-code/) · [自建撲克俱樂部](https://holdemforge.com/zh-hant/poker-club-app/)。

> **純娛樂。** 系統中沒有錢包，也沒有充值、提現、兌換功能，籌碼僅用於牌桌計分。

## 適合誰

| 如果你是 | 可以用它來 |
|---|---|
| 朋友局、社群牌局的組織者 | 換上自己的品牌，在自己的伺服器上搭建專屬俱樂部 |
| 休閒 / 社交遊戲工作室 | 以一套成熟的多人對戰底座起步，專注開發自己的特色功能 |
| 承接定製開發的團隊 | 換皮後直接交付給客戶 |
| 想深入學習即時多人遊戲的開發者 | 研究一套完整的 Cocos Creator + Node.js + WebSocket 專案 |

## 功能

**三種玩法**：德州撲克、[短牌（36 張）、奧馬哈（4 張底牌）](https://holdemforge.com/zh-hant/short-deck-omaha-source-code/)。每桌可選無限注或底池限注，2～9 人，盲注和帶入範圍單獨設定。

**俱樂部**：建立俱樂部或憑俱樂部號加入；任命管理員、管理成員；自訂名稱、頭像和公告；只有獲得授權的成員才能開桌。

**牌桌**：支援 Straddle、帶入需會長審批、思考加時、觀戰、桌內聊天、發發看、發兩次（Run It Twice）、兩手之間補充籌碼、入座同 IP 檢測；斷線或切到後台後返回，自動重連。

**玩家**：手機號（支援國際區號）或郵箱驗證碼註冊；找回密碼；個人資料、頭像和簽名；歷史牌局與生涯資料；通知和訊息中心。

**運營**：主管後台（玩家、俱樂部、廣告、官網內容、簡訊 / 郵件服務商、註冊開關）；按俱樂部分配許可權的管理員後台；兩套宣傳官網。

**五種語言**：簡體中文、繁體中文、English、日本語、한국어。

**定製開發**：支援按需求擴充玩法、功能與介面，不限於以上內容。

## 截圖

<p>
  <img src="assets/screenshots/sign-in.jpg" alt="德州撲克源碼登入頁：手機號或郵箱登入" width="200">
  <img src="assets/screenshots/news.jpg" alt="德州撲克平台首頁的訊息與資訊" width="200">
  <img src="assets/screenshots/clubs.jpg" alt="我的德州撲克俱樂部：三個俱樂部各有一桌在打" width="200">
  <img src="assets/screenshots/facing-raise.jpg" alt="九人德州撲克牌桌：面對加註，按底池比例下注" width="200">
</p>

**德州撲克登入頁** · **平台首頁資訊** · **我的德州撲克俱樂部** · **九人德州撲克牌桌（面對加註）**

<p>
  <img src="assets/screenshots/omaha.jpg" alt="奧馬哈六人桌，手裡 4 張底牌，按底池比例的下注按鈕" width="200">
  <img src="assets/screenshots/short-deck.jpg" alt="短牌六人桌攤牌，桌上顯示 6+ 和前注" width="200">
</p>

**奧馬哈牌桌** · **短牌攤牌**

## 技術棧

| 模組 | 技術 |
|---|---|
| 玩家端 | Cocos Creator + TypeScript（網頁 / H5） |
| 遊戲伺服器 | Node.js，WebSocket 即時通訊 |
| 管理後台、官網 | Node.js |
| 資料 | MySQL、Redis |
| 部署 | Docker Compose，共 8 個容器，僅閘道對外開放 |

```mermaid
flowchart LR
    P["玩家<br/>（瀏覽器 / 手機網頁）"] -->|HTTPS| G["閘道<br/>唯一對外入口，含玩家端網頁"]
    OP["運營人員"] -->|HTTPS| G
    G -->|WebSocket| S["遊戲伺服器<br/>Node.js"]
    G --> M["主管後台"]
    G --> A["管理員後台"]
    G --> W["兩套官網"]
    S --> DB[("MySQL")]
    S --> R[("Redis")]
    M --> DB
    M --> R
    A --> R
```

## 部署

- **一個腳本完成安裝**：`install.sh` 首次執行時自動生成全部金鑰，可自動申請 HTTPS 證書，安裝完成後自動自檢；再次執行只重建有改動的服務。
- **程式碼中不含任何第三方金鑰**：簡訊、郵件服務商在部署完成後到後台填寫即可。
- **更換域名無需重新打包客戶端**：伺服器地址在部署時配置。
- **更換品牌只需改一處**：平台名稱是一個配置項，圖片按清單同名替換即可。
- **環境要求**：一台 Linux 伺服器和一個域名，詳細步驟見隨附的部署指南。

## 交付內容

- 完整源碼：玩家端、遊戲伺服器、主管後台、管理員後台、兩套官網
- 一鍵部署包，附空資料庫結構
- 部署指南、換品牌清單、開源元件許可清單
- 乾淨的源碼快照：不含測試資料，不含第三方金鑰

價格、授權方式和售後支援，歡迎[聯絡我們](#聯絡我們)。

## 開源專案

[**holdem-core**](https://github.com/holdemforge/holdem-core)：我們開源的德州撲克工具庫（TypeScript），提供牌型判斷（單核每秒約 2000 萬手，已對全部 133,784,560 種七張牌組合做窮舉驗證）、精確勝率計算、邊池結算和無偏洗牌。MIT 許可。

[**poker-starting-hand-equity**](https://github.com/HoldemForge/poker-starting-hand-equity)：德州撲克和短牌每一手起手牌在 2～9 人桌的翻牌前全押勝率，誤差不超過 ±0.05 個百分點，CSV 表格和 npm 套件，附可以重跑驗證的生成腳本。MIT 許可。也可以直接看免費的[起手牌勝率表](https://holdemforge.com/zh-hant/poker-starting-hand-chart/)。

## 我們不做的事

- 不包含、也不提供任何真錢功能。
- 不面向賭博用途銷售，也不為此提供任何協助；在當地運營是否合規，由買家自行負責。

## 關於我們

HoldemForge 是一家獨立的撲克軟體工作室，作品包括這套平台、配套的部署工具，以及上面介紹的開源工具庫。

## 聯絡我們

- 郵箱：[hello@holdemforge.com](mailto:hello@holdemforge.com)
- Telegram：[@holdemforge](https://t.me/holdemforge)
- 官網：[holdemforge.com](https://holdemforge.com/zh-hant/)

我們會在 24 小時內回覆。

**官方聯絡方式只有：** 郵箱 hello@holdemforge.com、Telegram @holdemforge。我們不會主動私信你，其他渠道都不是我們。
