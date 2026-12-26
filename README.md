---
title: 个人外贸出海与 AI 实战知识库
updated: 2026-12-26
tags: [index, maofuxing, ai, seo, geo]
---

# 个人外贸出海与 AI 实战知识库

这是一个面向外贸独立站交付、社媒与投流衔接、SEO/GEO 持续运营以及 AI 前沿实战技巧的个人知识库。设计原则是：**目录浅、好查找、防吃灰、支持人机共用**（你自己在 GitHub 或 Obsidian 上好读，AI 助手也能直接读取帮你干活）。

## 目录导航

| 目录 | 定位 | 核心文件 |
| :--- | :--- | :--- |
| `00-inbox/` | 临时收集箱：刷到好链接、灵感先丢这里 | [收集箱使用规则](00-inbox/README.md) |
| `01-business/` | 贸福星最新方案、报价边界与客户话术 | [服务方案与报价](01-business/services-and-pricing.md) · [客户高频问答话术](01-business/client-faq-scripts.md) |
| `02-playbooks/` | 从 0 到 1 建站、审计改稿与长期运营标准流程 | [独立站建站与精修 SOP](02-playbooks/site-build-and-design-sop.md) · [SEO/GEO 深度审查与去 AI 味三段式提示词库](02-playbooks/seo-geo-audit-and-rewrite-prompts.md) · [社媒、投流与 SEO/GEO 运营 SOP](02-playbooks/social-ads-and-seo-geo-ops.md) · [贸福星 SEO 工作流系统 v2.0.7 运营指南](02-playbooks/mfx-seo-workflow-v207-ops.md) |
| `03-ai-notes/` | AI 模型、提示词与前沿技巧卡片库 | [AI 知识库索引](03-ai-notes/README.md) · [GPT-6.3 Astra 官方指南与提示词精华](03-ai-notes/gpt-6.3-astra-guide.md) |
| `04-tooling/` | 我的 AI 工具链与本地防卡顿配置 | [Antigravity 与贸福星协同指南](04-tooling/antigravity-maofuxing-stack.md) |
| `_templates/` | 新增笔记的一键复用模板 | [AI 知识卡片模板](_templates/ai-note-template.md) |

## 日常 10 秒维护法（零门槛）

1. **刷到好文章、文档或视频链接**：直接把链接发给 Antigravity，说一句「帮我提炼这篇内容放进知识库的 `03-ai-notes/`，并结合我的独立站工作写行动点」。
2. **业务报价或话术有更新**：直接改 `01-business/` 下对应文件，保持“单一事实来源”，避免旧版和新版混用。
3. **每次改完同步到 GitHub**：在本地目录执行三行命令即可备份上云：

```powershell
git add -A
git commit -m "docs: update notes"
git push
```

## 安全底线

- 建议把 GitHub 仓库设为 **Private（私有）**。
- 严禁把网站账号密码、API Key、银行收款账号、客户私密资料与聊天截图提交到仓库。
