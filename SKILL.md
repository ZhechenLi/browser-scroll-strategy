---
name: browser-scroll-strategy
description: 浏览器 MCP 中定位并滚动嵌套滚动容器的通用方案。适用于 Notion、Confluence、各类 SPA 等使用自定义滚动区域的页面。
---

# 嵌套滚动容器的定位与滚动

**Announce:** 「使用 browser-scroll-strategy：处理页面内嵌套滚动容器。」

许多现代 Web 应用（Notion、Confluence、Gmail、Figma 等）不使用页面级滚动，而是在内部 `div` 上设置 `overflow: auto/scroll`。直接对页面执行 `scroll(direction=down)` 或 `PageDown` 键不会有效果。

---

## 何时触发

- 执行 `browser_scroll(direction=down)` 后输出 `no scroll occurred` 或 `may be at edge`
- `PageDown` / `End` 键无法让页面内容滚动
- 截图显示内容明显超出视口但滚不动
- 目标页面是已知的 SPA（Notion、Confluence、Google Docs 等）

---

## 核心方法：scrollIntoView + 元素锚点

### 第一步：从 snapshot 中找锚点元素

执行 `browser_snapshot` 获取页面可交互元素树。这些元素（链接、按钮、标题等）分布在页面内容的不同位置，可以当作**滚动锚点**。

```
snapshot 示例：
  - role: link, name: "Day 1 Google Maps", ref: e7     ← 靠前
  - role: link, name: "Uffizi Tickets", ref: e12        ← 中间
  - role: link, name: "无博尔盖塞版路线", ref: e17       ← 靠后
```

### 第二步：用 scrollIntoView 滚到目标位置

```
browser_scroll(ref="e12", scrollIntoView=true)
```

输出会显示 `scrolled N nested container(s)`——这说明浏览器自动找到了元素所在的嵌套滚动容器并执行了滚动。**这是对付嵌套容器最可靠的方式。**

### 第三步：截图确认 + 逐段浏览

滚动后立即截图确认。如需浏览完整页面：

1. 挑选 snapshot 中**从上到下分布**的若干锚点
2. 依次 `scrollIntoView` 每个锚点 → 截图 → 提取内容
3. 完成后滚回顶部元素

---

## 备选方法

### 方法 B：browser_search 驱动滚动

如果你知道页面下方存在的某段文字：

```
browser_search(query="罗马 city walk")
```

浏览器会自动滚动到匹配位置并高亮。**限制**：如果目标文字尚未被渲染（虚拟滚动 / 懒加载），search 可能找不到。

### 方法 C：在锚点元素的容器内手动滚动

如果需要连续滚动而非跳转：

1. 先用 `scrollIntoView` 跳到内容区域的某个元素
2. 然后用该元素的 ref 作为滚动容器进行方向滚动：

```
browser_scroll(ref="e7", scrollIntoView=false, direction="down", amount=500)
```

注意：这会在 `e7` **所在的可滚动父容器**内向下滚动 500px。

---

## 常见陷阱

| 错误做法 | 为什么不行 | 正确做法 |
|----------|-----------|---------|
| `scroll(direction=down)` | 作用在页面级 `<html>` / `<body>` 上，SPA 的滚动在子容器 | `scroll(ref=<元素>, scrollIntoView=true)` |
| `press_key("PageDown")` | 需要焦点在滚动容器内，通常焦点不对 | 先 `click` 内容区域内的元素获取焦点，再 PageDown |
| `press_key("End")` | 同上 | 同上 |
| `resize(height=8000)` | 截图尺寸有上限，虚拟滚动不会因视口变大就渲染全部内容 | 不要靠拉大窗口 |

---

## 适用场景速查

| 页面类型 | 滚动容器特征 | 推荐方式 |
|----------|-------------|---------|
| **Notion** | `.notion-scroller` 内部容器 + 表格虚拟滚动 | scrollIntoView 锚点跳转 |
| **Confluence** | `#content` 区域内滚动 | scrollIntoView 或 search |
| **Gmail** | 邮件列表 / 邮件正文各有独立滚动区 | scrollIntoView 目标邮件元素 |
| **Google Docs** | `.kix-appview-editor` 内部滚动 | scrollIntoView |
| **普通长页面** | 页面级滚动 | `scroll(direction=down)` 即可 |
