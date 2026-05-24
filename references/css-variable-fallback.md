# CSS变量跨浏览器兼容性

## 问题背景
使用CSS变量 (`var(--color-background)`) 控制body背景色时，wkhtmltoimage 0.12.6（基于老旧WebKit）无法解析 `var()` 函数，导致截图全白。同一CSS在现代浏览器中正常工作。

## 受影响场景
- `wkhtmltoimage` 截图验证（阶段5/6的质量检查环节）
- 任何基于旧WebKit的渲染工具
- 极少数用户的陈旧浏览器

## 解决方案：双重声明技术

```css
body {
  background: #09090b;          /* 1. 简写属性——所有工具都能渲染 */
  background-color: var(--color-background);  /* 2. 单一属性——现代浏览器覆盖第一行 */
  color: var(--color-muted-foreground);
}
```

### 工作原理
| 渲染引擎 | 看到 `background: #09090b` | 看到 `background-color: var(--color-background)` | 最终背景色 |
|----------|--------------------------|------------------------------------------------|-----------|
| wkhtmltoimage (旧WebKit) | ✅ 理解 | ❌ 不认识 `var()`，忽略该声明 | **#09090b** |
| 现代浏览器 (Chrome/Firefox/Safari) | ✅ 理解 | ✅ 理解，覆盖第一行 | **CSS变量值** |

`background` 和 `background-color` 是**两个不同的CSS属性**，互不覆盖。第二行只覆盖了第一行设置的背景色部分。

## Tailwind v4 + CSS变量的特殊坑

在Tailwind v4 + Next.js 15环境中，`@theme` 块定义的CSS变量在编译时被保留。但Tailwind的utility类生成依赖 `@tailwindcss/postcss` 插件。

### 正确配置
```js
// postcss.config.mjs
export default {
  plugins: {
    '@tailwindcss/postcss': {},
  },
};
```

### 错误症状
- `pnpm build` 成功，28个页面生成
- 但 `bg-zinc-950` 等Tailwind class不存在于编译后的CSS中
- 页面上所有元素缺少Tailwind样式（flex/grid/padding等全部失效）
- body背景色可能仍是白色（如果没有hex fallback）

### 诊断方法
```bash
# 检查CSS文件大小（正常 > 30KB，异常 ~25KB）
wc -c .next/static/css/*.css

# 检查Tailwind类是否生成
cat .next/static/css/*.css | grep -c "bg-zinc-950"
# 期望: > 0 (多个引用)
# 异常: 1 (仅来自@theme定义，没有utility类)
```

## 已验证的工作方案

以下配置经AI Toolbox项目验证，在Chrome/Firefox/Safari/wkhtmltoimage中均正常：

```css
@import "tailwindcss";

:root {
  /* Light theme */
  --color-background: #ffffff;
  --color-foreground: #09090b;
  --color-card: #fafafa;
  --color-border: #e4e4e7;
  --color-muted-foreground: #71717a;
  --color-accent: #6366f1;
}

.dark {
  /* Dark theme */
  --color-background: #09090b;
  --color-foreground: #fafafa;
  --color-card: #18181b;
  --color-border: #27272a;
  --color-muted-foreground: #a1a1aa;
  --color-accent: #6366f1;
}

/* 双重声明fallback */
body {
  background: #09090b;
  background-color: var(--color-background);
  color: var(--color-muted-foreground);
  transition: background-color 0.3s ease, color 0.3s ease;
}
```

使用 `next-themes` 的 `ThemeProvider`（`attribute="class"` 模式）控制 `.dark` 类的切换。
