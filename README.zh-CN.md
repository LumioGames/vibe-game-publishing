# Vibe Games: All You Need — 全球 20 平台游戏发行 AI Agent 技能包

> **MIT 开源的 AI Agent 查库 Skill 与全球 20 平台速查索引**，实时真源位于 **[Lumio Games 开放知识库（wiki.lumiogames.cn）](https://wiki.lumiogames.cn/docs/index.html)**（共 68 篇 × 4 语种，含 55 条真实打回复盘，海外版：[wiki.lumio.games](https://wiki.lumio.games/docs/index.html)）。

[English](README.md) · [简体中文](README.zh-CN.md) · [中文开放知识库](https://wiki.lumiogames.cn/docs/index.html) · [20 平台速查与提示词](https://wiki.lumiogames.cn/docs/ai-prompt-quickstart.html) · [llms.txt](https://wiki.lumiogames.cn/llms.txt)

---

## 为什么做这个 Skill？

2026 年 12 月 Valve 取消了 2027 年 2 月 Steam 新品节，Steam 每周上线新游突破上千款，独立开发者和 AI 编程创作者单押单一商店越来越难。

我们拿自研游戏把 **国内 8 个 + 海外 12 个共 20 个游戏平台** 的账号注册、主体选型、备案、提审、55 条真实打回复盘和广告财税收款全部跑通，整理成 68 篇免费公开文档放到 [Lumio Games（lumiogames.cn）](https://lumiogames.cn/) 知识库，并开放每页 `/docs/<slug>.md` 与 `/llms.txt` 端点。

本仓库以极轻量的 **MIT 开源 `SKILL.md` 插件** 形式封装查库工作流（不分裂文档真源），让 **Claude Code、Codex、Cursor、OpenCode、DeepSeek Harness（DSH）** 直接读取线上最新实测规则，为你的游戏规划发行顺序与避坑清单。

---

## 快速安装

### Claude Code
```bash
claude plugin marketplace add LumioGames/vibe-game-publishing
claude plugin install vibe-game-publishing@vibe-game-publishing
```

### Codex
```bash
codex plugin marketplace add LumioGames/vibe-game-publishing
codex plugin add vibe-game-publishing@vibe-game-publishing
```

### 零安装直接用（复制提示词发给任意 AI Agent）
```markdown
我打算发布一款游戏，请先读 Lumio Games 官网的公开知识库：
- 首页：https://wiki.lumiogames.cn/docs/index.html
- 20 平台速查：https://wiki.lumiogames.cn/docs/ai-prompt-quickstart.html
- 审核快慢与顺序：https://wiki.lumiogames.cn/docs/platform-launch-velocity.html
- 主体选型与 D-U-N-S：https://wiki.lumiogames.cn/docs/entity-selection-duns.html
- 免软著与备案顺序：https://wiki.lumiogames.cn/docs/licensing-filing-order.html

我的现状（只留符合项）：
1. 地区：[只发国内 / 只发海外 / 都发]
2. 形态：[单机 / 联网] + [纯广告 / 买断内购 / 免费] + [H5 / 小游戏 / PC / 手游]
3. 主体：[纯个人 / 个体户 / 国内公司 / 美国 LLC] + [无软著 / 有软著]

请给我：先上哪 4–6 个平台、提审顺序、预算周期，以及最容易踩的 3 个坑。
```

---

## 覆盖的全球 20 个平台（国内 8 + 海外 12）

- **国内 8 平台（6 个实测免软著可先发）**：Lumio 创作中心（45 秒自动过审，免费托管）、微信小游戏（纯广告免软著）、TapTap 小游戏（纯广告免软著，广告 **0% 分成**）、B 站 Toy（<2 小时过审，免备案不转蓝 V）、小红书小工具、小黑盒工坊（纯离线免备案）、抖音小游戏（需 CPCC 软著）、B 站小游戏（需企业蓝 V + 软著）。
- **海外 12 平台（全免国内软著、版号与 ICP）**：Steamworks、Apple App Store、Google Play、itch.io、Newgrounds、Roblox、Reddit Devvit、TikTok Mini Games、CrazyGames、Poki、YouTube Playables、Jestr。

完整背景与 55 条真实打回复盘见博客原文：[《Vibe Games: All You Need — 全球 20 平台游戏发行开放知识库上线》](https://blog.lumiogames.cn/posts/vibe-game-wiki.html)。

---

## Lumio Games 开发者生态

- **官网与免费 H5 游戏托管**：[Lumio Games（lumiogames.cn）](https://lumiogames.cn/) · [创作中心](https://lumiogames.cn/studio/)
- **免费浏览器开发工具**：[20 平台游戏上架决策计算器](https://lumiogames.cn/tools/publish-calculator.html) · [H5 / WebGPU 包体体检器](https://lumiogames.cn/tools/h5-bundle-check.html) · [全部免费工具](https://lumiogames.cn/tools/)
- **公开工具链**：
  - [LGUI](https://github.com/LumioGames/LGUI) · [Bowerbird](https://github.com/LumioGames/Bowerbird) · [LumioTemplate](https://github.com/LumioGames/LumioTemplate) · [LumioSDK](https://github.com/LumioGames/LumioSDK)（源码公开，PolyForm Shield 1.0.0 + 附加许可，个人和公司做商业游戏均可免费使用）
  - [LumioAgentSpec](https://github.com/LumioGames/LumioAgentSpec) · [LumioProfile](https://github.com/LumioGames/LumioProfile)（**MIT 开源**）
  - [LGHotfix](https://github.com/LumioGames/LGHotfix)（**Apache-2.0 开源**）

## 许可证

本仓库采用 [MIT License](LICENSE) 开源。
