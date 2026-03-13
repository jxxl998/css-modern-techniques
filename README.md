# CSS Modern Techniques

这是一个收集现代 CSS 技巧和演示的项目，旨在展示最新的 CSS 特性和创新用法。

## 目录结构

```
css-modern-techniques/
├── README.md
└── techniques/
    ├── anchor-positioning/                 # Anchor Positioning 锚点定位
    │   ├── README.md
    │   ├── tutorial.md
    │   └── demo.html
    └── gradient-border-with-border-radius/ # 带圆角的渐变边框
        ├── README.md
        ├── tutorial.md
        └── demo.html
```

## 当前包含的技巧

### 1. Anchor Positioning (锚点定位)
- **来源**: [浏览器原生「磁吸」效果！Anchor Positioning 锚点定位神器解析](https://github.com/chokcoco/iCSS/issues/275)
- **特性**: Chrome 125+ 支持的新 CSS 特性
- **用途**: 允许元素基于其他锚点元素进行定位，无需 JavaScript 计算

### 2. Gradient Border with Border Radius (带圆角的渐变边框)
- **来源**: [全尺寸的带圆角的渐变边框](https://github.com/chokcoco/iCSS/issues/266)
- **特性**: 使用 `mask` 和 `background-clip` 实现
- **用途**: 创建内部透明、支持圆角的渐变边框

## 使用方法

每个技巧目录包含：
- `tutorial.md`: 详细的技术说明和原理
- `demo.html`: 可交互的演示文件
- `README.md`: 简要介绍

## 贡献

欢迎添加更多现代 CSS 技巧！按照现有结构创建新的技巧目录即可。