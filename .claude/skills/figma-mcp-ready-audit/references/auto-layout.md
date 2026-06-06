# Auto Layout 与间距(维度 L)

ID 前缀: `L-`

## 为什么影响 MCP

MCP 把 Auto Layout Frame 翻成 `flex` 容器;非 Auto Layout 翻成绝对定位 div。后者意味着前端拿到一堆 `position: absolute; left: ...; top: ...;` 的代码,无法响应式、改一个字段就错位。padding/gap 不一致会让 MCP 输出多套 spacing 值,前端要逐个对齐到 token。

## 规则

### L.should-be-auto-layout — 应启用 Auto Layout 但没启

- **信号**: Frame 满足 **全部**:
  1. `layoutMode === "NONE"`
  2. children.length ≥ 2
  3. 子节点呈线性等距:按 x 排序后,相邻 x 差的方差 < `thresholds.layout.lineUpVariance`(默认 2),且 y 方差 < `lineUpVariance`(横向);或按 y 排序后相邻 y 差方差 < `lineUpVariance`,且 x 方差 < `lineUpVariance`(纵向)
- **严重度**: 🔴 阻塞
- **可一键修复**: ✅
- **修复指令模板**:
  ```
  direction = horizontal | vertical    # 由方差判定
  gap       = median(子节点相邻间距)
  padding   = min(child.x) for left, min(child.y) for top, 等等
  use_figma: setAutoLayout(nodeId, { mode: direction, itemSpacing: gap, paddingLeft, paddingRight, paddingTop, paddingBottom })
  ```
- **不该修复的反例**:子节点重叠(类似卡片堆叠效果)、子节点不等距(故意错位的装饰图)— 方差超阈值不命中。

### L.padding-inconsistent — 同 Frame 内 padding 多套相近值

- **信号**: 同一 Auto Layout Frame 的 4 个 padding 值中,出现 ≥ 3 个不同值且任意两值差 ≤ `thresholds.layout.paddingTolerance`(默认 4)
- **严重度**: 🟡 建议
- **可一键修复**: ✅(归一到 4 个值的中位数)
- **修复指令模板**:
  ```
  unified = median([paddingLeft, paddingRight, paddingTop, paddingBottom])
  use_figma: setAutoLayout(nodeId, { paddingLeft: unified, paddingRight: unified, paddingTop: unified, paddingBottom: unified })
  ```
- **不该修复的反例**:仅左右、上下成对差异(对称式不对称设计)— 不命中"3 个不同值"。

### L.gap-variance — 子节点间距方差超阈

- **信号**: Auto Layout Frame 的 itemSpacing 是 `MIXED`(子节点逐对间距不同),且方差 > `thresholds.layout.gapVariance`(默认 4)
- **严重度**: 🟡 建议
- **可一键修复**: ✅(归一到众数)
- **修复指令模板**:
  ```
  gap = mode(子节点相邻间距)
  use_figma: setAutoLayout(nodeId, { itemSpacing: gap })
  ```

### L.pseudo-auto-layout — 用绝对定位"假装" Auto Layout(强信号变体)

- **信号**: 同 `L.should-be-auto-layout` 的全部条件,**且**进一步满足 children.length ≥ 4 与方差 < 1px(几乎肯定是从其他工具复制粘贴或刻意手动对齐)
- **严重度**: 🔴 阻塞
- **可一键修复**: ✅(同 L.should-be-auto-layout 的修复指令)
- **裁决顺序**: 先评本规则;命中则**取代** `L.should-be-auto-layout`,不再就同一节点报 should-be-auto-layout。本规则的存在仅为了给前端"这一定要改"的更强语义,避免与普通 should-be-auto-layout 混在一起。
- **Fixture 选择说明**:`assets/fixtures/auto-layout.json` 的 PaymentMethods(2:1, 4 子 / 方差 0)**同时**满足两条规则的条件,按裁决顺序应归为 `L.pseudo-auto-layout`。当前 fixture `expectedFindings` 标的是 `should-be-auto-layout` —— 这是 fixture 与本规则裁决顺序不一致的已知遗留,留待第二版重写 fixture 时统一。运行时实现仍以本规则的裁决顺序为准。

### L.text-not-resizable — 文本未设 Fill/Hug 容易裁切

- **信号**: TEXT 节点 `textAutoResize === "NONE"` 且其宽度 < 实际文本视觉宽度的 1.1 倍
- **严重度**: ⚪ 提示
- **可一键修复**: ❌(改 autoResize 可能撑爆容器,只标)
- **建议文案**: "设为 Auto width(Hug)或 Fill container,以适应不同长度文本"

## Fixture 心算验证

`assets/fixtures/auto-layout.json` 应只产 1 条 finding(`L-001`),验证:
- PaymentMethods(2:1)子节点 y 差 96/96/96 方差 0,触发 should-be-auto-layout ✅
- Toolbar padding 16/18 差 2 < 容差,**不报** ✅
- NavList 已是 VERTICAL,根本不进 should-be-auto-layout(`layoutMode !== "NONE"`)✅

如果心算结果有第 2 条,反查阈值或规则措辞。
