# Anchor Positioning 锚点定位教程

## 简介

从 Chrome 125 开始，支持了一个全新的 CSS 特性 - Anchor Positioning（锚点定位）。这个特性允许我们基于其它锚点元素的位置和尺寸去定位上下文，而不是传统意义上的基于父元素去进行绝对定位。

## 传统 Popover 功能的问题

在日常的前端需求开发中，我们经常需要 hover 某个具体元素，以弹出一个弹出层。传统解决方案通常会将弹出层的 DOM 插入到页面最外层的 `<body>` 容器之下，再通过实时计算位置，将该弹出层定位到被 hover 元素附近。

核心逻辑包括：
- 通过 JavaScript 获取触发元素的位置信息（getBoundingClientRect）
- 计算视口剩余空间（需考虑滚动位置、窗口尺寸等）
- 动态调整 Popover 位置（需处理边界碰撞、翻转逻辑）
- 添加 resize/scroll 事件监听器进行位置修正

这种方式强依赖于 Javascript 的计算，而全新的 CSS 特性 - Anchor Positioning 就是为了解决这个问题的。

## Anchor Positioning 核心 API

### 1. anchor-name：锚点定义

**功能**：将元素声明为定位基准点

**语法**：`anchor-name: <dashed-ident>;`

**应用场景**：触发元素、参考元素、动态定位源

```css
/* 定义触发元素为锚点 */
.trigger-btn {
  anchor-name: --menu-anchor;
}
```

### 2. position-anchor：锚点绑定

**功能**：建立元素与锚点的定位关系

**语法**：`position-anchor: <dashed-ident>;`

**注意**：需配合定位属性（position: fixed/absolute）使用

```css
.tooltip {
  position: fixed;
  position-anchor: --menu-anchor; /* 绑定到指定锚点 */
}
```

### 3. anchor()：动态定位

**功能**：根据锚点位置计算坐标

**语法**：`anchor(<anchor-name>? <anchor-side>)`

**方位参数**：
- 垂直：top/center/bottom
- 水平：left/center/right
- 组合：top-left/bottom-right 等

```css
.context-menu {
  /* 锚点右下角对齐 */
  top: anchor(--ctx-anchor bottom);
  left: anchor(--ctx-anchor right);
}

.tooltip {
  /* 水平居中于锚点 */
  left: anchor(center);
  right: anchor(center);
}
```

### 4. anchor-size()：尺寸继承

**功能**：获取锚点元素的尺寸值

**语法**：`anchor-size(<anchor-name>? <dimension>)`

**维度参数**：width/height/block/inline

```css
.popover {
  /* 继承锚点宽度 */
  width: anchor-size(width);

  /* 最小高度为锚点高度的1.5倍 */
  min-height: calc(anchor-size(height) * 1.5);
}
```

## 实战示例：实现简单 Popover

### HTML 结构

```html
<body>
  <div class="btn-a">按钮A</div>
  <div class="btn-b">按钮B</div>
  <div class="anchor">被定位元素C</div>
</body>
```

### CSS 实现

```css
.btn-a, .btn-b {
  /* 高宽各类样式 */
  padding: 10px 20px;
  background: #007bff;
  color: white;
  border: none;
  border-radius: 4px;
  cursor: pointer;
  margin: 20px;
}

.anchor {
  position: absolute;
  background: #333;
  color: white;
  padding: 10px;
  border-radius: 4px;
  /* 方便动图演示，增加元素过渡动画，非核心代码 */
  transition: all .2s;
}

/* 将元素声明为定位基准点，命名为 --btn-a */
.btn-a {
  anchor-name: --btn-a;
}

/* 将元素声明为定位基准点，命名为 --btn-b */
.btn-b {
  anchor-name: --btn-b;
}

/* 当元素被 hover 的时候，改变 C 元素的样式 */
.btn-a:hover ~ .anchor {
  /* 锚点绑定，建立元素与锚点的定位关系 */
  position-anchor: --btn-a;
  /* 基于新的锚点元素，设置元素的 left\top 属性 */
  left: anchor(--btn-a center);
  top: anchor(--btn-a bottom);
  /* 利用 transform 轻微调整定位，非核心代码 */
  transform: translate(-50%, 5px);
}

/* 同理，与上面做的事情一致，只是在 hover 按钮 B 时，重新设定锚点元素 */
.btn-b:hover ~ .anchor {
  position-anchor: --btn-b;
  left: anchor(--btn-b center);
  top: anchor(--btn-b bottom);
  transform: translate(-50%, 5px);
}
```

## 锚点定位的候补位置

传统的 Popover 组件一般都有智能边界处理功能，当元素在滚动过程中，如果原本 Popover 弹窗被遮挡，会自动进行位置移动，将弹窗重新调整到可视区域。

CSS 的 Anchor Positioning 同样支持这种智能边界处理，在锚点定位中，我们称之为候补位置。

### @position-try 规则

`@position-try` 用于定义一个备选定位策略（一组定位规则），可以在多个元素中复用。

```css
/* 语法示例：*/
@position-try --strategy-name {
  /* 具体的定位规则 */
  top: anchor(bottom);
  left: anchor(left);
}
```

**关键点**：
- 命名策略：每个 `@position-try` 规则需要唯一名称（如 `--tooltip-below`）
- 独立作用域：策略内部的定位规则独立于元素自身的样式，仅在被调用时生效

### position-try-fallbacks 属性

`position-try-fallbacks` 用于在元素上指定备选定位策略的优先级顺序。浏览器会按顺序尝试这些策略，直到找到第一个可用的位置。

```css
/* 语法示例：*/
.element {
  position-try-fallbacks: --strategy1, --strategy2, --strategy3;
}
```

**关键点**：
- 顺序敏感：浏览器按列表顺序尝试策略，第一个可行的策略会被应用
- 动态回退：如果所有策略均不可行，元素会回退到默认定位（或父容器约束）

### 使用锚点定位实现候补位置

#### HTML 结构

```html
<body>
  <div class="btn">Reference</div>
  <div class="anchor">Popover弹窗元素</div>
</body>
```

#### CSS 实现

```css
.btn {
  anchor-name: --btn;
  border: 1px dashed #000;
  background: #ddd;
  padding: 10px 20px;
  margin: 20px;
}

.anchor {
  position: absolute;
  position-anchor: --btn;
  left: anchor(--btn center);
  top: anchor(--btn bottom);
  transform: translate(-50%, 5px);
  /* 引入候补规则 */
  position-try-fallbacks: --position-bottom;
}

@position-try --position-bottom {
  left: anchor(--btn center);
  bottom: anchor(--btn top);
  top: unset;
  margin-bottom: 10px;
}
```

这样，在滚动页面的过程中，如果弹窗 popover 有超出视窗，候补规则会自动生效。

## 总结

Anchor Positioning 锚点定位是一个非常强大的 CSS 新特性，它让我们能够：

1. **摆脱 JavaScript 依赖**：不再需要复杂的 JavaScript 计算来实现精确定位
2. **简化代码**：用几行 CSS 代码就能实现复杂的定位逻辑
3. **智能边界处理**：通过候补位置机制自动处理边界情况
4. **更好的性能**：CSS 原生实现比 JavaScript 计算更高效

## 参考资料

- [MDN - Anchor Positioning](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_anchor_positioning)
- [MDN - Anchor Positioning @position try](https://developer.mozilla.org/en-US/docs/Web/CSS/@position-try)
- [抢先体验！超强大的 Anchor Positioning 锚点定位](https://github.com/chokcoco/iCSS/issues/239)