# 命名与图层结构(维度 A)

ID 前缀: `A-`

## 为什么这维度影响 MCP

Figma MCP 用节点名作为生成代码时的 className / 组件名 / 注释来源。当节点名是 `Frame 47` / `Rectangle 12` 这类默认值时,MCP 会:
- 生成 `<div className="frame-47">` 等无语义 wrapper
- 在多个同名节点间产生混淆,折叠出错的结构
- 失去给前端开发的"意图线索"

嵌套过深、空 Group、单子节点冗余 Group 同样会让 MCP 在 DOM 树中插入无意义层级。

## 规则

### A.default-name — 节点名是 Figma 默认值

- **信号**: 节点名匹配正则 `thresholds.naming.defaultNamePattern`(默认 `^(Frame|Group|Rectangle|Ellipse|Vector|Component|Instance)\s*\d*$`)
- **严重度**: 🔴 阻塞
- **可一键修复**: ✅
- **重命名启发式**(按优先级):
  1. 容器恰含 1 个 TEXT 子节点 → 取该文本前 24 字符做 kebab-case
  2. 容器只含 1 个 VECTOR 子节点 → `icon-<父节点 slug>`
  3. 容器只含 1 个子节点(非上两类) → `<子节点 name>-wrap`
  4. 多 TEXT + 至少 1 个 VECTOR/IMAGE → `card`
  5. 多个相同类型子节点(>2)→ `list-item-<父节点 slug>` 或 `row`
  6. 全部失败 → `needs-name-<原节点序号>`,降级为 🟡 建议,提示人工命名
- **修复指令模板**:
  ```
  use_figma: setNodeProp(nodeId, "name", <推断名>)
  ```
- **不该修复的反例**: 名字虽含数字但已有语义(`grid-12-col`、`top-3-features`)— 正则不命中,不报。

### A.max-depth — 嵌套过深

- **信号**: 从 scope 根到当前节点的 ancestor 链长度 > `thresholds.naming.maxDepth`(默认 6,算所有节点类型)
- **严重度**: 🟡 建议
- **可一键修复**: ❌(结构性改动,只标位置)
- **建议文案**: "考虑提取中间层为子 Component,或合并 1 子节点的 wrapper"

### A.empty-frame — 空 Frame / Group

- **信号**: Frame/Group 的 children 为空,或所有 children `visible:false`
- **严重度**: 🟡 建议
- **可一键修复**: ✅(删除)
- **修复指令模板**:
  ```
  use_figma: deleteNode(nodeId)
  ```
- **不该修复的反例**: 节点有 `pluginData` 或 `boundVariables`(可能是设计师占位 slot)— 跳过,标为 ⚪ 提示。

### A.redundant-single-child-group — 仅 1 个子节点的冗余 Group

- **信号**: GROUP 类型节点(非 FRAME)只有 1 个子节点。任意 1 个即报 ⚪。
- **阈值的作用**: `thresholds.naming.redundantGroupThreshold`(默认 3)用于**严重度升级** —— scope 内此类 GROUP 总数 ≥ 该值时,整批从 ⚪ 提示升级为 🟡 建议(成片冗余更值得关注)。
- **严重度**: ⚪ 提示(单个) / 🟡 建议(成片)
- **可一键修复**: ✅(把子节点提到父级,删 Group。Figma API:`unwrap`)
- **修复指令模板**:
  ```
  use_figma: unwrapGroup(nodeId)  # 将其唯一 child reparent 到 group.parent,然后删 group
  ```
- **不该修复的反例**: FRAME 类型不算(FRAME 可承载 Auto Layout / 圆角 / 填充,本身有意义)。

### A.locked-or-hidden-in-deliverable — 锁定 / 隐藏图层混入

- **信号**: scope 内节点 `locked:true` 或 `visible:false`(整体节点而非其内部某 child)
- **严重度**: ⚪ 提示
- **可一键修复**: ✅(`locked` → 解锁;`visible:false` 保留但加前缀 `_hidden-` 让前端能识别)
- **修复指令模板**:
  ```
  if locked: use_figma: setNodeProp(nodeId, "locked", false)
  if hidden: use_figma: setNodeProp(nodeId, "name", "_hidden-" + name)
  ```

## Fixture 心算验证

读 `assets/fixtures/naming-and-structure.json`,对照上面规则逐节点心算 → 应得到 `expectedFindings` 列出的 6 条。若有出入,先改规则文案或阈值,再改 fixture。
