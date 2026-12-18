<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/logo-dark-bg.svg">
    <img src="assets/logo-light-bg.svg" alt="HoldemForge" width="460">
  </picture>
</p>

<h1 align="center">德州扑克源码 / 德州撲克源碼：完整的俱乐部平台</h1>

<p align="center">
  自主部署 · 多人牌桌 · 私人俱乐部 · 管理后台 · Docker 一键部署<br>
  纯娱乐玩法，不涉及充值、提现和兑换
</p>

<p align="center">
  <a href="https://holdemforge.com/zh/texas-holdem-source-code/"><img src="https://img.shields.io/badge/%E5%AE%98%E7%BD%91-holdemforge.com-C8963E?style=flat-square" alt="官网：holdemforge.com"></a>
  <a href="https://t.me/holdemforge"><img src="https://img.shields.io/badge/Telegram-@holdemforge-26A5E4?style=flat-square&logo=telegram&logoColor=white" alt="Telegram：@holdemforge"></a>
  <a href="#部署"><img src="https://img.shields.io/badge/%E9%83%A8%E7%BD%B2-Docker_%E4%B8%80%E9%94%AE%E9%83%A8%E7%BD%B2-2496ED?style=flat-square&logo=docker&logoColor=white" alt="部署：Docker 一键部署"></a>
  <a href="https://holdemforge.com/zh/short-deck-omaha-source-code/"><img src="https://img.shields.io/badge/%E7%8E%A9%E6%B3%95-%E5%BE%B7%E5%B7%9E_%C2%B7_%E7%9F%AD%E7%89%8C_%C2%B7_%E5%A5%A5%E9%A9%AC%E5%93%88-2E7D32?style=flat-square" alt="玩法：德州、短牌、奥马哈"></a>
  <a href="#技术栈"><img src="https://img.shields.io/badge/%E6%8A%80%E6%9C%AF-Cocos_Creator_%C2%B7_Node.js_%C2%B7_MySQL_%C2%B7_Redis-555555?style=flat-square" alt="技术：Cocos Creator、Node.js、MySQL、Redis"></a>
  <a href="#我们不做的事"><img src="https://img.shields.io/badge/%E7%BA%AF%E5%A8%B1%E4%B9%90-%E4%B8%8D%E6%B6%89%E5%8F%8A%E5%85%85%E5%80%BC%E6%8F%90%E7%8E%B0-8B1E1E?style=flat-square" alt="纯娱乐，不涉及充值提现"></a>
</p>

<p align="center">
  <a href="#联系我们"><b>联系我们</b></a> ·
  <a href="https://holdemforge.com/zh/texas-holdem-source-code/">官网</a> ·
  <a href="#交付内容">交付内容</a> ·
  <a href="https://github.com/holdemforge/holdem-core">开源工具库</a> ·
  <a href="README.zh-Hant.md">繁體中文</a> ·
  <a href="https://github.com/HoldemForge/texas-holdem-source-code">English</a>
</p>

<p align="center">
  <img src="assets/table-all-in.gif" alt="德州扑克源码实际运行画面：九人牌桌，一人全下、两人跟注，翻出公共牌，赢家收走底池" width="260">
</p>

<p align="center">
  ✅ 免费开通演示账号 · ✅ 买之前先看代码 · ✅ 分两笔付款：40% + 60%<br>
  <a href="#联系我们"><b>联系我们</b></a>开通演示账号 · <a href="#购买流程">购买流程</a>
</p>

---

## 简介

HoldemForge 是一套开箱即用的**德州扑克俱乐部平台源码**。玩家可以创建俱乐部、邀请好友组局；运营方在后台管理玩家、俱乐部和内容。我们交付完整源码，在你自己的服务器上运行一个脚本即可完成部署。

**繁體中文摘要：** HoldemForge 是一套開箱即用的德州撲克俱樂部平台源碼（德州源碼、德撲源碼）：私人俱樂部、多人牌桌、管理後台，Docker 一鍵部署，可換品牌、按需定製；純娛樂，不涉及儲值、提現和兌換。

这里是 HoldemForge 的中文介绍；完整源码在购买后交付。更详细的中文说明见官网：[德州扑克源码](https://holdemforge.com/zh/texas-holdem-source-code/) · [自建扑克俱乐部](https://holdemforge.com/zh/poker-club-app/)。

> **纯娱乐。** 系统中没有钱包，也没有充值、提现、兑换功能，筹码仅用于牌桌计分。

## 核心功能

<table>
  <tr><th nowrap align="left" valign="top">玩法</th><td>德州扑克 · <a href="https://holdemforge.com/zh/short-deck-omaha-source-code/">短牌（36 张）· 奥马哈（4 张底牌）</a> · 无限注 / 底池限注 · 2～9 人 · 每桌单独设置盲注和带入范围</td></tr>
  <tr><th nowrap align="left" valign="top">俱乐部</th><td>创建俱乐部或凭俱乐部号加入 · 任命管理员、管理成员 · 自定义名称、头像和公告 · 只有获得授权的成员才能开桌</td></tr>
  <tr><th nowrap align="left" valign="top">牌桌</th><td>Straddle · 带入需会长审批 · 思考加时 · 观战 · 桌内聊天 · 发发看 · 发两次（Run It Twice）· 两手之间补充筹码 · 入座同 IP 检测 · 断线或切到后台后返回自动重连</td></tr>
  <tr><th nowrap align="left" valign="top">玩家</th><td>手机号（支持国际区号）或邮箱验证码注册 · 找回密码 · 个人资料、头像和签名 · 历史牌局与生涯数据 · 通知和消息中心</td></tr>
  <tr><th nowrap align="left" valign="top">运营</th><td>主管后台：玩家、俱乐部、广告、官网内容、短信 / 邮件服务商、注册开关 · 管理员后台：按俱乐部分配权限 · 两套宣传官网</td></tr>
  <tr><th nowrap align="left" valign="top">部署</th><td><a href="#部署">Docker 一键部署</a>：自动生成全部密钥，可自动申请 HTTPS 证书 · 更换域名无需重新打包客户端 · 更换品牌只需改一处 · 一台 Linux 服务器和一个域名</td></tr>
  <tr><th nowrap align="left" valign="top">语言</th><td>简体中文 · 繁體中文 · English · 日本語 · 한국어</td></tr>
  <tr><th nowrap align="left" valign="top">定制开发</th><td>支持按需求扩展玩法、功能与界面，不限于以上内容</td></tr>
</table>

## 适合谁

| 如果你是 | 可以用它来 |
|---|---|
| 朋友局、社群牌局的组织者 | 换上自己的品牌，在自己的服务器上搭建专属俱乐部 |
| 休闲 / 社交游戏工作室 | 以一套成熟的多人对战底座起步，专注开发自己的特色功能 |
| 承接定制开发的团队 | 换皮后直接交付给客户 |
| 想深入学习实时多人游戏的开发者 | 研究一套完整的 Cocos Creator + Node.js + WebSocket 项目 |

## 截图

按使用流程排列：登录 → 建俱乐部 → 开桌 → 牌桌 → 战绩。

<table>
  <tr>
    <td align="center" valign="top"><img src="assets/screenshots/sign-in.jpg" alt="德州扑克源码登录页：手机号或邮箱登录" width="200"><br><b>① 登录</b><br>手机号或邮箱登录<br><sub>Sign in by phone or email</sub></td>
    <td align="center" valign="top"><img src="assets/screenshots/news.jpg" alt="德州扑克平台首页的消息与资讯" width="200"><br><b>② 首页</b><br>消息中心与平台资讯<br><sub>Inbox: messages and news</sub></td>
    <td align="center" valign="top"><img src="assets/gifs/create-club.gif" alt="创建德州扑克俱乐部：输入俱乐部名称和口号，进入新俱乐部" width="200"><br><b>③ 创建俱乐部</b><br>设置名称与口号，一步建成<br><sub>Create a club</sub></td>
  </tr>
  <tr>
    <td align="center" valign="top"><img src="assets/screenshots/clubs.jpg" alt="我的德州扑克俱乐部：三个俱乐部各有一桌在打" width="200"><br><b>④ 我的俱乐部</b><br>进行中的牌桌一目了然<br><sub>My clubs and their live tables</sub></td>
    <td align="center" valign="top"><img src="assets/gifs/open-table.gif" alt="开桌：盲注 10/20、9 人、2 小时，带入需审批，进入新牌桌" width="200"><br><b>⑤ 开桌</b><br>设置盲注、人数和时长<br><sub>Open a table</sub></td>
    <td align="center" valign="top"><img src="assets/gifs/approve-buy-in.gif" alt="会长在牌桌上审批玩家的带入申请" width="200"><br><b>⑥ 带入审批</b><br>会长在牌桌内直接审批<br><sub>Approve buy-ins at the table</sub></td>
  </tr>
  <tr>
    <td align="center" valign="top"><img src="assets/screenshots/facing-raise.jpg" alt="九人德州扑克牌桌：面对加注，按底池比例下注" width="200"><br><b>⑦ 九人德州扑克牌桌</b><br>按底池比例快捷下注<br><sub>Nine-max Texas Hold'em</sub></td>
    <td align="center" valign="top"><img src="assets/screenshots/omaha.jpg" alt="奥马哈六人桌，手里 4 张底牌，按底池比例的下注按钮" width="200"><br><b>⑧ 奥马哈</b><br>4 张底牌，底池限注<br><sub>Pot-Limit Omaha</sub></td>
    <td align="center" valign="top"><img src="assets/screenshots/short-deck.jpg" alt="短牌六人桌摊牌，桌上显示 6+ 和前注" width="200"><br><b>⑨ 短牌</b><br>36 张牌，带前注<br><sub>Short Deck with antes</sub></td>
  </tr>
  <tr>
    <td colspan="3" align="center" valign="top"><img src="assets/screenshots/stats.jpg" alt="德州扑克战绩页：手数、入池率、翻前加注率、摊牌胜率等生涯数据和最近牌局" width="200"><br><b>⑩ 战绩</b><br>生涯数据与每局记录<br><sub>Career stats and game history</sub></td>
  </tr>
</table>

## 技术栈

| 模块 | 技术 |
|---|---|
| 玩家端 | Cocos Creator + TypeScript（网页 / H5） |
| 游戏服务器 | Node.js，WebSocket 实时通信 |
| 管理后台、官网 | Node.js |
| 数据 | MySQL、Redis |
| 部署 | Docker Compose，共 8 个容器，仅网关对外开放 |

```mermaid
flowchart LR
    P["玩家<br/>（浏览器 / 手机网页）"] -->|HTTPS| G["网关<br/>唯一对外入口，含玩家端网页"]
    OP["运营人员"] -->|HTTPS| G
    G -->|WebSocket| S["游戏服务器<br/>Node.js"]
    G --> M["主管后台"]
    G --> A["管理员后台"]
    G --> W["两套官网"]
    S --> DB[("MySQL")]
    S --> R[("Redis")]
    M --> DB
    M --> R
    A --> R
```

更多技术细节：[系统架构](docs/architecture.md)（服务组成、实时通信、一手牌怎么运行、筹码记账）· [目录结构](docs/project-structure.md)

## 部署

- **一个脚本完成安装**：`install.sh` 首次运行时自动生成全部密钥，可自动申请 HTTPS 证书，安装完成后自动自检；再次运行只重建有改动的服务。
- **代码中不含任何第三方密钥**：短信、邮件服务商在部署完成后到后台填写即可。
- **更换域名无需重新打包客户端**：服务器地址在部署时配置。
- **更换品牌只需改一处**：平台名称是一个配置项，图片按清单同名替换即可。
- **环境要求**：一台 Linux 服务器和一个域名，详细步骤见随附的部署指南。

## 交付内容

- 完整源码：玩家端、游戏服务器、主管后台、管理员后台、两套官网
- 一键部署包，附空数据库结构
- 部署指南、换品牌清单、开源组件许可清单
- 干净的源码快照：不含测试数据，不含第三方密钥

## 购买流程

1. **先试玩**：联系我们开通演示账号，用手机进测试服务器的牌桌玩几局。免费。
2. **看代码**：屏幕共享，我们带你看源码，并当场从零装一遍。
3. **付 40%**：交玩家端源码（Cocos Creator 工程）和部署指南。
4. **付 60%**：交游戏服务器、管理后台、官网和一键部署包，售后从这天算起。

付款用 USDT（TRC-20），直接付给我们，分两笔：先付 40% 拿到玩家端源码，确认没问题再付其余 60%。价格、每种授权包含什么，见官网的[价格和购买流程](https://holdemforge.com/zh/#pricing)。

## 常见问题

**可以先看演示吗？**
可以。联系我们开通测试服务器上的演示账号，用手机浏览器就能进牌桌试玩；想看源码，可以预约一次屏幕共享。

**玩家需要下载 App 吗？**
不需要，用手机或电脑的浏览器打开网址就能玩。同一套源码也可以打包成安卓和 iOS 原生 App，可以自己打包，也可以由我们代打包。

**拿到源码后能二次开发吗？**
能。交付的是完整的项目源码，不是编译后的安装包。用到的都是常见技术：TypeScript、Node.js、MySQL、Redis、Docker，找开发者接手不难，也可以自己借助 AI 开发。

**能按我们的需求定制吗？**
能。玩法、功能和界面都可以按需求扩展，不限于现有内容。把需求发给我们，评估后报价。

**价格是多少？**
价格和每种授权包含的内容都在官网：[价格和购买流程](https://holdemforge.com/zh/#pricing)。

## 开源项目

[**holdem-core**](https://github.com/holdemforge/holdem-core)：我们开源的德州扑克工具库（TypeScript），提供牌型判断（单核每秒约 2000 万手，已对全部 133,784,560 种七张牌组合做穷举验证）、精确胜率计算、边池结算和无偏洗牌。MIT 许可。

[**poker-starting-hand-equity**](https://github.com/HoldemForge/poker-starting-hand-equity)：德州扑克和短牌每一手起手牌在 2～9 人桌的翻牌前全押胜率，误差不超过 ±0.05 个百分点，CSV 表格和 npm 包，附可以重跑验证的生成脚本。MIT 许可。也可以直接看免费的[起手牌胜率表](https://holdemforge.com/zh/poker-starting-hand-chart/)。

## 我们不做的事

- 不包含、也不提供任何真钱功能。
- 不面向赌博用途销售，也不为此提供任何协助；在当地运营是否合规，由买家自行负责。

## 关于我们

HoldemForge 是一家独立的扑克软件工作室，作品包括这套平台、配套的部署工具，以及上面介绍的开源工具库。

## 联系我们

- 邮箱：[hello@holdemforge.com](mailto:hello@holdemforge.com)
- Telegram：[@holdemforge](https://t.me/holdemforge)
- 官网：[holdemforge.com](https://holdemforge.com/zh/)

我们会在 24 小时内回复。

**官方联系方式只有：** 邮箱 hello@holdemforge.com、Telegram @holdemforge。我们不会主动私信你，其他渠道都不是我们。
