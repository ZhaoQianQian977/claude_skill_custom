# Figma 审计报告 — {{fileName}} / {{scope}}

- 扫描时间: {{timestamp}}
- 配置来源: {{configSource}}   <!-- "internal-default" | <绝对路径> -->
- 节点总数: {{totalNodes}}
- 命中: 🔴 {{blockerCount}}  🟡 {{suggestCount}}  ⚪ {{hintCount}}
- Figma 链接: {{figmaUrl}}

---

## 摘要

| 维度 | 🔴 | 🟡 | ⚪ | ✅ 可一键 |
|---|---|---|---|---|
| 命名与结构 (A) | {{naming.blocker}} | {{naming.suggest}} | {{naming.hint}} | {{naming.autofix}} |
| Auto Layout (L) | {{layout.blocker}} | {{layout.suggest}} | {{layout.hint}} | {{layout.autofix}} |
| 复用 (C) | {{components.blocker}} | {{components.suggest}} | {{components.hint}} | {{components.autofix}} |
| Token (T) | {{tokens.blocker}} | {{tokens.suggest}} | {{tokens.hint}} | {{tokens.autofix}} |

## 阻塞项(必须改)

{{#each blocker}}
### {{id}} · {{title}}

- **严重度**: 🔴 阻塞
- **位置**: `{{nodePath}}`   ([在 Figma 中打开]({{deepLink}}))
- **节点 ID**: `{{nodeId}}`
- **现状**: {{current}}
- **为什么影响 MCP**: {{why}}
- **建议**: {{suggestion}}
{{#if autofix}}- **可一键修复**: ✅  `fix {{id}}`{{/if}}

{{/each}}

## 建议项

{{#each suggest}}
### {{id}} · {{title}}
- 严重度: 🟡 建议
- 位置: `{{nodePath}}` ([打开]({{deepLink}}))
- 节点 ID: `{{nodeId}}`
- 现状: {{current}}
- 为什么: {{why}}
- 建议: {{suggestion}}
{{#if autofix}}- ✅ `fix {{id}}`{{/if}}

{{/each}}

## 提示项

{{#each hint}}
- `{{id}}` · {{title}} · `{{nodePath}}` · {{suggestion}}{{#if autofix}} · ✅{{/if}}
{{/each}}

---

## 一键修复批

- `fix all ✅` — 共 {{totalAutofix}} 项
- `fix dim:naming ✅` — 共 {{naming.autofix}} 项
- `fix dim:layout ✅` — 共 {{layout.autofix}} 项
- `fix dim:components ✅` — 共 {{components.autofix}} 项
- `fix dim:tokens ✅` — 共 {{tokens.autofix}} 项

加 `--yes` 跳过本批确认。加 `dry-run` 前缀仅打印不写入。

## 下一步建议

修完后,可让前端通过 `figma:figma-code-connect` 把组件映射到代码库,以最大化 MCP 输出质量。
