# Component / Variants 复用(维度 C)

ID 前缀: `C-`

## 为什么影响 MCP

MCP 把 Figma Component 翻成代码中的可复用组件(React component / Vue SFC 等),Instance 翻成组件调用;非 Component 的"看起来一样的东西"则被翻成一堆重复 JSX。前端拿到后要二次抽象,等于做了两遍。

**注意**:本维度的所有规则**仅标记,不自动修复**。提为 Component、Detach、加 Variant 都涉及设计意图,默认让设计师决定。

## 视觉指纹

定义:`fingerprint = type + "@" + width + "x" + height + "#" + 主色 hex + "|" + 主要文本结构哈希`

- 主色 = 节点 fills[0].color(若有);否则 children 中第一个有 fill 的节点的主色
- 文本结构哈希 = 所有后代 TEXT 节点按位置排序后,各取 `<font-weight>:<font-size>` 拼接的 sha1 前 8 字符;无文本时为 `""`

宽高量化:四舍五入到最近的 4 像素,以容忍微小偏差。

## 规则

### C.duplicate-uncomponentized — 视觉指纹相同但未提为 Component

- **信号**: 同一 fingerprint 的节点出现 ≥ `thresholds.components.duplicateThreshold`(默认 3)次,且每个节点都满足:type 不是 COMPONENT / COMPONENT_SET / INSTANCE,**且** `wasInstance` 不为 true(detached 副本已由 C.detached-instance 专门覆盖,不在此重复噪声)
- **严重度**: 🔴 阻塞
- **可一键修复**: ❌
- **建议**: 提为 Component。推荐名按这些重复节点的共同前缀,或"按用途":
  - 看起来像按钮 → `Buttons/<推断变体>`
  - 看起来像卡片 → `Cards/<推断变体>`
  - 看起来像表单输入 → `Forms/<Field>`
- **finding 的 nodeIds 字段**: 所有命中节点,UI 上一并标记。

### C.detached-instance — Detach 后的 Component 副本

- **信号**: 节点 `wasInstance === true` 且当前 type 不是 INSTANCE(即被 detach 过)
- **严重度**: 🟡 建议
- **可一键修复**: ❌
- **建议**: "若仍属于原组件的合法用法,改回 Instance;若需要不同样式,加 Variant 而非 Detach"

### C.missing-variant — 同 Component 多 Instance 存在共同 override

- **信号**: 同一 componentId 的 Instance 实例数 ≥ 2,且这些 Instance 在**同一字段**(width / height / fills / textContent 之一)上都有 override
- **严重度**: 🟡 建议
- **可一键修复**: ❌
- **建议**: "添加 Variant 维度 `<推断维度名>`(例如不同 width → `size`;不同 fills → `color`)"
- **finding 的 nodeIds 字段**: 所有命中 Instance

### C.component-name-not-grouped — Component 命名不符 `Category/Name` 斜杠分组

- **信号**: 节点 type === COMPONENT 或 COMPONENT_SET,且 name 不含 `/`
- **严重度**: ⚪ 提示
- **可一键修复**: ✅(按所在 Page 名做前缀)
- **修复指令模板**:
  ```
  newName = <pageName> + "/" + currentName
  use_figma: setNodeProp(nodeId, "name", newName)
  ```

## Fixture 心算验证

按 fixture:
- 2:1 / 2:2 / 2:3 同 fingerprint × 3,均为普通 FRAME(`wasInstance` 不为 true) → **C-001** ✅
- 2:4 `wasInstance:true` 当前 FRAME → **C-002**;不再重复进 C-001 (按规则中的 detached 过滤) ✅
- 2:6 / 2:7 同 componentId,都对 width 有 override → **C-003** ✅
- 2:5 是 COMPONENT,name 含 `/`,**不**触发 C.component-name-not-grouped ✅

共 3 条 finding,与 expectedFindings 一致。
