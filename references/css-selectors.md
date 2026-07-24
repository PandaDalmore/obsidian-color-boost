# Obsidian CSS 选择器速查表

## 目录/文件浏览器

### 基本结构

Obsidian 文件浏览器的 DOM 层级：

```
.nav-files-container          ← 文件列表容器
  .tree-item                  ← 每个文件/文件夹项
    .tree-item-self           ← 可点击的行
      .tree-item-icon         ← 图标
      .tree-item-inner        ← 文字区域
        .nav-file-title       ← 文件名
          .nav-file-title-content
        .nav-folder-title     ← 文件夹名
          .nav-folder-title-content
            .nav-folder-collapse-indicator  ← 展开/折叠箭头
    .tree-item-children       ← 子项容器（仅文件夹有）
```

### 一级目录 vs 所有层级

| 范围 | 文件选择器 | 文件夹选择器 |
|------|-----------|-------------|
| 仅一级 | `.nav-files-container > .tree-item > .tree-item-self .nav-file-title-content` | `.nav-files-container > .tree-item > .tree-item-self .nav-folder-title-content` |
| 所有层级 | `.nav-files-container .tree-item .nav-file-title-content` | `.nav-files-container .tree-item .nav-folder-title-content` |

> 关键区别：`>`（直接子选择器）vs 空格（后代选择器）

### 状态选择器

| 状态 | 选择器 |
|------|--------|
| 默认 | `.nav-file-title` / `.nav-folder-title` |
| 鼠标悬浮 | `.nav-file-title:hover` / `.nav-folder-title:hover` |
| 激活（当前文件） | `.tree-item-self.is-active .nav-file-title` |
| 激活（当前文件夹） | `.tree-item-self.is-active .nav-folder-title` |
| 文件夹展开 | `.nav-folder.is-expanded > .nav-folder-title` |
| 文件夹折叠 | `.nav-folder.is-collapsed > .nav-folder-title` |

### 悬浮时整行变色

```css
/* 文件行悬浮 */
.tree-item-self:hover .nav-file-title-content { }

/* 文件夹行悬浮 */
.tree-item-self:hover .nav-folder-title-content { }
```

---

## Markdown 内容

### 标题 (H1-H6)

| 级别 | 阅读模式 | 实时预览 / 源码模式 |
|------|----------|---------------------|
| H1 | `.markdown-reading-view h1` | `.cm-header-1` |
| H2 | `.markdown-reading-view h2` | `.cm-header-2` |
| H3 | `.markdown-reading-view h3` | `.cm-header-3` |
| H4 | `.markdown-reading-view h4` | `.cm-header-4` |
| H5 | `.markdown-reading-view h5` | `.cm-header-5` |
| H6 | `.markdown-reading-view h6` | `.cm-header-6` |

> 兼容性提示：`.markdown-preview-view` 是旧版选择器，`.markdown-reading-view` 是新版。建议两者都包含。

### 内联格式

| 格式 | 阅读模式 | 实时预览 / 源码模式 |
|------|----------|---------------------|
| 粗体 | `strong`, `b` | `.cm-strong` |
| 斜体 | `em`, `i` | `.cm-em` |
| 高亮 | `mark` | `.cm-highlight` |
| 删除线 | `del`, `s` | `.cm-strikethrough` |
| 行内代码 | `code` (not in pre) | `.cm-inline-code` |
| 链接 | `a` | `.cm-link`, `.cm-url` |
| 块引用 | `blockquote` | `.cm-quote` |

### 合并写法（推荐）

同时覆盖阅读模式和实时预览，用逗号分隔：

```css
.markdown-reading-view h1,
.markdown-preview-view h1,
.cm-header-1 {
  color: #xxxxxx !important;
}
```

---

## 其他常用选择器

### 编辑器

| 元素 | 选择器 |
|------|--------|
| 编辑器背景 | `.cm-editor` / `.cm-scroller` |
| 当前行高亮 | `.cm-activeLine` |
| 光标 | `.cm-cursor` |
| 选中文本 | `.cm-selectionBackground` |
| 行号 | `.cm-lineNumbers .cm-gutterElement` |

### 标签页

| 元素 | 选择器 |
|------|--------|
| 标签页标题栏 | `.workspace-tab-header-container` |
| 单个标签页 | `.workspace-tab-header` |
| 激活标签页 | `.workspace-tab-header.is-active` |

### 侧边栏

| 元素 | 选择器 |
|------|--------|
| 左侧边栏 | `.mod-left-split` |
| 右侧边栏 | `.mod-right-split` |
| 侧边栏标签导航 | `.workspace-tab-header-container` |

---

## 主题 CSS 变量（参考）

Obsidian 主题通过 CSS 变量控制颜色。以下是一些常用变量（不同主题可能不同）：

```css
--text-normal       /* 正文颜色 */
--text-muted        /* 次要文字 */
--text-accent       /* 强调色 */
--text-accent-hover /* 强调色悬浮 */
--text-on-accent    /* 强调色上的文字 */
--background-primary   /* 主背景 */
--background-secondary /* 次背景 */
--h1-color, --h2-color, --h3-color, --h4-color, --h5-color, --h6-color  /* 标题颜色 */
--bold-color        /* 粗体颜色 */
--italic-color      /* 斜体颜色 */
--nav-item-color    /* 导航项颜色 */
--nav-item-color-hover    /* 导航项悬浮 */
--nav-item-color-active   /* 导航项激活 */
```

> 本 skill 使用直接元素选择器而非 CSS 变量覆盖，确保跨主题兼容性。