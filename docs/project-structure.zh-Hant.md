# 德州撲克源碼目錄結構：玩家端、遊戲伺服器、後台和一鍵部署包

[简体中文](project-structure.md) · **繁體中文** · [English](https://github.com/HoldemForge/texas-holdem-source-code/blob/main/docs/project-structure.md) · [返回說明](../README.zh-Hant.md)

HoldemForge 交付的是一整套能直接部署的德州撲克俱樂部平台源碼。下面是交付包的目錄結構，每個目錄是什麼、用什麼寫的。完整源碼在購買後交付，這裡只列結構。

## 總覽

```text
holdemforge-source/
├── README.md、README.en.md     中英文說明：元件清單、開源授權、快速開始
├── deploy/
│   ├── 部署指南.md、DEPLOYMENT-GUIDE.en.md
│   ├── build-web.sh            建置玩家端網頁
│   ├── web-mobile.build.json   網頁建置設定
│   └── oneclick/               一鍵部署包
├── new-ready-to-build/         玩家端：Cocos Creator 3.8 + TypeScript
├── poker_server/game/          遊戲伺服器：Node.js
├── project-master/             主管後台：Node.js
├── project-oa/                 管理員後台：Node.js
├── introduce_server/           宣傳官網（一）
└── new_introduce_server/       宣傳官網（二）
```

## 玩家端 `new-ready-to-build/`

Cocos Creator 3.8.7 工程，遊戲邏輯用 TypeScript 寫。構建成網頁（H5），玩家用手機或電腦的瀏覽器開啟就能玩；同一個工程也可以打包成安卓和 iOS App。

| 目錄 | 內容 |
|---|---|
| `assets/script/` | 遊戲邏輯，75 個 TypeScript 檔案，按介面分：`login` 登入註冊、`GameLobby` 大廳、`GameClub` 俱樂部、`GameRoom` 房間列表、`GameTable` 牌桌、`GameCareer` 戰績、`GamePersonal` 個人中心、`common` 網路和公用元件 |
| `assets/bundle/` | 介面預製件、圖片、音效和動畫 |
| `assets/resources/` | 啟動配置、載入頁、多語言文字（簡體中文、繁體中文、English、日本語、한국어） |
| `extensions/` | 用到的 Oops 框架擴充元件（MIT 許可，交付時保留許可證） |
| `build-templates/` | 網頁模板。伺服器地址在部署時寫進 `runtime-config.js`，換域名不用重新打包 |
| `native/` | 安卓、iOS 原生工程配置 |

## 遊戲伺服器 `poker_server/game/`

Node.js 寫的即時牌局伺服器。牌局全部在伺服器上執行，玩家端只負責顯示和傳送操作。

| 目錄 / 檔案 | 內容 |
|---|---|
| `app.js` | HTTP 介面（註冊、登入、驗證碼等）和主 WebSocket |
| `room_ws.js` | 牌桌 WebSocket |
| `common/dezhoupoker/` | 牌局引擎：`PokerGame.js` 是牌局主流程（洗牌發牌、下注輪、攤牌分池、結算）；三種玩法的規則在 `DZGameLogic.js`、`VariantLogic.js`、`variants.js`；`core/`、`managers/` 是模組化的下注、分池和狀態計算，每手和主流程對比核對；`security/` 是安全隨機數 |
| `common/dezhoupoker/tests/` | 單元測試 10 個檔案、約 265 個用例，覆蓋下注、發牌、分池、計時、狀態和安全隨機數等模組 |
| `common/money/` | 籌碼記帳：每筆籌碼變動在一個 MySQL 事務裡完成，鎖定相關行，同一筆不會重複記帳 |
| `common/class/` | 俱樂部、房間等業務物件 |
| `common/logic/`、`common/http/` | 使用者、房間、聊天等業務邏輯和 HTTP 介面 |
| `common/services/` | 房間到期散場、檔案儲存、簡訊和郵件服務商對接等服務 |
| `Dockerfile` | 容器映像 |

## 主管後台 `project-master/`

平台運營方用的後台：管理玩家、俱樂部、廣告、官網設定、簡訊和郵件服務商、註冊開關。`routes/` 是介面，`public/` 是後台網頁。

## 管理員後台 `project-oa/`

給俱樂部管理員用的後台，權限按俱樂部分配，每個管理員只看得到自己負責的俱樂部。

## 兩套宣傳官網 `introduce_server/`、`new_introduce_server/`

兩套風格不同的宣傳網站，任選一套或都用。網站的基本設定在部署時的配置檔案裡填寫；`introduce_server` 的設定也可以在主管後台裡改。

## 一鍵部署包 `deploy/oneclick/`

| 檔案 | 內容 |
|---|---|
| `install.sh` | 一鍵安裝：首次執行自動生成全部金鑰，可自動申請 HTTPS 證書，裝完自檢；再次執行只重建有改動的服務 |
| `docker-compose.yml` | 全部服務的容器編排，只有閘道對外 |
| `compose.https.yml`、`compose.edge.yml`、`compose.port.yml` | 三種對外方式：自帶 Caddy 自動申請和續期 HTTPS 證書；接入伺服器上已有的反向代理網路；或把閘道開到本機一個連接埠，交給你自己的反向代理 |
| `gateway/` | 閘道配置：按域名把請求轉給玩家端網頁、遊戲伺服器、兩個後台和官網 |
| `mysql/` | 空資料庫結構，不含任何資料 |
| `media-seed/` | 預設的通知頁廣告圖和後台圖示，同名替換即可換成你的 |
| `site.env.example`、`site.env.example.zh-CN` | 站點配置模板（英文、中文） |
| `update-web.sh` | 更新玩家端網頁 |

## 交付包裡沒有的

- 測試資料、任何真實使用者資料。
- 第三方金鑰：簡訊、郵件服務商在部署完成後到主管後台填寫。
- 版本庫歷史。

## 可以按需求定製

玩法、功能和介面都可以按你的需求定製開發，不限於以上內容。

---

想先看看實際效果？[聯絡我們](../README.zh-Hant.md#聯絡我們)開通專屬演示帳號。另見：[系統架構](architecture.zh-Hant.md)。
