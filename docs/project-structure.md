# 德州扑克源码目录结构：玩家端、游戏服务器、后台和一键部署包

**简体中文** · [繁體中文](project-structure.zh-Hant.md) · [English](https://github.com/HoldemForge/texas-holdem-source-code/blob/main/docs/project-structure.md) · [返回说明](../README.md)

HoldemForge 交付的是一整套能直接部署的德州扑克俱乐部平台源码。下面是交付包的目录结构，每个目录是什么、用什么写的。完整源码在购买后交付，这里只列结构。

## 总览

```text
holdemforge-source/
├── README.md、README.en.md     中英文说明：组件清单、开源许可、快速开始
├── deploy/
│   ├── 部署指南.md、DEPLOYMENT-GUIDE.en.md
│   ├── build-web.sh            构建玩家端网页
│   ├── web-mobile.build.json   网页构建配置
│   └── oneclick/               一键部署包
├── new-ready-to-build/         玩家端：Cocos Creator 3.8 + TypeScript
├── poker_server/game/          游戏服务器：Node.js
├── project-master/             主管后台：Node.js
├── project-oa/                 管理员后台：Node.js
├── introduce_server/           宣传官网（一）
└── new_introduce_server/       宣传官网（二）
```

## 玩家端 `new-ready-to-build/`

Cocos Creator 3.8.7 工程，游戏逻辑用 TypeScript 写。构建成网页（H5），玩家用手机或电脑的浏览器打开就能玩；同一个工程也可以打包成安卓和 iOS App。

| 目录 | 内容 |
|---|---|
| `assets/script/` | 游戏逻辑，75 个 TypeScript 文件，按界面分：`login` 登录注册、`GameLobby` 大厅、`GameClub` 俱乐部、`GameRoom` 房间列表、`GameTable` 牌桌、`GameCareer` 战绩、`GamePersonal` 个人中心、`common` 网络和公用组件 |
| `assets/bundle/` | 界面预制件、图片、音效和动画 |
| `assets/resources/` | 启动配置、加载页、多语言文本（简体中文、繁體中文、English、日本語、한국어） |
| `extensions/` | 用到的 Oops 框架插件（MIT 许可，交付时保留许可证） |
| `build-templates/` | 网页模板。服务器地址在部署时写进 `runtime-config.js`，换域名不用重新打包 |
| `native/` | 安卓、iOS 原生工程配置 |

## 游戏服务器 `poker_server/game/`

Node.js 写的实时牌局服务器。牌局全部在服务器上运行，玩家端只负责显示和发送操作。

| 目录 / 文件 | 内容 |
|---|---|
| `app.js` | HTTP 接口（注册、登录、验证码等）和主 WebSocket |
| `room_ws.js` | 牌桌 WebSocket |
| `common/dezhoupoker/` | 牌局引擎：`PokerGame.js` 是牌局主流程（洗牌发牌、下注轮、摊牌分池、结算）；三种玩法的规则在 `DZGameLogic.js`、`VariantLogic.js`、`variants.js`；`core/`、`managers/` 是模块化的下注、分池和状态计算，每手和主流程对比核对；`security/` 是安全随机数 |
| `common/dezhoupoker/tests/` | 单元测试 10 个文件、约 265 个用例，覆盖下注、发牌、分池、计时、状态和安全随机数等模块 |
| `common/money/` | 筹码记账：每笔筹码变动在一个 MySQL 事务里完成，锁定相关行，同一笔不会重复记账 |
| `common/class/` | 俱乐部、房间等业务对象 |
| `common/logic/`、`common/http/` | 用户、房间、聊天等业务逻辑和 HTTP 接口 |
| `common/services/` | 房间到期散场、文件存储、短信和邮件服务商对接等服务 |
| `Dockerfile` | 容器镜像 |

## 主管后台 `project-master/`

平台运营方用的后台：管理玩家、俱乐部、广告、官网内容、短信和邮件服务商、注册开关。`routes/` 是接口，`public/` 是后台网页。

## 管理员后台 `project-oa/`

给俱乐部管理员用的后台，权限按俱乐部分配，每个管理员只看得到自己负责的俱乐部。

## 两套宣传官网 `introduce_server/`、`new_introduce_server/`

两套风格不同的宣传网站，任选一套或都用。网站的基本设置在部署时的配置文件里填写；`introduce_server` 的设置也可以在主管后台里改。

## 一键部署包 `deploy/oneclick/`

| 文件 | 内容 |
|---|---|
| `install.sh` | 一键安装：首次运行自动生成全部密钥，可自动申请 HTTPS 证书，装完自检；再次运行只重建有改动的服务 |
| `docker-compose.yml` | 全部服务的容器编排，只有网关对外 |
| `compose.https.yml`、`compose.edge.yml`、`compose.port.yml` | 三种对外方式：自带 Caddy 自动申请和续期 HTTPS 证书；接入服务器上已有的反向代理网络；或把网关开到本机一个端口，交给你自己的反向代理 |
| `gateway/` | 网关配置：按域名把请求转给玩家端网页、游戏服务器、两个后台和官网 |
| `mysql/` | 空数据库结构，不含任何数据 |
| `media-seed/` | 默认的通知页广告图和后台图标，同名替换即可换成你的 |
| `site.env.example`、`site.env.example.zh-CN` | 站点配置模板（英文、中文） |
| `update-web.sh` | 更新玩家端网页 |

## 交付包里没有的

- 测试数据、任何真实用户数据。
- 第三方密钥：短信、邮件服务商在部署完成后到主管后台填写。
- 版本库历史。

## 可以按需求定制

玩法、功能和界面都可以按你的需求定制开发，不限于以上内容。

---

想先看看实际效果？[联系我们](../README.md#联系我们)开通专属演示账号。另见：[系统架构](architecture.md)。
