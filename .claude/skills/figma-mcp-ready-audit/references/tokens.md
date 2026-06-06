# 变量与 Design Token(维度 T)

ID 前缀: `T-`

## 为什么影响 MCP

MCP 优先把绑定了 Variable / Style 的字段翻成 design token 引用(`var(--color-brand-primary)` / `theme.color.brand.primary`);裸值则被原样写成 hex / 像素。重复裸值会让前端被迫在代码里再"手动合并"。

## 规则

### T.color-duplicate-unbound — 同色重复出现且未绑定 Variable

- **信号**: 同一归一化 hex(小写,去 `#`)出现 ≥ `thresholds.tokens.colorDuplicateMin`(默认 2)次,且每个出现处的 `boundVariableId === null`
- **严重度**: 🔴 阻塞
- **可一键修复**: ✅
- **绑定策略**:
  1. `config.tokenWhitelist.color` 存在该 hex → 绑现有 token
  2. 否则 → 创建新 Variable `color/auto-N`(N 自增),并把该色所有出现处的 fill 改为 `boundVariableId = <new>`,同时给新 Variable 加 `description: "needs-rename"`
- **修复指令模板**:
  ```
  if hex in whitelist:
    var = whitelist[hex].name
  else:
    var = createColorVariable("color/auto-" + counter, hex, { description: "needs-rename" })
  for each node with this hex:
    use_figma: bindFillVariable(nodeId, fillIndex, var)
  ```
- **finding 的 nodeIds**: 所有出现处。

### T.color-similar — 颜色近似但不相等

- **信号**: 任两归一化 hex(均出现 ≥ 1 次)在 CIE Lab 空间下 ΔE < `thresholds.tokens.colorSimilarDeltaE`(默认 3)且不相等
- **严重度**: 🟡 建议
- **可一键修复**: ❌(自动合并风险高,只标)
- **建议文案**: "这两个色视觉差异极小,考虑合并到同一 Variable"
- **finding 的 nodeIds**: 两色各自的出现节点合集

### T.text-style-duplicate-unbound — 字号/行高/字重组合重复且未用 Text Style

- **信号**: `(fontFamily, fontSize, lineHeight, fontWeight)` 元组重复 ≥ `thresholds.tokens.typoDuplicateMin`(默认 2)次,且每个出现处 `textStyleId === null`
- **严重度**: 🔴 阻塞
- **可一键修复**: ✅
- **绑定策略**: 同 T.color-duplicate-unbound(白名单优先,否则建 `text/auto-N`)
- **修复指令模板**:
  ```
  if matches whitelist text style:
    style = matched
  else:
    style = createTextStyle("text/auto-" + counter, { fontFamily, fontSize, lineHeight, fontWeight }, { description: "needs-rename" })
  for each text node with this combo:
    use_figma: setTextStyle(nodeId, style)
  ```

### T.radius-not-on-grid — 圆角 / 间距非 4 倍数

- **信号**: 节点 `cornerRadius` 或任一 padding/itemSpacing 不是 4 的倍数(`x % 4 !== 0` 且 `x !== 0`),scope 内命中 ≥ `thresholds.tokens.radiusSpacingNonGridMin`(默认 3)次时,**所有**命中节点合并为一条 finding
- **严重度**: ⚪ 提示
- **可一键修复**: ❌(可能是有意设计,只标)
- **建议文案**: "项目若有 4/8 px 网格,可统一为最近的网格值"

### T.shadow-duplicate-unbound — 阴影裸值重复

- **信号**: 同一阴影元组 `(type, x, y, blur, spread, color)` 重复 ≥ `thresholds.tokens.shadowDuplicateMin`(默认 2)次,且每个出现处 `effects[i].styleId === null`
- **严重度**: 🟡 建议
- **可一键修复**: ✅(创建 Effect Style 并绑定)
- **修复指令模板**:
  ```
  style = createEffectStyle("effect/auto-" + counter, [<shadow>], { description: "needs-rename" })
  for each node:
    use_figma: setEffectStyle(nodeId, style)
  ```

## Fixture 心算验证

按 fixture:
- 2:1 / 2:2 同色 `#3b82f6` ×2,未绑定 → T-001 ✅
- 2:3 `#3a83f7` 与 `#3b82f6` ΔE ≈ 1.x < 3 → T-002 ✅
- 2:4 / 2:5 (16, 600, 24) ×2,未绑 → T-003 ✅
- 2:6 / 2:7 / 2:8 cornerRadius 6/10/14 都非 4 倍数 ×3 命中 → T-004 ✅
- 2:9 / 2:10 同阴影 ×2,未绑 → T-005 ✅

共 5 条,与 expectedFindings 一致。
