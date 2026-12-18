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
  <a href="https://holdemforge.com/zh-hant/texas-holdem-source-code/"><img src="https://img.shields.io/badge/%E5%AE%98%E7%B6%B2-holdemforge.com-C8963E?style=flat-square" alt="官網：holdemforge.com"></a>
  <a href="https://t.me/holdemforge"><img src="https://img.shields.io/badge/Telegram-@holdemforge-26A5E4?style=flat-square&logo=telegram&logoColor=white" alt="Telegram：@holdemforge"></a>
  <a href="#部署"><img src="https://img.shields.io/badge/%E9%83%A8%E7%BD%B2-Docker_%E4%B8%80%E9%8D%B5%E9%83%A8%E7%BD%B2-2496ED?style=flat-square&logo=docker&logoColor=white" alt="部署：Docker 一鍵部署"></a>
  <a href="https://holdemforge.com/zh-hant/short-deck-omaha-source-code/"><img src="https://img.shields.io/badge/%E7%8E%A9%E6%B3%95-%E5%BE%B7%E5%B7%9E_%C2%B7_%E7%9F%AD%E7%89%8C_%C2%B7_%E5%A5%A7%E9%A6%AC%E5%93%88-2E7D32?style=flat-square" alt="玩法：德州、短牌、奧馬哈"></a>
  <a href="#技術棧"><img src="https://img.shields.io/badge/%E6%8A%80%E8%A1%93-Cocos_Creator_%C2%B7_Node.js_%C2%B7_MySQL_%C2%B7_Redis-555555?style=flat-square" alt="技術：Cocos Creator、Node.js、MySQL、Redis"></a>
  <a href="#我們不做的事"><img src="https://img.shields.io/badge/%E7%B4%94%E5%A8%9B%E6%A8%82-%E4%B8%8D%E6%B6%89%E5%8F%8A%E5%85%85%E5%80%BC%E6%8F%90%E7%8F%BE-8B1E1E?style=flat-square" alt="純娛樂，不涉及充值提現"></a>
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
  <img src="assets/table-all-in.gif" alt="德州撲克源碼實際運行畫面：九人牌桌，一人全下、兩人跟注，翻出公共牌，贏家收走底池" width="260">
</p>

<p align="center">
  ✅ 免費開通演示帳號 · ✅ 買之前先看程式碼 · ✅ 分兩筆付款：40% + 60%<br>
  <a href="#聯絡我們"><b>聯絡我們</b></a>開通演示帳號 · <a href="#購買流程">購買流程</a>
</p>

---

## 簡介

HoldemForge 是一套開箱即用的**德州撲克俱樂部平台源碼**。玩家可以建立俱樂部、邀請好友組局；運營方在後台管理玩家、俱樂部和內容。我們交付完整源碼，在你自己的伺服器上執行一個腳本即可完成部署。

這裡是 HoldemForge 的繁體中文介紹；完整源碼在購買後交付。更詳細的說明見官網：[德州撲克源碼](https://holdemforge.com/zh-hant/texas-holdem-source-code/) · [自建撲克俱樂部](https://holdemforge.com/zh-hant/poker-club-app/)。

> **純娛樂。** 系統中沒有錢包，也沒有充值、提現、兌換功能，籌碼僅用於牌桌計分。

## 核心功能

<table>
  <tr><th nowrap align="left" valign="top">玩法</th><td>德州撲克 · <a href="https://holdemforge.com/zh-hant/short-deck-omaha-source-code/">短牌（36 張）· 奧馬哈（4 張底牌）</a> · 無限注 / 底池限注 · 2～9 人 · 每桌單獨設定盲注和帶入範圍</td></tr>
  <tr><th nowrap align="left" valign="top">俱樂部</th><td>建立俱樂部或憑俱樂部號加入 · 任命管理員、管理成員 · 自訂名稱、頭像和公告 · 只有獲得授權的成員才能開桌</td></tr>
  <tr><th nowrap align="left" valign="top">牌桌</th><td>Straddle · 帶入需會長審批 · 思考加時 · 觀戰 · 桌內聊天 · 發發看 · 發兩次（Run It Twice）· 兩手之間補充籌碼 · 入座同 IP 檢測 · 斷線或切到後台後返回自動重連</td></tr>
  <tr><th nowrap align="left" valign="top">玩家</th><td>手機號（支援國際區號）或郵箱驗證碼註冊 · 找回密碼 · 個人資料、頭像和簽名 · 歷史牌局與生涯資料 · 通知和訊息中心</td></tr>
  <tr><th nowrap align="left" valign="top">運營</th><td>主管後台：玩家、俱樂部、廣告、官網內容、簡訊 / 郵件服務商、註冊開關 · 管理員後台：按俱樂部分配權限 · 兩套宣傳官網</td></tr>
  <tr><th nowrap align="left" valign="top">部署</th><td><a href="#部署">Docker 一鍵部署</a>：自動生成全部金鑰，可自動申請 HTTPS 證書 · 更換域名無需重新打包客戶端 · 更換品牌只需改一處 · 一台 Linux 伺服器和一個域名</td></tr>
  <tr><th nowrap align="left" valign="top">語言</th><td>簡體中文 · 繁體中文 · English · 日本語 · 한국어</td></tr>
  <tr><th nowrap align="left" valign="top">定製開發</th><td>支援按需求擴充玩法、功能與介面，不限於以上內容</td></tr>
</table>

## 適合誰

| 如果你是 | 可以用它來 |
|---|---|
| 朋友局、社群牌局的組織者 | 換上自己的品牌，在自己的伺服器上搭建專屬俱樂部 |
| 休閒 / 社交遊戲工作室 | 以一套成熟的多人對戰底座起步，專注開發自己的特色功能 |
| 承接定製開發的團隊 | 換皮後直接交付給客戶 |
| 想深入學習即時多人遊戲的開發者 | 研究一套完整的 Cocos Creator + Node.js + WebSocket 專案 |

## 截圖

按使用流程排列：登入 → 建俱樂部 → 開桌 → 牌桌 → 戰績。

<table>
  <tr>
    <td align="center" valign="top"><img src="assets/screenshots/sign-in.jpg" alt="德州撲克源碼登入頁：手機號或郵箱登入" width="200"><br><b>① 登入</b><br>手機號或郵箱登入<br><sub>Sign in by phone or email</sub></td>
    <td align="center" valign="top"><img src="assets/screenshots/news.jpg" alt="德州撲克平台首頁的訊息與資訊" width="200"><br><b>② 首頁</b><br>訊息中心與平台資訊<br><sub>Inbox: messages and news</sub></td>
    <td align="center" valign="top"><img src="assets/gifs/create-club.gif" alt="建立德州撲克俱樂部：輸入俱樂部名稱和口號，進入新俱樂部" width="200"><br><b>③ 建立俱樂部</b><br>設定名稱與口號，一步建成<br><sub>Create a club</sub></td>
  </tr>
  <tr>
    <td align="center" valign="top"><img src="assets/screenshots/clubs.jpg" alt="我的德州撲克俱樂部：三個俱樂部各有一桌在打" width="200"><br><b>④ 我的俱樂部</b><br>進行中的牌桌一目瞭然<br><sub>My clubs and their live tables</sub></td>
    <td align="center" valign="top"><img src="assets/gifs/open-table.gif" alt="開桌：盲注 10/20、9 人、2 小時，帶入需審批，進入新牌桌" width="200"><br><b>⑤ 開桌</b><br>設定盲注、人數和時長<br><sub>Open a table</sub></td>
    <td align="center" valign="top"><img src="assets/gifs/approve-buy-in.gif" alt="會長在牌桌上審批玩家的帶入申請" width="200"><br><b>⑥ 帶入審批</b><br>會長在牌桌內直接審批<br><sub>Approve buy-ins at the table</sub></td>
  </tr>
  <tr>
    <td align="center" valign="top"><img src="assets/screenshots/facing-raise.jpg" alt="九人德州撲克牌桌：面對加註，按底池比例下注" width="200"><br><b>⑦ 九人德州撲克牌桌</b><br>按底池比例快捷下注<br><sub>Nine-max Texas Hold'em</sub></td>
    <td align="center" valign="top"><img src="assets/screenshots/omaha.jpg" alt="奧馬哈六人桌，手裡 4 張底牌，按底池比例的下注按鈕" width="200"><br><b>⑧ 奧馬哈</b><br>4 張底牌，底池限注<br><sub>Pot-Limit Omaha</sub></td>
    <td align="center" valign="top"><img src="assets/screenshots/short-deck.jpg" alt="短牌六人桌攤牌，桌上顯示 6+ 和前注" width="200"><br><b>⑨ 短牌</b><br>36 張牌，帶前注<br><sub>Short Deck with antes</sub></td>
  </tr>
  <tr>
    <td colspan="3" align="center" valign="top"><img src="assets/screenshots/stats.jpg" alt="德州撲克戰績頁：手數、入池率、翻前加註率、攤牌勝率等生涯資料和最近牌局" width="200"><br><b>⑩ 戰績</b><br>生涯資料與每局記錄<br><sub>Career stats and game history</sub></td>
  </tr>
</table>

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

更多技術細節：[系統架構](docs/architecture.zh-Hant.md)（服務組成、即時通訊、一手牌怎麼進行、籌碼記帳）· [目錄結構](docs/project-structure.zh-Hant.md)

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

## 購買流程

1. **先試玩**：聯絡我們開通演示帳號，用手機進測試伺服器的牌桌玩幾局。免費。
2. **看程式碼**：螢幕共享，我們帶你看源碼，並當場從零裝一遍。
3. **付 40%**：交玩家端源碼（Cocos Creator 工程）和部署指南。
4. **付 60%**：交遊戲伺服器、管理後台、官網和一鍵部署包，售後從這天算起。

付款用 USDT（TRC-20），直接付給我們，分兩筆：先付 40% 拿到玩家端源碼，確認沒問題再付其餘 60%。價格、每種授權包含什麼，見官網的[價格和購買流程](https://holdemforge.com/zh-hant/#pricing)。

## 常見問題

**可以先看演示嗎？**
可以。聯絡我們開通測試伺服器上的演示帳號，用手機瀏覽器就能進牌桌試玩；想看源碼，可以預約一次螢幕共享。

**玩家需要下載 App 嗎？**
不需要，用手機或電腦的瀏覽器開啟網址就能玩。同一套源碼也可以打包成安卓和 iOS 原生 App，可以自己打包，也可以由我們代打包。

**拿到源碼後能二次開發嗎？**
能。交付的是完整的專案源碼，不是編譯後的安裝包。用到的都是常見技術：TypeScript、Node.js、MySQL、Redis、Docker，找開發者接手不難，也可以自己藉助 AI 開發。

**能按我們的需求定製嗎？**
能。玩法、功能和介面都可以按需求擴充，不限於現有內容。把需求發給我們，評估後報價。

**價格是多少？**
價格和每種授權包含的內容都在官網：[價格和購買流程](https://holdemforge.com/zh-hant/#pricing)。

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
