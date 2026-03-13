# CSS Anchor Positioning 锚点定位学习项目

本项目基于 GitHub issue [浏览器原生「磁吸」效果！Anchor Positioning 锚点定位神器解析](https://github.com/chokcoco/iCSS/issues/275) 的内容整理而成。

## 项目内容

- `anchor-positioning-tutorial.md`: 详细的 Anchor Positioning 教程文档，包含核心 API、使用方法和实战示例
- `anchor-positioning-demo.html`: 可交互的 HTML 示例，展示 Anchor Positioning 的实际效果
- 本 README 文件: 项目概述

## Anchor Positioning 简介

Anchor Positioning（锚点定位）是 Chrome 125+ 支持的全新 CSS 特性，它允许元素基于其他锚点元素的位置和尺寸进行定位，而不是传统的基于父元素定位。

### 核心优势

1. **摆脱 JavaScript 依赖**: 不再需要复杂的 JavaScript 计算来实现精确定位
2. **简化代码**: 用几行 CSS 代码就能实现复杂的定位逻辑
3. **智能边界处理**: 通过候补位置机制自动处理边界情况
4. **更好的性能**: CSS 原生实现比 JavaScript 计算更高效

### 核心 API

- `anchor-name`: 定义锚点元素
- `position-anchor`: 绑定到指定锚点
- `anchor()`: 动态计算基于锚点的位置
- `anchor-size()`: 获取锚点元素的尺寸值
- `position-try-fallbacks` 和 `@position-try`: 实现候补位置

## 浏览器支持

需要 Chrome 125+ 或支持 Anchor Positioning 的现代浏览器。

## 参考资料

- [MDN - Anchor Positioning](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_anchor_positioning)
- [iCSS 项目](https://github.com/chokcoco/iCSS)