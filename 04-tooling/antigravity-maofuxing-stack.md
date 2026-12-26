---
title: Antigravity 与贸福星协同工具链配置指南
updated: 2026-12-26
tags: [tooling, antigravity, maofuxing, codex, impeccable, semrush, ego-browser, mfx-seo-workflow-system]
---

# Antigravity 与贸福星协同工具链配置指南

核心原则：**保持全局极简、全部按需加载、绝不存放明文密码**。

## 一、防卡顿架构原则

- **绝不把贸福星整个本地技能目录挂进全局 `skills.json`**：该目录包含 90+ 个跨领域技能（社媒、企微、视频、数字人等），全量挂全局会拖慢日常对话。
- **绝不改写贸福星公共 Toolkit 目录**：`%MAOFUXING_HOME%` 下的技能、模板和 MCP 保持只读。
- **模型档位按任务切换**：日常微调与问答用轻量/中等档位提速；整站架构、复杂改版或长文档分析再切高推理档位。

## 二、当前已就绪的轻量化能力清单

| 能力 / 工具 | 位置或方式 | 作用 | 日常开销 |
| :--- | :--- | :--- | :--- |
| `mfx-seo-workflow-system`（v2.0.7） | 贸福星官方技能包（`$DSH_HOME/skills-sets/mfx-seo-workflow-system/`，只读） | 从建站扩展至完整 SEO 运营陪跑，含固定 13 项菜单（01 旧站接管至 13 密钥配置），与建站包 `mfx-site-toolkit` 分工协同；详单见 [运营指南](../02-playbooks/mfx-seo-workflow-v207-ops.md) | 按需调用 |
| `impeccable`（v4.10.0） | 按需 Skill（`~/.gemini/config/skills/impeccable/`） | 前端审美审查（`critique`）、62 条反 AI 模板检测（`audit`/`detect`）、精细改版（`bolder`/`layout`/`polish`/`live`） | 极轻（按需触发） |
| `semrush-seo-geo` | 按需 Skill（`~/.gemini/config/skills/semrush-seo-geo/`） | 规范 Semrush 入口访问流程及 Google SEO + GEO 补词与回写标准 | 极轻（按需触发） |
| `windows-computer-use` | 本地插件（默认关闭 `disabled: true`） | 需要查看或操作 Windows 桌面客户端（如贸福星桌面端）时临时打开，用完即关 | 关闭时为 0 |
| `Modern Web Guidance` + `Chrome DevTools` | 官方已装插件 | 现代前端最佳实践、无障碍检查（a11y）与首屏 LCP 性能优化 | 轻 |
| Ego Lite（`ego-browser`） | 全局默认浏览器 | 打开并操作已登录的网页后台（如 `app.maofuxing.cn`）与公开文档，遇到登录/验证码交由人工在浏览器完成 | 按需启动 |

## 三、常用高频口令速查

- **查 SEO 运营下一步 / 接管旧站**：`/mfx-seo-workflow-system`（询问接下来做什么，或直接回复「01 + 客户名或域名」）
- **查页面合不合理**：`用 impeccable 对当前页面做一次 critique 并跑 detect，同时保留贸福星的 media.config.json 和 page:audit 约束`
- **重做平庸区块**：`用 impeccable bolder 重做这个 Hero 板块，严格对齐项目里的 DESIGN.md`
- **补充 SEO + GEO 词库**：`打开 Semrush，按目标市场帮我补充这个行业的 KD%、搜索意图、竞品词缺口和 AI Overview 问答词`
- **提炼新看到的 AI 文章进知识库**：`帮我阅读这个链接，核实一手内容后提炼成 AI 知识卡片放到个人知识库 03-ai-notes/，重点写出怎么用到我的独立站工作里`
