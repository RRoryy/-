---
title: 外贸独立站 0→1 交付与视觉精修 SOP
updated: 2026-12-17
tags: [sop, astro, maofuxing, seo, geo, design]
---

# 外贸独立站 0→1 交付与视觉精修 SOP

目标：把「贸福星 Astro 建站体系 + Semrush 关键词补强 + Refero DESIGN.md + Impeccable 审美审查」串成一条高效交付流水线，彻底解决通用占位模板和逐页返工问题。

## 一、全链路分工与接力节奏

| 阶段 | 核心任务 | 推荐执行端 | 关键检查点 |
| :--- | :--- | :--- | :--- |
| 阶段 1 + S0 | 收集客户资料、建站骨架初始化、确认业务模式与 `api_key` | 贸福星客户端向导（最省心）或 Antigravity | 确认是否超过 100 产品 / 5 语种边界；`planning/site.config.json` 必须保留在 Git 中（不可写入 `.gitignore`） |
| S1 – S2 | 输出企业知识库 `knowledge-base.md` 与产品体系 `products.md` | 贸福星客户端或 Antigravity | 所有规格、认证、案例必须溯源真实资料，禁止编造 |
| S2.5 | Google Suggest 扩词 + Keyword Planner 真实搜索量调研 | 贸福星客户端（依赖 `mfx-apis` MCP） | 产出 `planning/keyword-research.md`，每条结论带来源列 |
| S2.5+ 增强 | 用 Semrush 按最新 Google SEO & GEO 补强词库 | Antigravity（内置 `semrush-seo-geo` 技能） | 补 KD%、Search Intent、竞品 Keyword Gap、AI Overview 与问答/对比词；回写标注来源 `Semrush`，严守防蚕食边界 |
| S3 – S4 | 规划导航结构 `nav-structure.md` 与主题集群注册 `topics_registry` | Antigravity 或贸福星客户端 | 关键词与导航分步确认，主题词域互不重叠 |
| 阶段 3 + S6 + 阶段 5 | 首页可见框架 + 视觉定调 + `theme.tokens.json` + `build-tokens` | Antigravity 主场 | **前置注入 `styles.refero.design` 的 `DESIGN.md`**，同步转译到 `planning/theme.tokens.json` 与 `planning/design.md`，杜绝先出占位模板再补丁 |
| 阶段 6（PDP） | 批量生成产品详情页（静态生成 `.astro` 或 SSR 调 MCP 入库） | 静态用 Antigravity；SSR 回贸福星客户端 | 静态站 URL 严格用 `detail_url`；SSR 站禁手写静态单品目录 |
| 阶段 7 – 8 | 主题页、博客与独立页生成 + 逐页视觉重构与精修 | Antigravity 主场 | 逐页差异化版式，不重复居中三栏占位模板；遵守贸福星工程红线 |
| 阶段 9 – 10 | `npm run build && npm run page:audit` + `seo-auditor` 终审 | Antigravity / 贸福星客户端 | `page:audit` 0 error，多端视觉截图验收无错位 |

## 二、打破通用占位模板的视觉精修闭环

1. **先立视觉方向，再写页面代码**
   - 从 `https://styles.refero.design/` 挑选契合客户行业调性的 `DESIGN.md`。
   - 先把其中的色板、字体层级、间距、圆角、阴影与禁忌清单同步进 `planning/theme.tokens.json` 和 `planning/design.md`，再让页面按新体系生成。
2. **对标拆解（不再手工去外部画长图搬运）**
   - 直接发 1–2 个对标同行页面链接，用浏览器打开拆解每个 Section 的版式节奏（非对称分栏、Bento Grid、规格对比表、工厂信任背书墙等），保证首页、产品页、方案页、关于页结构各不相同。
3. **用 `impeccable` 逐块精修与验收**
   - 盯住单个板块改，比笼统改整页效果好得多：
     - 挑刺：`用 impeccable 对首页做一次 critique`
     - 体检：`用 impeccable 对当前页面做 audit 并跑 detect`
     - 升级：`用 impeccable bolder / layout / typeset / polish`
     - 实时变体：`用 impeccable live`（原生支持 Astro）
4. **必须守住的贸福星工程红线**
   - 纯原生 HTML + Tailwind + `<script is:inline>`，禁止引入 React/Vue islands。
   - 颜色和字体走 `theme.tokens.json` 变量，不硬编码。
   - 图片统一走 `planning/media.config.json` 短引用（新图通过贸福星 MCP 上传 CDN）。
   - 严禁把 `SSR`、`Hub`、`Pillar`、`Cluster` 等内部 SEO 工程术语写进对外可见文案。
   - 每次大改后在桌面端（1440px）与移动端（390px）实看截图，并确保 `page:audit` 通过。
