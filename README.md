# ui-ux-design-master

一套面向 AI 编程 Agent 的 UI/UX 设计技能：从设计方向探索、Aesthetic Anchor（美学锚点）、设计系统与 Token，到 9 遍红线打磨、完整交互状态、中英混排排版、CSS/GSAP 分层动效、真实截图审计，覆盖从「想出稿」到「交付前自检」的完整链路。

A production-grade UI/UX design skill for AI coding agents — design direction exploration, aesthetic anchors, design systems, anti-AI-slop polishing, CJK/Latin typography, tiered CSS/GSAP motion engineering, full UI state coverage, and screenshot-backed auditing.

## 适用场景

- 从零设计网页、产品界面、Dashboard、作品集或组件库
- 出稿前对比 3 个真正不同的视觉方向，再定方向（任意两个方向在版式/字体/色彩/主视觉上最多共享 1 个特征）
- 改造「一眼 AI 味」的界面：对齐、配色、图标、字体、间距、文案逐层返工
- 建立可复用的设计系统与三档 W3C DTCG (2025.10) Design Token
- 打磨排版（含中英混排 CJK）、对比度、间距节奏、微文案、完整交互状态与动效（简单交互纯 CSS，时间线/滚动动画用 GSAP）
- 安全改造已有产品：不破坏业务逻辑与既有状态接线
- 做结构化 UX 评审、真实截图验证、WCAG 2.1 AA / APCA 无障碍检查、代码级 UI 审计

## 工作流

| 阶段 | 内容 |
| --- | --- |
| Step 1 | 预检现有仓库（框架、字体、Token、`PRODUCT.md`/`DESIGN.md`），按 **Surface Mode**（Persuade / Operate / Read / Experience）、业务领域、三个设计旋钮（Variance / Motion / Density）路由，先给已有界面定「AI 味」等级；并做素材预检，**绝不编造**客户评价、营收数字或 logo |
| Step 2 | 定 North Star 与 **Aesthetic Anchor** 锁住配色/字体/质感/边框语言；需要探索时做 **3 方向并排对比**；产出决策就绪 Brief（核心流程、6 种 UI 状态、验收点、4-6 个语义色 Token、线框），再做反默认校准 |
| Step 3 | 按严格顺序执行 **9 遍红线**：Spacing → Color → Icons → Copy → Type → Layout → Details → Visuals → Motion & States（首屏 Hero 先做先验） |
| Step 4 | 冲突时按 **10 级优先级**裁决（无障碍与触控最高，数据图表最低），并用 **三档发布闸门**（Floor / Reflex / Finish）过稿 |
| Step 5 | 交付前闭环：真实截图验证（1440/1024/390/320）、冷眼独立复审 5 视角、**减法治**（删掉每个不帮用户理解/决策/完成的元素）、`file:line [P0-P3]` 问题清单 |

## 动效引擎分工

v3 起不再「一刀切」用某个动效方案，而是按复杂度路由：

| 场景 | 引擎 |
| --- | --- |
| `:hover` / `:active` / `:focus-visible` 双态反馈、轻量开关与淡入、简单 loading、Operate/Read 页面常规状态切换 | 纯 CSS |
| 多元素时间线（`gsap.timeline()`）、首屏编排入场与 stagger、滚动进度与 pin（`ScrollTrigger`）、布局无缝变形（`Flip`）、文字揭示（`SplitText`）、SVG 描边与形变（`DrawSVG`/`MorphSVG`）、拖拽与惯性（`Draggable`/`Inertia`）——尤其 Persuade / Experience 场景 | GSAP |

GSAP 四条硬性护栏：

1. **降级动效**：所有 GSAP 动画包在 `gsap.matchMedia()` 里判断 `(prefers-reduced-motion: reduce)`——CSS 媒体查询管不住 GSAP 的内联样式写入
2. **生命周期清理**：React 用 `@gsap/react` 的 `useGSAP()`；Vue/Svelte/原生 SPA 用 `gsap.context()` 并把 `ScrollTrigger` 一起包住，卸载时 `ctx.revert()`，避免内存泄漏与 StrictMode 二次触发
3. **不与 CSS 过渡冲突**：GSAP 动画的元素上不能残留 CSS `transition`（含 Tailwind 的 `transition-*`），否则逐帧写入会被过渡拦截，造成严重卡顿
4. **只动 GPU 友好属性**：`x` / `y` / `scale` / `rotation` / `opacity` / `clipPath`；入场默认 `power3.out` 或 `expo.out`（退场比入场快）；动态布局或字体加载后调 `ScrollTrigger.refresh()`

## 文件结构

```
.
├── SKILL.md                              # 主技能文件，含 YAML frontmatter
├── references/
│   ├── direction-and-systems.md          # North Star、Aesthetic Anchor、3 方向对比、精度设计动词、旧项目安全改造、多页系统治理
│   ├── visual-craft-and-tokens.md        # 4px 网格、OKLCH 色彩、图标与真实素材、排版与 CJK 混排、三档 DTCG Token、微文案
│   ├── motion-and-interactions.md        # CSS/GSAP 引擎路由与四条护栏、频率驱动动效矩阵、物理曲线、微交互、手势、完整 UI 状态机
│   └── critique-and-audit.md             # 三档发布闸门、真实截图与冷眼复审、5 视角评审、WCAG/POUR 与 APCA 审计
├── LICENSE
└── README.md
```

`SKILL.md` 只在需要时按阶段加载对应参考文件，避免一次性塞满上下文。

## 安装

把本仓库克隆到你的 Agent 的 skills 目录下，**目录名保持 `ui-ux-design-master`**（与 `SKILL.md` 中 `name` 字段一致）：

```bash
# 以 Claude Code 为例
git clone https://github.com/KonwAndDo/ui-ux-design-skill.git \
  ~/.claude/skills/ui-ux-design-master
```

DSH 等其他 harness 同理：放入其配置的 skill 目录即可被识别和调用。

## 使用示例

```
用这个 skill 给我出 3 个方向对比，我选一个再落地
重做我们的数据看板首页，现在太像模板站了
按 9 遍红线把这个落地页打磨一遍，不要动品牌色
中英文混排这段排版很糊，帮我把 CJK 字重、行高、字距调好
把这几个页面的空状态、加载、报错、撤销、危险操作状态补全
首屏入场用 GSAP 时间线编排一下，记得做 reduced-motion 和卸载清理
帮我做一次交付前审计，输出 file:line 级别的问题清单
```

## 版本更新

- **v3**：加入 CSS / GSAP 分层动效引擎——`motion-and-interactions.md` 新增「执行引擎路由」章节与四条 GSAP 硬性护栏（`matchMedia` 降级、`useGSAP`/`gsap.context` 清理、禁止 CSS 过渡冲突、GPU 属性与统一缓动），`SKILL.md` 的动效优先级条目与 `critique-and-audit.md` 的检查清单同步更新；`direction-and-systems.md`、`visual-craft-and-tokens.md` 无改动。
- **v2**：新增设计方向探索（3 方向对比 / Aesthetic Anchor）、CJK 中英混排排版、6 种完整 UI 状态、真实截图与冷眼复审、减法治、三档发布闸门、旧项目安全改造；新增 `references/direction-and-systems.md`。移除 RTL 本地化章节（v1 的 `rtl-and-localization.md` 已不在本版本，可从 git 历史 `13ca9d6` 取回）。

## 许可与致谢

本仓库采用 [CC BY 4.0](LICENSE)（Creative Commons Attribution 4.0 International）。

「有序红线打磨流程」「三级 AI 味分级」改编自 [heydamir/unslop](https://github.com/heydamir/unslop)（作者 Damir Sokolovsky，[@heydamir](https://github.com/heydamir)），以 CC BY 4.0 授权。

工作流与工程模式另受以下项目启发：[oil-oil/oil-ui](https://github.com/oil-oil/oil-ui)、[pbakaus/impeccable](https://github.com/pbakaus/impeccable)、[Nutlope/hallmark](https://github.com/nutlope/hallmark)、[vercel-labs/agent-skills](https://github.com/vercel-labs/agent-skills)、[Junaid-PK/frontend-design-skill](https://github.com/junaid-pk/frontend-design-skill)、[Ilm-Alan/frontend-design](https://github.com/Ilm-Alan/frontend-design)。

## License & Attribution

Licensed under [CC BY 4.0](LICENSE). Portions adapted from
[heydamir/unslop](https://github.com/heydamir/unslop) by Damir Sokolovsky (CC BY 4.0), with workflow patterns
inspired by the projects credited above.
