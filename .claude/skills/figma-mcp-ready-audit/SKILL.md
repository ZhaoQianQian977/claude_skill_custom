---
name: figma-mcp-ready-audit
description: 当用户希望审查或优化 Figma 设计稿,使前端用 Figma MCP 时获得高质量代码输出 —— 例如"看下这个稿子能不能被 MCP 解析得好"、"帮我审一下交付前的 Figma"、"优化 Figma 的节点结构 / 命名 / Auto Layout / 变量"、"前端拿 MCP 跑出来一堆 div,看哪里要改"。本 skill 输出审计清单与可一键修复项;任何 use_figma 写入前自动先 invoke figma:figma-use(平台强制)。也可通过 /figma-audit 或显式指名调用。
---

# figma-mcp-ready-audit

## 硬规则(违反即停)

1. **任何 `use_figma` 调用之前,必须先 `Skill('figma:figma-use')`**。这是 Figma MCP 平台强制要求,无例外。第一次拉节点树之前、每一批修复写入之前,各调一次。
2. **写操作前必须打印影响范围 + 等待用户确认**(除非用户传 `--yes`)。
3. **不自动**:提为 Component、Detach instance、删除非空节点、修改文本内容、合并"近似但不相等"颜色。这些只标记,不修复。
4. 读取 Figma 失败 / 权限不足 → 立即停,不要 retry,不要静默吞错。
5. 报告产物保存到 `docs/figma-audit/<YYYY-MM-DD>-<scope-slug>.md`,同日重跑追加 `-2`。

## 触发后流程

```
1. 解析输入
   ├─ figmaUrl / nodeId 显式给了 → 直接用
   ├─ 用户说"当前选中" → Skill('figma:figma-use') 后取 current selection
   └─ 都没说 → 问一次:扫哪一档(selection / page / file)

2. Skill('figma:figma-use')

3. 加载配置
   ├─ 工作区根有 .figma-audit.config.json → 与内置阈值合并(用户值覆盖)
   └─ 否则用内置默认

4. 拉节点树(use_figma 一次性遍历目标范围,带 styles/variables/effects)

5. 按需懒加载 references/
   只在该维度首次命中时 Read 对应文件

6. 跑四维检查(纯本地推理,不再调 Figma)
   → findings[]: {id, dim, severity, nodePath, nodeId, message, why, suggestion, autofix?}

7. 输出控台概要 + 写 markdown 报告 + 给出"勾选修复"提示

8. 用户勾选 → Skill('figma:figma-use') → 按 finding.id 批量调 use_figma 写入,逐条回报
```

## 维度与 references 加载表

| 维度 | ID 前缀 | 触发即读 |
|---|---|---|
| 命名与图层结构 | `A-` | `references/naming-and-structure.md` |
| Auto Layout 与间距 | `L-` | `references/auto-layout.md` |
| Component / Variants 复用 | `C-` | `references/components-variants.md` |
| 变量与 Design Token | `T-` | `references/tokens.md` |

## 内置默认阈值

| 配置键 | 默认值 | 含义 |
|---|---|---|
| `naming.defaultNamePattern` | `^(Frame\|Group\|Rectangle\|Ellipse\|Vector\|Component\|Instance)\s*\d*$` | 命中即视为默认名 |
| `naming.maxDepth` | `6` | 嵌套深度(所有节点类型) |
| `naming.redundantGroupThreshold` | `3` | 仅 1 子节点的冗余 Group ≥ 该值才报 |
| `layout.paddingTolerance` | `4` | padding 视为"相近"的像素差 |
| `layout.gapVariance` | `4` | gap 方差 > 该值报 |
| `layout.lineUpVariance` | `2` | 子节点等距判定方差 |
| `components.duplicateThreshold` | `3` | 视觉指纹相同的节点数 ≥ 该值报 |
| `tokens.colorDuplicateMin` | `2` | 同色出现 ≥ 该值报 |
| `tokens.colorSimilarDeltaE` | `3` | 近似色 ΔE 阈值 |
| `tokens.typoDuplicateMin` | `2` | 字号/行高/字重组合重复 ≥ 该值报 |
| `tokens.radiusSpacingNonGridMin` | `3` | 非 4 倍数命中 ≥ 该值报 |
| `tokens.shadowDuplicateMin` | `2` | 阴影裸值重复 ≥ 该值报 |

均可被 `.figma-audit.config.json` 覆盖,schema 见 `assets/config.schema.json`。

## 输入契约

任一组合:
- `figmaUrl: string`(含 `node-id` 参数)
- `nodeId: string`(配合当前文件)
- `scope: "selection" | "page" | "file"`,默认 `selection`
- `configPath?: string`,默认查工作区根
- `dryRun?: boolean`,默认 false
- `--yes` flag:跳过本批修复前确认

## 输出契约

- stdout:固定格式的控台概要(见下)
- 文件:`docs/figma-audit/<YYYY-MM-DD>-<scope-slug>.md`,用 `assets/report-template.md` 渲染
- **会话内存**:`findings[]`。**仅本会话有效**。若用户在新会话中 `fix #A-014`,本 skill 必须识别为"无该会话上下文"并提示重跑审计 —— 不允许凭报告文件猜 ID 直接写入。

### 控台概要格式

```
📋 Figma 审计:<文件名> · <范围> · <节点数>
🔴 阻塞 X  🟡 建议 Y  ⚪ 提示 Z
─────────────────────────────────────
🔴 命名与结构 ........ N   (其中 ✅ 可一键修复 M)
🔴 Auto Layout ....... N   (✅ M)
🔴 复用 .............. N   (✅ M)
🟡 Token ............. N   (✅ M)

Top 5 阻塞项:
  #A-014 🔴 Frame "Frame 47" 命名为默认值              ✅
         path: Page1 / Checkout / Frame 47
  ...

完整报告 → docs/figma-audit/<日期>-<slug>.md
下一步:回复 "fix #A-014 #L-003 ..." 或 "fix all ✅" 或 "fix dim:tokens"
```

## 修复命令解析

| 命令 | 行为 |
|---|---|
| `fix #X-NN [#Y-MM ...]` | 修指定 ID(仅会话内有效) |
| `fix all ✅` | 修所有 `autofix !== undefined` 的 finding |
| `fix dim:<naming\|layout\|components\|tokens> ✅` | 按维度过滤后修 |
| `dry-run fix ...` | 打印将执行的 use_figma 调用,不写入 |
| `fix ... --yes` | 跳过本批确认 |

执行顺序:
1. 解析命令,过滤出目标 finding 集合
2. 打印 "将修改 N 个节点,涉及:..." 并等确认(除非 `--yes`)
3. `Skill('figma:figma-use')`
4. 按 finding 调对应 reference 中的 fix template
5. 每条 finding 执行完打印 ✓ / ✗;失败不中断后续
6. 全部完成后提示"扫一遍验证?",但**不**自动重扫

## scope-slug 生成规则

`scope-slug = lower(slugify(<figmaFileName>)) + "-" + lower(slugify(<scopeRootNodeName>))`

- slugify:非字母数字汉字 → `-`,连续 `-` 折叠,首尾 `-` 删除
- `scope: "file"` 时 `<scopeRootNodeName>` 用 `all`
- 同日同 slug 已存在 → 追加 `-2` / `-3`

## 已知限制(YAGNI 显式排除)

- 不自动提为 Component / Detach / 改文本(语义性改动)
- 修复后不自动重扫(由用户决定)
- 不在 Figma 内贴 Comment / 加颜色标记(避免污染稿件)
- 不做跨页一致性检查(留待第二版,届时可加 `references/cross-page.md`)
- `findings[]` 不跨会话持久化(报告 markdown 仍可读,但 `fix #ID` 必须重扫一次)
- 报告中文为主,英文术语保留原文
