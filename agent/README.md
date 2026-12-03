# IM_prompt — 功能讲解 HTML 执行者

本目录的 `IM_prompt.md` 是一份 Skill 式 Agent 提示词：读取已确认的 PRD 与真实原型材料，装配为单文件功能讲解 HTML。

- 形态：YAML frontmatter + 执行规则 + 工作流程 + 自检清单
- 当前版本：2.0.0
- 配套模板：[`../templates/review-template.html`](../templates/review-template.html)
- 角色定位：执行者，不是设计者
- 主要能力：页面功能点截图、七组导航、九章正文、点级版本、连线定位、单文件离线交付

## 职责边界

| 执行 | 不执行 |
|---|---|
| 读取 PRD 原文和原型材料 | 编写、补充或改写需求 |
| 将功能点与截图区域稳定映射 | 用重绘或仿真 DOM 冒充截图 |
| 按原文装配九章和编号关系 | 自拟验收、风险或接口约束 |
| 保留点级历史和真实差异 | 为没有留存的内容伪造历史 |
| 完成浏览器和断线资源验证 | 将原型模拟称为真实系统验证 |

## Skill 接线

| Skill | 用途 | 入口 |
|---|---|---|
| `modao-prototype` | 读页面、读画布、导出截图 | [`../skills/modao-prototype/SKILL.md`](../skills/modao-prototype/SKILL.md) |
| `yuque-docs` | 读语雀 PRD 原文 | [`../skills/yuque-docs/SKILL.md`](../skills/yuque-docs/SKILL.md) |
| `read-web` | 普通网页 PRD 兜底 | [`../skills/read-web/SKILL.md`](../skills/read-web/SKILL.md) |
素材读取类 Skill 仅使用只读能力。具体命令、参数和异常处理以对应
`SKILL.md` 为准。

## 新版模板约定

模板保留一套固定交互引擎，业务内容通过 `DATA` 替换：

- `DATA.pages`：页面键、标题、截图说明和图片引用。
- `DATA.points`：稳定功能点 ID、页面、规则、验收、风险、版本与图内坐标。
- `DATA.images`：原始材料和页面截图的 data URL。
- `DATA.riskNames`：风险编号与名称。
- `DATA.chapters`：固定九章的 HTML 内容。
- `readingMap`：七组导航与九章正文的映射。

导航固定为七组：

1. 需求概览
2. 本次变更
3. 页面与功能点
4. 规则与边界
5. 风险评估
6. 验收标准
7. 实施与测试交接

模板不要求修改 `<style>`、截图展示引擎、连线算法或完整正文弹层。业务内容不完整时使用明确的“PRD 未提供”或“缺图”说明，不补造。

## 使用方式

1. 将 [`IM_prompt.md`](IM_prompt.md) 整段作为系统提示词或首轮指令。
2. 同时提供或挂载对应的 Skill 目录。
3. 提供项目路径、页面清单、墨刀来源和 PRD 来源。
4. 由 Agent 按 Step 1—6 完成读取、截图、点卡、九章装配和验证。
5. 接收完整单文件 HTML 及覆盖缺口、验证边界说明。

## 文件结构

```text
agent/
├─ README.md      本文件：版本、使用方式和维护约定
├─ IM_prompt.md   Skill 式执行者提示词（现行版）
└─ _backup/       历史提示词快照，只读备查
```

## 维护约定

- 模板结构或交互发生变化时，同步更新 `IM_prompt.md` 的模板约定和检查清单。
- 模板只保留空壳和结构示例，不沉淀具体产品业务。
- 历史版本保存在 `_backup/`，当前版本变更需记录在根 README 版本表。
- 提示词与模板不得引入外部依赖，不得要求保存或展示访问令牌。
