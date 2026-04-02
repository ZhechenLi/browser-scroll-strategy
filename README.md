# browser-scroll-strategy

Cursor / Codex **Agent Skill**：在浏览器 MCP 中处理嵌套滚动容器（Notion、Confluence、Gmail 等 SPA）的通用方案。

## 解决什么问题

许多现代 Web 应用的滚动不在 `<body>` 上，而是在内部 `div` 容器中。直接用 `scroll(direction=down)` 或键盘 `PageDown` 无法滚动内容。本 skill 提供一套基于 `scrollIntoView` + 元素锚点的可靠方案。

## 安装

```bash
git clone https://github.com/ZhechenLi/browser-scroll-strategy.git ~/.cursor/skills/browser-scroll-strategy
```

或作为项目级 skill：

```bash
mkdir -p .cursor/skills
git clone https://github.com/ZhechenLi/browser-scroll-strategy.git .cursor/skills/browser-scroll-strategy
```

## 许可

Apache 2.0
