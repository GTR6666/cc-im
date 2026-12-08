<div align="center">

# CC商聊 · 仿辣椒聊 IM 即时通讯系统

**PHP 8 + PDO + 原生 JS 全栈复刻 · 零框架 · 零 Composer 依赖 · SQLite 开箱即用**

私聊 / 群聊 / WebRTC 语音视频 / 群直播 / 朋友圈 / CC币钱包 / USDT 充值 / 管理后台

[![PHP](https://img.shields.io/badge/PHP-%3E%3D8.0-777BB4?logo=php&logoColor=white)](https://www.php.net/)
[![SQLite](https://img.shields.io/badge/DB-SQLite%20%7C%20MySQL-003B57?logo=sqlite&logoColor=white)](https://www.sqlite.org/)
[![WebRTC](https://img.shields.io/badge/WebRTC-P2P%20%2B%20Live-333333?logo=webrtc&logoColor=white)](https://webrtc.org/)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![No Framework](https://img.shields.io/badge/Framework-None-blueviolet.svg)](#-技术栈)
[![Sponsor](https://img.shields.io/badge/%F0%9F%92%96-Sponsor%20USDT-26A17B.svg)](#-赞助支持)

<img src="docs/screenshots/frontend/01-home.jpeg" width="180" alt="消息列表">
<img src="docs/screenshots/frontend/03-moments.jpeg" width="180" alt="朋友圈">
<img src="docs/screenshots/backend/01-dashboard.jpeg" width="180" alt="管理后台">

</div>

---

## 📖 项目简介

一套**可直接部署运行**的即时通讯系统，用纯 PHP 手写全部前后端，不依赖 Laravel / ThinkPHP / Vue / React，也不需要 `composer install`。

下载 → 丢到站点目录 → 打开 `install.php` → 装好即用。默认 SQLite 单文件数据库，一台 1 核 1G 的小机器就能跑起来；生产环境切换到 MySQL 只需改 `config.php` 里一行。

> 本项目面向学习与二次开发：完整的会话模型、消息类型体系、长轮询推送、WebRTC 信令、资金账本、后台审计，全部代码可读、可改。

## ✨ 功能总览

### 客户端（前台）

| 模块 | 能力 |
|---|---|
| 账号 | 注册（邀请码，系统随机分配 6-9 位 CC号）、登录（CC号/邮箱/手机号）、记住我、设备管理、找回密码、封禁申诉、深色模式 |
| 消息 | 会话列表、未读数、置顶、免打扰、长轮询实时收发、消息撤回（2 分钟）、转发、多选、收藏、举报、聊天记录搜索 |
| 消息类型 | 文本、表情、图片、视频、语音、文件、红包（普通/拼手气）、转账、礼物、个人名片、群名片、通话记录、动态卡片、聊天记录卡片、直播卡片、系统消息 |
| 群聊 | 建群、可配置 6-9 位群号、成员管理（管理员/禁言/踢人/转让/解散）、全员禁言、@群成员、群公告、多条消息置顶、入群审批、群语音 / 群视频 / 群直播 |
| 通话 | WebRTC 1v1 语音视频、群通话（星型 mesh）、呼叫 / 接听 / 拒绝 / 挂断、通话记录 |
| 直播 | 群直播、主播开播、观众进入、弹幕、礼物、在线人数、结束直播 |
| 朋友圈 | 发布（文字 / 9 图 / 视频 / 可见范围）、点赞、评论回复、转发、未读小红点 |
| 通讯录 | 好友列表（字母索引）、精确搜索、好友申请、备注、拉黑、群聊列表 |
| 钱包 | CC币余额与明细、USDT（TRC20）链上自动匹配充值、提现申请、转账、红包、礼物、VIP / SVIP、靓号商城 |
| 其他 | 官方公告、联系客服、扫一扫、邀请有礼（阶梯奖励）、PWA 添加到主屏幕 |

### 管理后台（`/admin`）

| 模块 | 能力 |
|---|---|
| 总览 | 用户 / 消息 / 群组 / 动态 / 充值 / 在线统计、7 日趋势、待办、最近注册与订单 |
| 用户 | 搜索筛选、封禁解封（定时 / 永久）、加减 CC币、设置会员等级、重置密码、删除 |
| 群组 | 群列表、成员查看、解散、转让、改人数上限、发群公告 |
| 消息审计 | 关键词 / 用户 / 群 / 类型 / 日期筛选、查看原文、撤回、删除 |
| 资金 | USDT 收款设置、充值订单、手动通过 / 拒绝 / 补单、提现审核、全量流水、CSV 导出 |
| 运营 | 礼物、会员套餐、邀请阶梯奖励（规则 CRUD）、靓号、表情、公告、申诉与举报 |
| 系统 | 站点信息、客服、注册开关、SMTP 邮件（含测试发信）、通话 / 直播开关、数据维护与清理 |
| 安全 | 多管理员 + 角色（super / ops / finance）、操作日志、登录日志 |

## 🚀 快速开始

环境要求：**PHP >= 8.0**，扩展 `pdo_sqlite` `curl` `gd` `mbstring` `fileinfo` `openssl`。

```bash
git clone https://github.com/GTR6666/cc-im.git
cd cc-im

# 启动内置服务器
PHP_CLI_SERVER_WORKERS=8 php -S 0.0.0.0:8899 -t .

# 浏览器打开安装向导
# http://127.0.0.1:8899/install.php
```

安装向导自动建表并写入演示数据：

| 角色 | 账号 | 密码 |
|---|---|---|
| 演示用户 | `740999800` | `aa123456` |
| 管理员 | `admin` | `admin123456` |

> ⚠️ 上线前务必修改管理员密码，并关闭演示数据。

生产部署（Nginx + PHP-FPM + MySQL + HTTPS + 定时任务）见 **[docs/部署指南.md](docs/部署指南.md)**。

## 🧱 技术栈

| 层 | 选型 |
|---|---|
| 后端 | PHP 8（原生，无框架）、PDO、SQLite / MySQL 双驱动 |
| 前端 | 原生 HTML / CSS / JavaScript（无构建、无 npm），响应式 + 深色模式 |
| 实时 | 长轮询（`api.php?action=long_poll`）推送消息与信令 |
| 音视频 | WebRTC P2P（1v1 / 星型多人），自建信令，STUN 可配置 |
| 数据 | 单入口 `api.php` 路由 + `lib/api_*.php` 模块化 |
| 部署 | 任意支持 PHP 的主机；已适配 Nginx / Apache / 宝塔面板 |

**代码规模**：约 2.4 万行 PHP + JS + CSS，86 个源文件。

## 📸 界面预览

### 客户端

<table>
<tr>
<td><img src="docs/screenshots/frontend/01-home.jpeg" width="200"><br><sub>消息列表</sub></td>
<td><img src="docs/screenshots/frontend/03-moments.jpeg" width="200"><br><sub>朋友圈</sub></td>
<td><img src="docs/screenshots/frontend/04-discover.jpeg" width="200"><br><sub>广场</sub></td>
<td><img src="docs/screenshots/frontend/08-wallet.jpeg" width="200"><br><sub>钱包</sub></td>
</tr>
<tr>
<td><img src="docs/screenshots/frontend/11-membership.jpeg" width="200"><br><sub>会员</sub></td>
<td><img src="docs/screenshots/frontend/12-vanity-numbers.jpeg" width="200"><br><sub>靓号商城</sub></td>
<td><img src="docs/screenshots/frontend/15-invite.jpeg" width="200"><br><sub>邀请有礼</sub></td>
<td><img src="docs/screenshots/frontend/22-landing.jpeg" width="200"><br><sub>宣传落地页</sub></td>
</tr>
</table>

<details>
<summary><b>展开全部 22 张前台截图</b></summary>
<br>

| 页面 | 预览 | 页面 | 预览 |
|---|---|---|---|
| 通讯录 | <img src="docs/screenshots/frontend/02-contacts.jpeg" width="160"> | 我的 | <img src="docs/screenshots/frontend/05-me.jpeg" width="160"> |
| 编辑资料 | <img src="docs/screenshots/frontend/06-me-edit.jpeg" width="160"> | 个人资料 | <img src="docs/screenshots/frontend/07-profile.jpeg" width="160"> |
| 充值 | <img src="docs/screenshots/frontend/09-recharge.jpeg" width="160"> | 提现 | <img src="docs/screenshots/frontend/10-withdraw.jpeg" width="160"> |
| 公告 | <img src="docs/screenshots/frontend/13-notices.jpeg" width="160"> | 联系客服 | <img src="docs/screenshots/frontend/14-support.jpeg" width="160"> |
| 新的朋友 | <img src="docs/screenshots/frontend/16-new-friends.png" width="160"> | 通知设置 | <img src="docs/screenshots/frontend/17-notifications.jpeg" width="160"> |
| 隐私设置 | <img src="docs/screenshots/frontend/18-privacy.jpeg" width="160"> | 找回密码 | <img src="docs/screenshots/frontend/19-forgot-password.png" width="160"> |
| 用户申诉 | <img src="docs/screenshots/frontend/20-appeal.png" width="160"> | 封禁提示 | <img src="docs/screenshots/frontend/21-banned.png" width="160"> |

</details>

### 管理后台

<table>
<tr>
<td><img src="docs/screenshots/backend/01-dashboard.jpeg" width="260"><br><sub>数据总览</sub></td>
<td><img src="docs/screenshots/backend/02-users.jpeg" width="260"><br><sub>用户管理</sub></td>
</tr>
<tr>
<td><img src="docs/screenshots/backend/04-message-audit.jpeg" width="260"><br><sub>消息审计</sub></td>
<td><img src="docs/screenshots/backend/09-wallet-logs.jpeg" width="260"><br><sub>资金流水</sub></td>
</tr>
</table>

<details>
<summary><b>展开全部 21 张后台截图</b></summary>
<br>

| 页面 | 预览 | 页面 | 预览 |
|---|---|---|---|
| 群组管理 | <img src="docs/screenshots/backend/03-groups.jpeg" width="200"> | 动态管理 | <img src="docs/screenshots/backend/05-moments.jpeg" width="200"> |
| 直播管理 | <img src="docs/screenshots/backend/06-live.jpeg" width="200"> | 充值管理 | <img src="docs/screenshots/backend/07-recharge.jpeg" width="200"> |
| 提现审核 | <img src="docs/screenshots/backend/08-withdraw.jpeg" width="200"> | 商品与套餐 | <img src="docs/screenshots/backend/10-products.jpeg" width="200"> |
| 邀请奖励 | <img src="docs/screenshots/backend/11-invite-rewards.jpeg" width="200"> | 公告管理 | <img src="docs/screenshots/backend/12-notices.jpeg" width="200"> |
| 申诉和举报 | <img src="docs/screenshots/backend/13-appeals.jpeg" width="200"> | 操作日志 | <img src="docs/screenshots/backend/14-logs.jpeg" width="200"> |
| 管理员 | <img src="docs/screenshots/backend/15-admins.jpeg" width="200"> | 系统设置 1 | <img src="docs/screenshots/backend/16-settings-1.jpeg" width="200"> |
| 系统设置 2 | <img src="docs/screenshots/backend/17-settings-2.jpeg" width="200"> | 数据维护 | <img src="docs/screenshots/backend/18-maintenance.jpeg" width="200"> |
| 落地页管理 | <img src="docs/screenshots/backend/19-landing-1.jpeg" width="200"> | 落地页管理 2 | <img src="docs/screenshots/backend/20-landing-2.jpeg" width="200"> |
| 落地页管理 3 | <img src="docs/screenshots/backend/21-landing-3.jpeg" width="200"> | | |

</details>

## 🎬 直播功能演示

群直播实测录屏（含开播、观众进入、弹幕、礼物、结束直播）：

▶️ [**docs/demo/im-live-demo.mp4**](docs/demo/im-live-demo.mp4) · 4.1 MB

> 点击前往文件页下载播放（GitHub 的 Markdown 不支持内嵌 `<video>`）。

## 📂 目录结构

```
cc-im/
├── config.php          # 全局配置（数据库 / 站点 / WebRTC / USDT）
├── install.php         # 安装向导 + 种子数据
├── api.php             # 统一 JSON API 入口（action 路由）
├── index.php           # 消息列表 + 聊天
├── moment.php          # 朋友圈
├── wallet.php          # 钱包
├── call.php / live.php # WebRTC 通话 / 直播
├── lib/
│   ├── bootstrap.php   # PDO / 会话 / 鉴权 / 账本 / 上传
│   ├── schema.php      # 建表 DDL（SQLite / MySQL 双兼容）
│   ├── api_core.php    # 账号 / 好友 / 公告 / 邀请
│   ├── api_chat.php    # 会话 / 消息 / 长轮询 / 上传
│   ├── api_group.php   # 群管理
│   ├── api_wallet.php  # 钱包 / 红包 / 转账 / 礼物 / VIP / 靓号
│   ├── api_usdt.php    # USDT 下单 / 链上核对
│   └── api_rtc.php     # 通话 / 直播信令
├── admin/              # 管理后台（19 个页面）
├── assets/             # app.css / app.js / chat.js
├── uploads/            # 用户上传（需可写）
├── data/               # SQLite 与限流文件（需可写）
└── docs/               # 部署文档与截图
```

## 📚 文档

| 文档 | 内容 |
|---|---|
| [docs/部署指南.md](docs/部署指南.md) | 快速开始、Nginx / 宝塔部署、MySQL 切换、USDT 配置、SMTP、邀请奖励、安全建议、FAQ |
| [docs/SPEC.md](docs/SPEC.md) | 数据模型与接口规范 |
| [docs/安全审计报告.md](docs/安全审计报告.md) | 越权 / IDOR / XSS / 注入 / 限流 反向测试记录 |
| [docs/宝塔部署教程.md](docs/宝塔部署教程.md) | 宝塔面板 18 章图文部署流程 |
| [CHANGELOG.md](CHANGELOG.md) | 版本更新日志（v2.7.30 起倒序） |

## 🔐 安全说明

- 上线前请修改：管理员密码、`config.php` 数据库密码、`USDT 收款地址`与汇率。
- 生产环境保持 `'debug' => false`，`uploads/` 禁止执行 PHP，`data/` 与 `sql/` 禁止外网访问。
- WebRTC 需要 **HTTPS**（或 localhost）才能获取麦克风 / 摄像头。
- 已实现：SQL 全参数化、CSRF / 会话校验、上传类型白名单、全站写接口限流、消息与后台操作审计。

## 🤝 参与贡献

欢迎 Issue 与 PR。提交前请说明复现步骤；改动涉及数据库时请同步更新 `lib/schema.php` 与 `sql/schema.mysql.sql`。

## 💖 赞助支持

> **你的每一份赞助，都是这个项目持续更新的动力。**
>
> 这套系统的全部代码都是手写的——没有框架、没有脚手架。如果它帮你省下了几天甚至几周的开发时间，欢迎请作者喝杯咖啡；赞助将全部用于后续功能迭代与服务器成本。

<div align="center">

**USDT 收款地址（TRON · TRC20）**

`THCZ5uKHejaTAqCdJ4gr36cTKbhwE6Hqqa`

<img src="docs/assets/sponsor-usdt.png" width="180" alt="USDT TRC20 赞助二维码">

<sub>扫码或复制地址转账 · 仅支持 <b>TRC20</b> 网络（其他网络会丢币）</sub>
<br>
<sub>链上记录：<a href="https://tronscan.org/#/address/THCZ5uKHejaTAqCdJ4gr36cTKbhwE6Hqqa">tronscan.org ↗</a></sub>

</div>

> 📌 该地址同时是**系统默认的 USDT 收款地址**（写在 `config.php` 的 `usdt.address`）。你自己部署后，请在「后台 → 充值 / USDT」里替换成你的地址。
> ⚠️ 我没有任何其他收款方式，也不会私信索要转账——谨防冒充。

## 📄 License

[MIT](LICENSE) © 2026 GTR6666

> 本项目仅用于技术学习与交流。请勿用于任何违法用途；部署运营产生的合规责任由使用者自行承担。
