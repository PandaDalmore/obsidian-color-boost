---
name: obsidian-color-boost
description: |
  Obsidian Color Boost — 通过交互式引导，无需手写 CSS 即可调整 Obsidian vault 内
  文件浏览器目录颜色和 Markdown 内容元素（标题、粗体、斜体）的颜色。
  提供 4 套预设配色方案（深蓝之海、逐光之海、柔和粉色、全色彩虹），也支持自定义 hex 色值。
  生成带详细中文注释的 CSS Snippet，保存到 vault 的 .obsidian/snippets/ 目录。
  触发词：Obsidian 颜色、调整目录颜色、修改标题颜色、文件夹颜色、snippet 颜色、
  CSS 片段、美化 Obsidian、obsidian 配色、更改 vault 外观、换颜色、改颜色、
  目录美化、标题配色、obsidian color、自定义颜色。
  每当用户提到想改 Obsidian 的视觉外观、颜色、配色时，都应该使用此 skill。
---

# Obsidian Color Boost

帮助用户通过交互式引导，无需手写 CSS 即可自定义 Obsidian vault 的外观颜色。

## 核心能力

1. **📁 目录颜色**：调整文件浏览器中文件/文件夹的默认色、悬浮色、激活态颜色
2. **📝 Markdown 内容颜色**：调整 H1-H4 标题、粗体、斜体的颜色
3. **🎨 5 套预设 + 自定义**：预设配色覆盖常见风格，也支持逐个元素自定义 hex 色值
4. **📖 自解释 CSS**：生成的 CSS 文件包含详细中文注释，用户可直接打开文件修改颜色

---

## 交互流程

### 第一步：获取 Vault 路径

直接询问用户 Obsidian vault 的路径：

> 请提供你的 Obsidian vault 路径。
> 例如：`E:\Obsidian笔记` 或 `/Users/xxx/Documents/MyVault`

验证路径：
- 检查路径是否存在
- 检查 `<vault>/.obsidian/snippets/` 目录是否存在，不存在则用 `mkdir -p` 创建
- 如果路径无效，提示用户重新输入

### 第二步：选择调整类别

> 选择要调整的类别：
> **A. 📁 目录颜色** — 文件浏览器中文件夹和文件的颜色
> **B. 📝 Markdown 内容颜色** — 标题、粗体、斜体的颜色

### 第三步：配置具体元素

#### 如果是 A — 目录颜色

询问用户调整哪些元素：

> 选择要调整的元素（可多选，直接说"全部"选中所有）：
> 1. 文件项默认颜色 — 左侧列表中普通文件名的颜色（无操作时）
> 2. 文件项悬浮颜色 — 鼠标划过文件名时的颜色
> 3. 文件夹项默认颜色 — 左侧列表中文件夹名的颜色（无操作时）
> 4. 文件夹项悬浮颜色 — 鼠标划过文件夹名时的颜色

然后询问配色范围：

> 配色范围：
> - **仅一级目录**（默认）— 只对 vault 根目录下的文件夹分别配色，不影响子目录
> - **所有层级** — 每个一级目录的颜色向下穿透，其下所有子文件夹和文件继承同一颜色

**仅一级目录模式：**
1. 用 `ls -d <vault>/*/` 列出 vault 根目录下所有文件夹名
2. 展示预设配色方案供选择
3. 用 data-path 选择器为每个文件夹生成独立 CSS（仅匹配一级目录本身）

**所有层级模式（颜色穿透）：**
1. 同样列出所有一级文件夹
2. 每个一级文件夹及其下所有内容（子文件夹+文件）继承同一颜色
3. CSS 用 `data-path^="文件夹名/"` 前缀匹配实现向下穿透

**CSS 选择器对比：**

仅一级目录（只匹配文件夹本身）：
```css
.nav-folder-title[data-path="文件夹名"] { }
```

所有层级（穿透到子目录和文件）：
```css
.nav-folder-title[data-path="文件夹名"],
.nav-folder-title[data-path^="文件夹名/"],
.nav-file-title[data-path^="文件夹名/"] { }
```

**悬浮色规则（两种模式通用）：**
- 悬浮色始终作用于**所有层级的所有文件夹和文件**
- 用 `.nav-folder-title:hover` 和 `.nav-file-title:hover` 统一设置

#### 如果是 B — Markdown 内容颜色

> 选择要调整的元素（可多选，直接说"全部"选中所有）：
> 1. H1 一级标题
> 2. H2 二级标题
> 3. H3 三级标题
> 4. H4 四级标题
> 5. 粗体文字
> 6. 斜体文字

### 第四步：选择配色方案

根据用户选择的类别，展示对应的配色方案。

#### Markdown 内容颜色预设

| 选项 | 预设 | 风格 | H1 | H2 | H3 | H4 | 粗体 | 斜体 |
|------|------|------|----|----|----|----|----|----|
| A | 🌊 深蓝之海 | 深海暗流从幽暗到海面微光 | #0B2545 | #13315C | #134074 | #8DA9C4 | #134074 | #8DA9C4 |
| B | 🌅 逐光之海 | 阳光穿透海水，暖橘到深蓝 | #9B2226 | #BB3E03 | #EE9B00 | #0A9396 | #CA6702 | #5C9E8F |
| C | 🌸 柔和粉色 | 低饱和粉彩，温润安静不刺眼 | #CDDAFD | #FAD2E1 | #A7C4B5 | #BEE1E6 | #FDE2E4 | #C5B9D7 |
| D | 🎨 自定义 | 逐个元素指定 hex 色值 | — | — | — | — | — | — |
| E | 🌈 全色彩虹 | 高饱和彩虹，红橙黄绿蓝紫 | #FF6B6B | #FFA94D | #FFD43B | #69DB7C | #4DABF7 | #DA77F2 |

#### 文件夹配色预设

| 选项 | 预设 | 模式 | 色系（10 色） | 悬浮色 |
|------|------|------|------|------|
| A | 🌊 深蓝之海 | 文字色 | #0B2545 #0F2C53 #13315C #13366C #134074 #3D6A8C #6589A8 #8DA9C4 #9BB4CF #A8C4DB | #8DA9C4 |
| B | 🌅 逐光之海 | 文字色 | #9B2226 #AE2012 #BB3E03 #CA6702 #EE9B00 #E2DE84 #5C9E8F #0A9396 #005F73 #001219 | #D4786E |
| C | 🌸 柔和粉色 | 🟡 底色块 | #FFF1E6 #FDE2E4 #FAD2E1 #F5E6ED #F0EFEB #EAE4E9 #E2ECE9 #DFE7FD #CDDAFD #BEE1E6 | #CDDAFD |
| D | 🎨 自定义 | 文字色 | 逐个指定 | 用户指定 |
| E | 🌈 全色彩虹 | 文字色 | #FF6B6B #FFA94D #FFD43B #69DB7C #38D9A9 #4DABF7 #748FFC #DA77F2 #F783AC #A9E34B | #C49A6C |

> **文字色模式**（A/B/D/E）：用 `--nav-item-color` CSS 变量改文字颜色，保持文件夹背景透明。
> **🟡 底色块模式**（C）：用 `background-color` 给文件夹加独立底色块，文字用深紫灰 `#3D3545`，含圆角内边距。

- **仅一级目录**：每个文件夹按顺序取色，>10 个时循环
- **所有层级**：同样每个文件夹独立取色，颜色通过 `data-path^=` 前缀匹配向下穿透到子文件夹和文件
- **底色块模式（仅 C）**：仅支持仅一级目录，每个文件夹独立底色
- **悬浮色**：始终作用于所有层级的所有文件夹+文件



#### 自定义颜色

> 或选择 **D. 🎨 自定义颜色**
> 逐个输入 hex 色值，格式如 `#ff6b6b`。支持 6 位完整色值。

如果用户选择自定义，逐个询问每个元素：
- 展示当前选择的元素列表
- 逐一询问："H1 的颜色？（输入 hex 如 #ff6b6b）"
- 接受后展示色块预览确认

### 第五步：预览确认

展示将要生成的 CSS 规则摘要，格式如下：

```
📋 将要生成的 CSS 概述
────────────────────────────────────────────
  类别：Markdown 内容颜色
  预设：逐光之海

  H1   → #0f172a  ████  一级标题
  H2   → #1e3b8a  ████  二级标题
  H3   → #2563eb  ████  三级标题
  H4   → #3b82f6  ████  四级标题
  粗体 → #1d4ed8  ████  粗体文字
  斜体 → #6366f1  ████  斜体文字

  保存至：<vault>/.obsidian/snippets/
          obsidian-markdown-colors.css
────────────────────────────────────────────
确认生成？（输入 yes 确认，其他任意输入则重新选择）
```

### 第六步：生成并保存 CSS

用户确认后，生成 CSS 文件并写入 `<vault>/.obsidian/snippets/`。

#### CSS 生成规范

**必须遵循以下所有规范：**

1. **文件头注释**：说明文件用途、预设名称、生成时间
2. **修改指引注释**：文件顶部必须有修改说明，告知用户如何自行改颜色
3. **分块注释**：每个 CSS 规则块前必须有中文注释，说明控制哪个 UI 元素
4. **颜色标记**：在每条颜色属性行尾加 `/* ← 改这里 */` 注释
5. **双模式覆盖**：每个 Markdown 元素同时覆盖阅读模式和实时预览/源码模式
6. **使用 `!important`**：确保覆盖主题默认样式
7. **模式分支**：根据预设的"模式"列选择对应 CSS 模板
   - **文字色模式**（A/B/D/E）→ 用 `--nav-item-color` CSS 变量模板
   - **🟡 底色块模式**（C）→ 用 `background-color` 底色块模板，文字 `#3D3545`，仅支持仅一级目录

#### CSS 模板

**文件夹颜色 — 仅一级目录模式：**

```css
/* ============================================
 * Obsidian 目录颜色 — 文件夹配色
 * 模式：仅一级目录
 * 预设：<预设名称>
 * ============================================
 *
 * 💡 如何修改某个文件夹的颜色：
 *    找到对应文件夹名，把 #xxxxxx 替换成想要的颜色即可。
 *    添加新文件夹：复制一段，改 data-path 为新文件夹名。
 *    删除：删除对应整段代码。
 * ============================================ */

/* --- 文件夹：<文件夹名1> --- */
.nav-folder-title[data-path="<文件夹名1>"] {
  --nav-item-color: #xxxxxx; /* ← 改这里 */
}

/* --- 文件夹：<文件夹名2> --- */
.nav-folder-title[data-path="<文件夹名2>"] {
  --nav-item-color: #xxxxxx; /* ← 改这里 */
}

/* ============================================
 * 统一悬浮色 — 所有文件夹+文件共用
 * ============================================ */
.nav-folder-title:hover,
.nav-file-title:hover {
  --nav-item-color-hover: #xxxxxx; /* ← 改这里 */
}
```

**文件夹颜色 — 所有层级模式（颜色穿透）：**

```css
/* ============================================
 * Obsidian 目录颜色 — 文件夹配色
 * 模式：所有层级（颜色穿透到子目录和文件）
 * 预设：<预设名称>
 * ============================================ */

/* --- <文件夹名1> 及其下所有内容 --- */
.nav-folder-title[data-path="<文件夹名1>"],
.nav-folder-title[data-path^="<文件夹名1>/"],
.nav-file-title[data-path^="<文件夹名1>/"] {
  --nav-item-color: #xxxxxx; /* ← 改这里 */
}

/* --- <文件夹名2> 及其下所有内容 --- */
.nav-folder-title[data-path="<文件夹名2>"],
.nav-folder-title[data-path^="<文件夹名2>/"],
.nav-file-title[data-path^="<文件夹名2>/"] {
  --nav-item-color: #xxxxxx; /* ← 改这里 */
}

/* ============================================
 * 统一悬浮色 — 所有文件夹+文件共用
 * ============================================ */
.nav-folder-title:hover,
.nav-file-title:hover {
  --nav-item-color-hover: #xxxxxx; /* ← 改这里 */
}
```

**文件夹颜色 — 底色块模式（仅 C 预设使用）：**

```css
/* ============================================
 * Obsidian 目录颜色 — 文件夹配色（底色块模式）
 * 模式：仅一级目录
 * 预设：🌸 柔和粉色
 * ============================================
 *
 * 💡 粉彩底色 + 深紫灰文字，暗色主题友好
 * ============================================ */

/* --- 文件夹：<文件夹名1> --- */
.nav-folder-title[data-path="<文件夹名1>"] {
  background-color: #xxxxxx; /* ← 改这里 */
  color: #3D3545 !important;
  border-radius: 4px;
  margin: 1px 4px;
  padding: 2px 8px;
}

/* --- 文件夹：<文件夹名2> --- */
.nav-folder-title[data-path="<文件夹名2>"] {
  background-color: #xxxxxx; /* ← 改这里 */
  color: #3D3545 !important;
  border-radius: 4px;
  margin: 1px 4px;
  padding: 2px 8px;
}

/* ============================================
 * 统一悬浮效果 — 所有文件夹+文件共用
 * ============================================ */
.nav-folder-title:hover,
.nav-file-title:hover {
  background-color: #xxxxxx !important; /* ← 悬浮底色 */
  color: #3D3545 !important;
  border-radius: 4px;
}
```

**底色块模式规则：**
- 文字统一用深紫灰 `#3D3545 !important`
- 底色用预设色板对应颜色 `background-color`
- 圆角 4px，上下 1px 左右 4px margin，2px 8px padding
- 悬浮用 `background-color` + `!important`（非 CSS 变量）
- **仅支持仅一级目录模式**（底色穿透到子目录会显得杂乱）

**重要：目录颜色必须使用 CSS 变量方式（`--nav-item-color` 等），不能用 `color` 属性直接设置。**（仅适用于文字色模式） Obsidian 核心 CSS 通过变量控制导航项颜色，直接设 `color` 会被框架覆盖。

**Markdown 内容颜色 CSS 模板：**

```css
/* ============================================
 * Obsidian Markdown 内容颜色
 * 预设：<预设名称>
 * 生成时间：<当前时间>
 * ============================================
 *
 * 💡 如何修改颜色：
 *    找到下面标有 "← 改这里" 的 color 行，
 *    把 #xxxxxx 替换成你想要的颜色即可。
 *    例如：color: #ff0000 !important; 就是红色。
 * ============================================ */

/* --- 一级标题 (H1) ---
 * 阅读模式 + 实时预览模式 */
.markdown-reading-view h1,
.markdown-preview-view h1,
.cm-header-1 {
  color: #xxxxxx !important; /* ← 改这里 */
}

/* --- 二级标题 (H2) --- */
.markdown-reading-view h2,
.markdown-preview-view h2,
.cm-header-2 {
  color: #xxxxxx !important; /* ← 改这里 */
}

/* --- 三级标题 (H3) --- */
.markdown-reading-view h3,
.markdown-preview-view h3,
.cm-header-3 {
  color: #xxxxxx !important; /* ← 改这里 */
}

/* --- 四级标题 (H4) --- */
.markdown-reading-view h4,
.markdown-preview-view h4,
.cm-header-4 {
  color: #xxxxxx !important; /* ← 改这里 */
}

/* --- 粗体文字 ---
 * 阅读模式 + 实时预览模式 */
.markdown-reading-view strong,
.markdown-reading-view b,
.cm-strong {
  color: #xxxxxx !important; /* ← 改这里 */
}

/* --- 斜体文字 ---
 * 阅读模式 + 实时预览模式 */
.markdown-reading-view em,
.markdown-reading-view i,
.cm-em {
  color: #xxxxxx !important; /* ← 改这里 */
}
```

**重要：** 只生成用户选择的元素对应的 CSS 块。如果用户只选了 H1 和 H2，就只生成这两个块。

#### 文件命名规则

- 目录颜色：`obsidian-directory-colors.css`
- Markdown 内容颜色：`obsidian-markdown-colors.css`

同名文件直接覆盖更新。

#### 保存后提示

CSS 文件写入成功后，告知用户：

```
✅ CSS snippet 已生成！
📄 文件：<vault>/.obsidian/snippets/<文件名>.css

🔧 启用步骤：
   Obsidian → 设置 → 外观 → CSS 代码片段
   → 点击 🔄 刷新按钮
   → 找到 "<文件名>" 并点击开关启用

💡 自定义修改：
   直接打开这个 CSS 文件，找到标有 "← 改这里" 的行，
   替换 #xxxxxx 色值即可。注释中有每个代码块的作用说明。
```

---

## 参考资源

完整的 Obsidian CSS 选择器速查表见 `references/css-selectors.md`，包含：
- 文件浏览器 DOM 结构
- 所有 Markdown 元素的选择器（阅读模式 & 实时预览模式）
- 编辑器、标签页、侧边栏等额外 UI 选择器
- 主题 CSS 变量参考

当需要扩展支持更多元素类型时，读取该参考文件获取选择器信息。

---

## 注意事项

- 不搜索系统文件系统，让用户自行提供 vault 路径
- 不硬编码任何路径，保持通用性
- 生成 CSS 使用 `!important` 确保优先级
- 同时覆盖阅读模式和实时预览模式
- 所有注释使用中文
- 不依赖任何外部 API 或网络请求
- 如果 snippets 目录不存在，先 `mkdir -p` 创建再写入