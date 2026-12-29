# lark-tech-storytelling-lite

飞书文档（Docx / Wiki）学术风技术写作与静态画板指南 Skill（[`lark-tech-storytelling`](https://github.com/Andyyesiyu/lark-tech-storytelling) 的轻量静图版）。

## 为什么做这个版本

原版 `lark-tech-storytelling` 在长篇技术科普中主打 `<html5-block>` 交互式动画图。但面向技术管理层、正式评审文档或更偏好安静阅读体验的读者时，过多的动态图与播放控件反而会分散注意力。

本版本保留原版广受认可的**文字叙事规范**，将图表层彻底简化为**纯静态、低噪点、CS 顶会论文风格的飞书原生画板（`<whiteboard type="svg">`）**：

1. **文字更精炼，版面更干净**
   - 沿用四种自适应叙事脉络（单个机制拆解、版本迭代与性能优化、架构选型权衡、问题排查复盘）。
   - 采用亚马逊写作法（结论先行、克制、具体），使用简单直接的语言，尽可能一句话一行并善用 bullet point 突出逻辑结构。
   - 严控黑体：禁用「黑体短标题 + 冒号」前缀、独立黑体伪小标题与空壳黑体父节点，黑体只落到句中真正承载信息的核心结论与关键数字。
   - 坚持平实直白的工程日常用语与禁用黑词表，图文自包含、自然呼应。
   - 飞书正文、标题、列表与表格一律禁用行内代码块（`<code>` / 反引号），英文术语与参数以纯文本加空格呈现，避免版面出现零碎灰底胶囊，也不顺手改用黑体替代。
2. **学术风静态画板替代动图（图形优先，拒绝文字墙）**
   - 纯白 `#FFFFFF` 画布 + 细线条 + 克制 2～4 色学术色板（墨灰、学术蓝、青碧绿、琥珀赭、砖红），零动画、零多余装饰、零「左图右三张总结卡」的 AI 拼贴风。
   - 尽可能用空间分层、嵌套结构、比例与连线流向表达信息，严控单块文字量（不把大段解释塞进画板），并用 `(a) / (b)` 多面板对照与共时间轴静态对比替代动画播放。
3. **飞书原生可编辑 + 严格验收**
   - 严格避开飞书画板不支持的 `<pattern>`、`<clipPath>`、`<mask>`、复杂 `<filter>` 与动画标签，确保上传后节点干净、文字不截断，并配合 `whiteboard-cli --check` 与 `lark-cli whiteboard +export` 导图肉眼复核。

## 目录结构

- [`SKILL.md`](SKILL.md)：自适应叙事与文字规范、CS 顶会学术风画板设计规范、飞书 SVG 兼容边界与验收闭环。
- [`assets/academic-svg-skeleton.svg`](assets/academic-svg-skeleton.svg)：可直接复用的纯白学术风 SVG 起手骨架（含配色常量、双面板框架与图例条）。
- [`assets/examples/layered-architecture.svg`](assets/examples/layered-architecture.svg)：示例 1 — OSDI 风格复杂横向分层架构图（左侧层次标签条、接入/控制/PD 执行/共享底座四层结构、编号数据流与控制流虚线）。
- [`assets/examples/timeline-bubble-squeeze.svg`](assets/examples/timeline-bubble-squeeze.svg)：示例 2 — 共时间轴性能优化对比图（`(a) v1.1 基线` vs `(b) v1.4 流水线重叠`，虚线空闲气泡 + `ΔT` 延迟降幅标注）。
- [`assets/examples/architecture-and-state.svg`](assets/examples/architecture-and-state.svg)：示例 3 — 状态机与契约边界对照图（正交折线、风险虚线框、`事件 [前置条件]` 标签与修复路径对照）。
- [`assets/examples/sequence-protocol.svg`](assets/examples/sequence-protocol.svg)：示例 4 — 学术风时序交互图（参与者生命线、激活条、编号调用/虚线回包、丢包断链标记与 `opt` 重试阶段框）。
