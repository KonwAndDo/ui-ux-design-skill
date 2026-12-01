# ui-ux-design-master

一套面向 AI 编程 Agent 的 UI/UX 设计技能：从需求路由、设计系统、视觉与动效打磨，到 RTL 本地化、设计评审与无障碍审计，覆盖从「想出稿」到「交付前自检」的完整链路。

A production-grade UI/UX design skill for AI coding agents — design system architecture, anti-AI-slop polishing, physics-based motion, RTL localization, and structured UX/accessibility auditing.

## 适用场景

- 从零设计网页、产品界面、Dashboard、作品集或组件库
- 改造「一眼 AI 味」的界面：对齐、配色、图标、字体、间距、文案逐层返工
- 建立可复用的设计系统与 W3C DTCG / CSS 自定义属性 Design Token
- 打磨排版、对比度、间距节奏、微文案、RTL 布局与交互动效
- 做结构化 UX 评审、WCAG 2.1 AA / APCA 无障碍检查、代码级 UI 审计

## 工作流

| 阶段 | 内容 |
| --- | --- |
| Step 1 | 按 **Surface Mode**（Persuade / Operate / Read / Experience）、业务领域、三个设计旋钮（Variance / Motion / Density）路由，并先给已有界面定「AI 味」等级 |
| Step 2 | 产出决策就绪的 Brief：核心流程、状态、验收点、4-6 个语义色 Token、字体搭配、ASCII 线框；再做反默认校准 |
| Step 3 | 按严格顺序执行 **9 遍红线**：Spacing → Color → Icons → Copy → Type → Layout → Details → Visuals → Motion |
| Step 4 | 冲突时按 **10 级优先级**裁决（无障碍与触控最高，数据图表最低） |
| Step 5 | 交付前审计：`file:line [P0-P3]` 问题清单、多断点验证、5 视角设计评审 |

## 文件结构

```
.
├── SKILL.md                              # 主技能文件，含 YAML frontmatter
├── references/
│   ├── visual-craft-and-tokens.md        # 间距、色彩、图标、排版、微文案、Design Token
│   ├── motion-and-interactions.md        # 过渡、动画、表单、浮层、交互状态
│   ├── rtl-and-localization.md           # 阿拉伯语 / 波斯语 / 乌尔都语 / 希伯来语 RTL
│   └── critique-and-audit.md             # 设计评审、无障碍检查、交付前审计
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
用这个 skill 重新设计我们的数据看板首页，现在太像模板站了
按 9 遍红线把这个落地页做一遍打磨，不要动品牌色
给这个表单加上 RTL 支持，语言是阿拉伯语
帮我做一次交付前审计，输出 file:line 级别的问题清单
```

## 许可与致谢

本仓库采用 [CC BY 4.0](LICENSE)（Creative Commons Attribution 4.0 International）。

其中「有序红线打磨流程」「三级 AI 味分级」「RTL 工艺原则」改编自 [heydamir/unslop](https://github.com/heydamir/unslop)（作者 Damir Sokolovsky，[@heydamir](https://github.com/heydamir)），同样以 CC BY 4.0 授权。使用时请保留致谢。

## License & Attribution

Licensed under [CC BY 4.0](LICENSE). Portions adapted from
[heydamir/unslop](https://github.com/heydamir/unslop) by Damir Sokolovsky, also under CC BY 4.0.
