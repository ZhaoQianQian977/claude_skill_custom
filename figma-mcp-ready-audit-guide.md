# Figma 稿件 MCP-Ready 审计 · UI 使用指南

> 给 UI / 视觉设计同学的从 0 到 1 使用文档。
> 对应的技能定义在 `.claude/skills/figma-mcp-ready-audit/`。

---

## 一、这个工具是干嘛的

**一句话:** 它扫你的 Figma 稿件,告诉你哪些地方会让"Figma 转代码"出垃圾代码,然后帮你一键改干净。

把 Figma 稿子交给前端 / AI 转代码的时候,稿件本身的质量直接决定出码的质量:

| 稿件里的问题 | 转出来的代码会变成 |
|---|---|
| 节点叫 `Frame 47` `Rectangle 12` | `<div className="frame-47">` 一堆无意义类名 |
| 三张几乎一样的卡没提为 Component | 三份重复 JSX,前端要二次抽象 |
| 同一个红色 `#fe467f` 出现 20 次裸值 | 代码里写死 20 次 hex,改主题色要逐个改 |
| 容器没开 Auto Layout 用绝对坐标对齐 | `position: absolute; left: ...; top: ...;` 不能响应式 |

这个工具用四个维度去扫这些问题:**A 命名 / L 布局 / C 组件复用 / T Token**。每个 finding 都会标 🔴 阻塞 / 🟡 建议 / ⚪ 提示,能自动修的标 ✅。

---

## 二、一图看懂全流程

```mermaid
flowchart TD
    A["你: 在 Figma 选中要审的节点<br/>或复制带 node-id 的链接"] --> B["在 Claude Code 输入<br/>/figma-mcp-ready-audit"]
    B --> C{"给了 URL 吗?"}
    C -->|是| D["直接用 URL 里的 node-id"]
    C -->|否| E["问你: 扫 selection / page / file?"]
    E --> D
    D --> F["读取 Figma 节点树<br/>一次性遍历整个子树"]
    F --> G["按四维规则本地推理<br/>不再调 Figma"]
    G --> H["控台打印概要<br/>+ 写 markdown 报告到<br/>docs/figma-audit/"]
    H --> I{"你想修哪些?"}
    I -->|"fix all"| J["一键修所有可自动修的"]
    I -->|"fix dim:naming"| K["只修命名"]
    I -->|"fix #A-014 ..."| L["点名修"]
    I -->|"啥也不修"| M["结束,留着报告参考"]
    J --> N["打印影响范围<br/>等你二次确认"]
    K --> N
    L --> N
    N --> O{"确认?"}
    O -->|yes| P["Skill: figma-use<br/>批量调 use_figma 写入"]
    O -->|cancel| M
    P --> Q["逐条回报 ok 或 fail<br/>不自动重扫"]
```

---

## 三、怎么唤起

在 Claude Code 输入框里:

```
/figma-mcp-ready-audit
```

也可以直接带 URL:

```
/figma-mcp-ready-audit https://www.figma.com/design/<fileKey>/...?node-id=1270-893
```

URL 里必须有 `node-id` 参数,不然工具不知道你要扫哪。

### 触发后会发生什么

1. 工具解析 URL,告诉你 fileKey + nodeId
2. 如果没给 URL,问一次"扫 selection(当前选中) / page(整页) / file(全文件)"
3. 加载 `figma:figma-use` 技能(Figma MCP 平台强制要求)
4. 读你工作区根的 `.figma-audit.config.json`,没有就用内置默认阈值
5. 拉节点树(约几秒,取决于节点数量)
6. 本地推理 + 写报告
7. 打印控台概要,等你下指令

---

## 四、四个维度详解(给 UI 看)

### 🟪 A · 命名与图层结构 (前缀 `A-`)

**为什么管这个:** Figma MCP 把节点名当 className / 组件名,默认名字直接污染代码。

| 规则 | 报什么 | 严重度 | 自动修? |
|---|---|---|---|
| `A.default-name` | `Frame N` / `Rectangle N` / `Group <数字>` / `Ellipse N` / `Vector N` | 🔴 | ✅(按子节点推断新名) |
| `A.max-depth` | 嵌套超过 6 层 | 🟡 | ❌ |
| `A.empty-frame` | 空 Frame / 全隐藏子节点的 Frame | 🟡 | ✅(删) |
| `A.redundant-single-child-group` | 只有 1 个子节点的冗余 Group | ⚪ / 🟡 | ✅(解组) |
| `A.locked-or-hidden-in-deliverable` | 锁定 / 隐藏图层混进交付 | ⚪ | ✅(解锁 / 加 `_hidden-` 前缀) |

**命名启发式**(自动给默认名换新名时按这个优先级):

```mermaid
flowchart LR
    X["默认名节点"] --> A1{"有 1 个文本子节点?"}
    A1 -->|是| R1["取文本前 24 字符做 kebab-case"]
    A1 -->|否| A2{"有 1 个矢量子节点?"}
    A2 -->|是| R2["icon-父节点 slug"]
    A2 -->|否| A3{"只有 1 个子节点?"}
    A3 -->|是| R3["子节点名-wrap"]
    A3 -->|否| A4{"多文本 + 至少 1 个矢量/图?"}
    A4 -->|是| R4["card"]
    A4 -->|否| A5{"多个相同类型子节点?"}
    A5 -->|是| R5["list-item-... 或 row"]
    A5 -->|否| R6["needs-name-N<br/>降级为提示人工命名"]
```

> 注:被工具看作"已有语义"的数字不报。`grid-12-col` / `top-3-features` 不会被当作默认名。

---

### 🟦 L · Auto Layout 与间距 (前缀 `L-`)

**为什么管这个:** 没开 Auto Layout 的容器会被 MCP 翻成绝对定位,前端拿到一堆 `position: absolute`。

| 规则 | 报什么 | 严重度 | 自动修? |
|---|---|---|---|
| `L.pseudo-auto-layout` | 4+ 子节点 + 等距方差 < 1px(明显是手动对齐) | 🔴 | ✅ |
| `L.should-be-auto-layout` | 2+ 子节点 + 线性等距 + 但 layoutMode 是 NONE | 🔴 | ✅ |
| `L.padding-inconsistent` | 同 Frame 内 padding 3+ 个相近但不等的值(差 ≤ 4px) | 🟡 | ✅(归一到中位数) |
| `L.gap-variance` | 子节点间距方差超 4 | 🟡 | ✅(归一到众数) |
| `L.text-not-resizable` | 文本 textAutoResize=NONE 且宽度卡得很紧 | ⚪ | ❌ |

> **不会自动修的反例:** 子节点重叠(卡片堆叠效果)、子节点故意错位(装饰图)→ 方差超阈不命中,不报。

---

### 🟩 C · Component / Variants 复用 (前缀 `C-`)

**为什么管这个:** 没提为 Component 的"看起来一样的东西"会被翻成重复 JSX。

| 规则 | 报什么 | 严重度 | 自动修? |
|---|---|---|---|
| `C.duplicate-uncomponentized` | 视觉指纹相同节点 ≥ 3 个,都没提为 Component | 🔴 | ❌(不自动提) |
| `C.detached-instance` | 节点曾是 Instance,后来被 Detach | 🟡 | ❌ |
| `C.missing-variant` | 同 Component 的 2+ Instance,都在同一字段上有 override | 🟡 | ❌ |
| `C.component-name-not-grouped` | Component 名不含 `/`(`Category/Name` 斜杠分组) | ⚪ | ✅(按页名加前缀) |

**视觉指纹的算法**(知道工具怎么判同构):

```
fingerprint = type @ width × height # 主色hex | 文本结构哈希
```

- 宽高四舍五入到最近的 4 像素(容忍微小偏差)
- 文本结构 = 所有后代 TEXT 按位置排序后,`<字重>:<字号>` 拼接的哈希

> **重要:** 这维度按 skill 硬规则 **只标不修** —— 提为 Component / Detach / 加 Variant 都涉及设计意图,默认让设计师决定。工具会给出**建议的 Component 命名**(比如 `SignIn/Day` 带 state Variant),但要不要提需要你拍板。

---

### 🟧 T · 变量与 Design Token (前缀 `T-`)

**为什么管这个:** 绑了 Variable / Style 的字段会被翻成 `var(--color-brand-primary)`;裸值会被写死成 hex / 像素。

| 规则 | 报什么 | 严重度 | 自动修? |
|---|---|---|---|
| `T.color-duplicate-unbound` | 同色出现 ≥ 2 次都没绑 Variable | 🔴 | ✅ |
| `T.color-similar` | 两色 ΔE < 3 但不相等(视觉差几乎看不出) | 🟡 | ❌(自动合风险高) |
| `T.text-style-duplicate-unbound` | 字号/行高/字重组合重复 ≥ 2 次且没用 Text Style | 🔴 | ✅ |
| `T.radius-not-on-grid` | 圆角 / 间距非 4 倍数,命中 ≥ 3 次 | ⚪ | ❌ |
| `T.shadow-duplicate-unbound` | 阴影裸值重复 ≥ 2 次 | 🟡 | ✅ |

**自动修的命名约定:**
- 新 Color Variable → `color/auto-1` `color/auto-2` ...
- 新 Text Style → `text/auto-1` `text/auto-2` ...
- 都会带 `description: "needs-rename"`,**事后你需要手工改成有语义的名**(比如 `brand/primary-red` / `text/body-11-medium`)

可以在工作区根放白名单让工具优先用现成的 token:

```json
// .figma-audit.config.json
{
  "tokenWhitelist": {
    "color": {
      "#fe467f": { "name": "brand/primary-red" },
      "#ffffff": { "name": "neutral/white" }
    }
  }
}
```

---

## 五、控台概要长什么样

工具跑完会直接在终端打印这样一段:

```
📋 Figma 审计:Document(掌游 v12.8 六一活动) · selection · 85
🔴 阻塞 49  🟡 建议 0  ⚪ 提示 8
─────────────────────────────────────
🔴 命名与结构 ........ 41   (其中 ✅ 可一键修复 41)
⚪ Auto Layout ....... 0    (✅ 0)
🔴 复用 .............. 6    (✅ 0,本维度仅标记)
🔴 Token ............. 2    (✅ 2)  + 提示 6

Top 5 阻塞项:
  #A-001 🔴 Frame "Frame 22" 命名为默认值                 ✅
         path: v12.8六一活动 / Frame 22
  #C-001 🔴 签到日卡 3 张同构未提为 Component
         nodes: 1270:908, 1270:920, 1270:932
         建议: SignIn/Day(Variant: received/pending/locked)
  #T-001 🔴 文本色 #fe467f 重复 20 次未绑定 Variable      ✅
  ...

完整报告 → docs/figma-audit/2026-06-06-document-frame-22.md
下一步:回复 "fix #A-014" / "fix all ✅" / "fix dim:tokens"
```

详细 markdown 报告写到 **`docs/figma-audit/<日期>-<文件名>-<节点名>.md`**(同日重跑追加 `-2` `-3`)。报告里每条 finding 包含:位置、节点 ID、为什么影响 MCP、具体建议、是否能一键修。

---

## 六、修复命令对照表

看完控台概要,回复下列任一指令:

| 命令 | 行为 |
|---|---|
| `fix all ✅` | 修所有带 ✅ 标记的 finding |
| `fix dim:naming ✅` | 只修命名维度的可修项 |
| `fix dim:layout ✅` | 只修 Auto Layout 维度 |
| `fix dim:tokens ✅` | 只修 Token 维度 |
| `fix #A-014 #L-003 ...` | 点名修(用报告里的 ID) |
| `dry-run fix ...` | 只打印将执行的脚本,不写入 —— 用来预览 |
| `fix ... --yes` | 跳过本批确认,直接开干 |
| `cancel` / 其他 | 不修,留着报告 |

```mermaid
flowchart LR
    Z["控台概要"] --> Y{"决定怎么修"}
    Y -->|快速验证| YA["dry-run fix all"]
    YA --> YB["看预览不写入"]
    Y -->|放心一把梭| YC["fix all"]
    Y -->|分维度| YD["fix dim:naming"]
    Y -->|逐项| YE["fix #A-001 #T-003"]
    YC --> W["打印影响范围"]
    YD --> W
    YE --> W
    W --> V{"再次确认?"}
    V -->|yes| U["逐条执行,逐条回报"]
    V -->|cancel| T["不动手"]
```

---

## 七、一个真实例子(快速过一遍)

来源:刚跑过的 `掌游v12.n迭代` 文件,选中 `node-id=1270:893`(签到弹窗,355×713)。

**输入:**
```
/figma-mcp-ready-audit https://www.figma.com/design/1vb6ZecysNO56kCuX9lJUR/...?node-id=1270-893
```

**工具看到的:**
- 85 个节点
- 41 个用默认名:`Frame 22` / `Rectangle 509` / `Group 427319451` / `Ellipse 4` ...
- 3 张同构签到日卡(`Frame 17` `Frame 20` `Frame 21`),都是普通 FRAME 没提为 Component
- 4 个奖励格 `Frame 24/25/26/27` 同构,同样没提为 Component
- 主红色 `#fe467f` 在 20 个 TEXT 上裸用,没绑 Variable
- 11px 文本组合在 17 处出现,没用 Text Style
- 15px 标题组合在 4 处出现,没用 Text Style

**工具的建议:**
- **A 维度(41 条 ✅)** 一键改名:`Frame 22` → `signin-modal`、`Frame 17` → `signin-day-1`、`Rectangle 509` → `card-border` ...
- **C 维度(6 条,不自动改)** 建议:把 3 张签到卡提为 `SignIn/Day` 带 state Variant;4 个奖励格提为 `Reward/Item`
- **T 维度(2 条 ✅)** 一键改:建 `color/auto-1` 绑 20 处;建 `text/auto-1` `text/auto-2` 分别绑 17 处 / 4 处

**审计报告示例:** `docs/figma-audit/2026-06-06-document-frame-22.md`(可对照看)

---

## 八、工具绝不会自动做的事(吃定心丸)

按 skill 硬规则,以下动作**永远只标不修**,需要你点头:

- ❌ 把节点提为 Component
- ❌ Detach Instance
- ❌ 删非空节点
- ❌ 修改文本内容
- ❌ 合并"近似但不相等"的颜色
- ❌ 修复后自动重扫(扫不扫由你决定)

写操作前**永远**会打印影响范围 + 等你二次确认(除非你加 `--yes`)。

---

## 九、配置文件(可选)

工作区根放 `.figma-audit.config.json` 覆盖默认阈值。完整 schema 见 `.claude/skills/figma-mcp-ready-audit/assets/config.schema.json`,常用片段:

```json
{
  "naming": {
    "maxDepth": 6,
    "defaultNamePattern": "^(Frame|Group|Rectangle|Ellipse|Vector|Component|Instance)\\s*\\d*$"
  },
  "layout": {
    "paddingTolerance": 4,
    "gapVariance": 4
  },
  "components": {
    "duplicateThreshold": 3
  },
  "tokens": {
    "colorDuplicateMin": 2,
    "colorSimilarDeltaE": 3,
    "typoDuplicateMin": 2,
    "radiusSpacingNonGridMin": 3,
    "shadowDuplicateMin": 2
  },
  "tokenWhitelist": {
    "color": {
      "#fe467f": { "name": "brand/primary-red" }
    }
  }
}
```

不放也没事,内置默认是经过 fixture 心算验证过的,大部分稿件用默认就够。

---

## 十、常见踩坑

### 1. 文件 read-only
错误:`Can't set "name" in read-only mode`

原因:你打开的是 Dev Mode、或没有编辑权限、或文件在 Branch 上而你切到了主干。
解决:确认 Figma 右上角你的角色是 **Editor / Design Mode**,然后重试 `fix`。

### 2. 字体缺失
错误:`The font "Source Han Sans CN Medium" could not be loaded`

原因:Token 自动修需要新建 Text Style,但 MCP 服务端没装这个字体。
解决:让本地装了字体的设计师在自己的 Figma 桌面端跑 token autofix;或者切到 PingFang SC 等服务端已有的字体(会同时改动文本节点字体,慎用)。

### 3. 报告 ID 在新会话里失效
你今天跑了审计拿到 `#A-014`,明天新开窗口直接说 `fix #A-014` —— 工具会告诉你"无该会话上下文,请重扫"。

原因:`findings[]` 只活在当次会话内存里,跨会话不持久化。
解决:在新会话里重新跑一次 `/figma-mcp-ready-audit`,新的 ID 列表出来后再 fix。

### 4. 同日同 scope 重跑
旧报告不会被覆盖,新报告文件名自动加 `-2` `-3` 后缀。两份都在 `docs/figma-audit/` 下,自己挑想留哪份。

---

## 十一、和其他 Figma skill 的关系

```mermaid
flowchart LR
    A["figma-mcp-ready-audit<br/>稿件健康检查"] --> B["figma:figma-use<br/>底层 Figma JS API"]
    C["figma:figma-generate-library<br/>提为 Component 库"] --> B
    D["figma:figma-code-connect<br/>把 Component 映射到代码组件"] --> B
    E["figma:figma-generate-design<br/>从代码生成 Figma 设计"] --> B
    A -.推荐顺序.-> A1["修完命名 + Token"]
    A1 -.下一步.-> C
    C -.下一步.-> D
```

**典型工作流:**
1. 稿件画好 → `/figma-mcp-ready-audit` 查问题 → 一键修命名 + Token
2. 设计师手工把 C 维度建议的同构节点提为 Component(用 `figma:figma-generate-library` 辅助)
3. 前端用 `figma:figma-code-connect` 把 Figma Component 映射到代码库里的 React/Vue 组件
4. 之后任何用 Figma MCP 转代码的人,拿到的都是高质量的可复用组件代码,而不是一堆 div + position absolute

---

## 十二、出问题找谁 / 看哪里

- Skill 定义:`.claude/skills/figma-mcp-ready-audit/SKILL.md`
- 四维规则细节:`.claude/skills/figma-mcp-ready-audit/references/*.md`
  - `naming-and-structure.md` · `auto-layout.md` · `components-variants.md` · `tokens.md`
- 配置 schema:`.claude/skills/figma-mcp-ready-audit/assets/config.schema.json`
- 报告模板:`.claude/skills/figma-mcp-ready-audit/assets/report-template.md`
- 历史报告归档:`docs/figma-audit/`
