# SsuJo_

> 用 AI、自动化和全栈工程，把真实问题做成可以使用的产品。  
> Building useful products with AI, automation, and full-stack engineering.

[![GitHub stats](https://github-readme-stats.vercel.app/api?username=SsuJojo&show_icons=true&theme=radical&hide_border=true&include_private=false)](https://github.com/SsuJojo)
[![Top languages](https://github-readme-stats.vercel.app/api/top-langs/?username=SsuJojo&layout=compact&theme=radical&hide_border=true&include_private=false)](https://github.com/SsuJojo)
[![Contribution streak](https://github-readme-streak-stats.herokuapp.com/?user=SsuJojo&theme=radical&hide_border=true)](https://github.com/SsuJojo)

我是一名持续做项目的开发者，主要关注：

- AI 产品与面试训练工具
- 桌面 / 移动端自动化
- 前后端一体化的小型产品
- 把个人需求打磨成可复现、可维护的工程

I build practical software around AI products, automation, and full-stack prototypes—from the first working demo to a more reliable product.

---

## 项目宇宙 · Project universe

```mermaid
flowchart LR
    Core((SsuJojo))
    Core --- AI["AI / LLM<br/>AI-Interview · doubaoime-asr · claude-watch"]
    Core --- Auto["Automation<br/>web-inputer · PriceAI-Monitor · voice-to-order"]
    Core --- Web["Web / Full-stack<br/>MirrorSelf · JZHW Canteen · NetMount"]
    Core --- Skill["Agent Skills<br/>everything-skill · xuezhewang-skill · AI-Interview-skill"]
    Core --- Infra["Infra / Proxy<br/>codex-proxy · CloudFlare-ImgBed · vercel-api-proxy"]
    Core --- Play["Cyber toys<br/>Roco Market Watcher · miband4 · baritone"]
```

---

## 最近在折腾 · Recently shipping

<!-- 由 .github/workflows/profile-activity.yml 每日自动更新；也支持在 Actions 页面手动触发。 -->
<!-- START RECENT ACTIVITY PLACEHOLDER -->
<!-- START RECENT ACTIVITY -->
上次更新：2026-12-24 06:27 UTC

| 时间（UTC） | 仓库 | 最新公开提交 |
| --- | --- | --- |
| 2026-12-23T06:19:11Z | [SsuJojo](https://github.com/SsuJojo/SsuJojo) | [chore: refresh profile activity](https://github.com/SsuJojo/SsuJojo/commit/e75f1862b1f944c8d73159393b16e5416758dae3) |
| 2026-12-23T05:17:17Z | [pmf-explorer](https://github.com/SsuJojo/pmf-explorer) | [feat: initial release of pmf-explorer (DiskGenius .pmf parser, extractor, and web previewer)](https://github.com/SsuJojo/pmf-explorer/commit/b6f447db69759c927203a8babd9492e3b437f8b4) |
| 2026-12-22T12:49:54Z | [afterchat-autosync](https://github.com/SsuJojo/afterchat-autosync) | [chore: release 1.25.3](https://github.com/SsuJojo/afterchat-autosync/commit/6ab509b18c6691eccc26997c0afdd034f6223dd3) |
| 2026-12-21T14:53:38Z | [dsh-remote-access](https://github.com/SsuJojo/dsh-remote-access) | [fix: adapt plugin to DSH 0.3 authorization and mobile updates](https://github.com/SsuJojo/dsh-remote-access/commit/b5ccebe9fa97f9d21f82fa3ae4117a17cded19ea) |
| 2026-12-08T05:06:42Z | [1049731887](https://github.com/SsuJojo/1049731887) | [Create CNAME](https://github.com/SsuJojo/1049731887/commit/a8062c9605462a9b43599d0ebb47b042146c23ee) |
<!-- END RECENT ACTIVITY -->
<!-- END RECENT ACTIVITY PLACEHOLDER -->

---

## 精选作品 · Selected work

下面按“产品完整度与代表性”排列。每个项目只保留一个清晰入口，方便快速了解。

### 01 · AI Interview

**AI 面试模拟与训练平台**

把简历解析、岗位匹配、模拟问答、实时语音、评分反馈和历史复盘串成一条完整流程。当前源码仓库为私有仓库，公开入口集中在 Release 仓库与在线 Demo。

- 在线体验：<https://aiiv.zszs.uno>
- 桌面端与版本下载：<https://github.com/SsuJojo/AI-Interview-Release>
- 项目源码：私有仓库（AI-Interview）

---

### 02 · JZHW Canteen

**面向校园场景的点餐 / 餐厅产品**

一个真实运行中的校园产品，重点练习了 Next.js、React、数据流与部署闭环。项目仓库目前为私有仓库。

- 在线入口：<https://jzhw.zszs.uno/canteen>
- 项目源码：私有仓库（JZHW_Canteen）

---

### 03 · web-inputer

**用手机远程控制 Windows 输入**

通过手机浏览器和 WebSocket，把键盘、文本、剪贴板与鼠标事件实时发送到 Windows 主机；包含登录会话、限流、Origin 校验、Cloudflare Tunnel 与 Windows Service 部署方案。

- 仓库：<https://github.com/SsuJojo/web-inputer>
- 关键词：FastAPI · Vue · WebSocket · Windows automation · Cloudflare Tunnel

---

### 04 · Roco Market Watcher

**洛克王国远行商人商品监控**

抓取网页内容、结构化解析、规则匹配，并在命中关键词后触发通知。项目保持小而清晰，适合本地部署和按配置运行。

- 仓库：<https://github.com/SsuJojo/Roco-Market-Watcher>
- 关键词：Python · FastAPI · Requests · LLM structured parsing

---

### 05 · MirrorSelf

**带有情绪表达的投喂 / 餐食分享原型**

一个 Vue + Go 全栈原型，把“输入餐食 → 提交 → 持久化 → 展示 / 通知”做成完整可运行链路。

- 仓库：<https://github.com/SsuJojo/MirrorSelf>
- 关键词：Vue 3 · Go · Fiber · PocketBase · Docker

---

### 06 · everything-skill

**把 Voidtools Everything 变成 Agent 可调用的 Windows Skill**

在不重新实现文件索引的前提下，为 Agent 提供全机文件 / 文件夹搜索、筛选和导出能力，并补充 Windows 环境诊断与可复现验证。

- 仓库：<https://github.com/SsuJojo/everything-skill>
- 关键词：OpenClaw Skill · Everything CLI · PowerShell · Windows

---

## 我在意的工程习惯 · Engineering principles

- 先做出可用闭环，再逐步提高可靠性。
- 用真实数据和真实流程验证功能，不用演示数据掩盖空状态。
- 把配置、错误处理、权限和部署写进项目，而不是只留在脑中。
- 用小步提交、测试和 CI，让每次改动都能被复查。
- 对不再维护的项目明确标注状态，避免误导使用者。

## 技术方向 · Focus

`Python` · `TypeScript` · `Vue` · `React` · `FastAPI` · `Go` · `Docker` · `GitHub Actions` · `LLM applications`

## 项目状态说明 · Project status

公开项目会优先展示可运行 Demo、安装方式和当前状态；部分产品因部署或隐私原因保留为私有仓库。仓库是否公开不代表项目是否完成，具体以各项目 README 和 Release 页面为准。

---

## 联系与支持 · Connect

- GitHub：<https://github.com/SsuJojo>
- 如果某个项目对你有帮助，欢迎在对应仓库提交 Issue / Discussion，或通过下方方式支持独立开发。

<p align="center">
  <img src="./assets/sponsor-code.jpg" alt="SsuJo_ 的赞赏码" width="360">
</p>

<p align="center">
  <sub>感谢阅读。Thanks for stopping by.</sub>
</p>
