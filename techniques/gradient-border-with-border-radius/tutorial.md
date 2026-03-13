# 全尺寸的带圆角的渐变边框

## 问题背景

在过往，想使用纯 CSS 实现纯粹的、内部透明的渐变边框，是一件非常困难的事情。这个效果有几个核心难点：

1. 边框带渐变色
2. 边框支持设置 `border-radius`
3. 内部支持透明

## 解决方案：使用 mask 和 background-clip

### 核心思路

通过结合 `background-clip` 和 `mask` 两个核心属性，我们可以实现完美的带圆角渐变边框。

### 关键技术点

#### 1. mask-composite

`mask-composite` 属性指定了将应用于同一元素的多个蒙版图像相互合成的方式。我们使用 `-webkit-mask-composite: xor` 来实现图形轮廓的精确裁剪。

#### 2. background-clip

`background-clip: content-box` 可以改变元素背景的绘制规则，使背景从内容区域开始绘制，而不是从边框区域。

### 完整实现代码

```css
div {
  position: relative;
  width: 140px;
  height: 80px;
  border-radius: 100px; 
  background: conic-gradient(#ff00fa, #fe3, #0f3, #ff00fa);
  padding: 1px;
  -webkit-mask: 
    linear-gradient(#fff 0 100%) content-box,
    linear-gradient(#fff 0 100%);
  -webkit-mask-composite: xor;
}
```

通过控制 `padding: 1px` 来控制元素的边框宽度，这样我们就得到了一个 `1px` 宽度的带圆角的渐变边框，并且内部是镂空的。

### 浏览器兼容性

- 需要支持 `-webkit-mask` 和 `-webkit-mask-composite`
- 现代浏览器（Chrome、Safari）支持良好
- Firefox 支持可能需要前缀或有差异

### 相关资源

- [CodePen Demo -- 纯 CSS 实现带圆角的渐变边框！](https://codepen.io/Chokcoco/pen/JjqJqZR)
- [奇妙的 CSS MASK](https://github.com/chokcoco/iCSS/issues/80)
- [高阶切图技巧！基于单张图片的任意颜色转换](https://github.com/chokcoco/iCSS/issues/189)