# Design System Specification

## 📊 功能状态总览

> 所有功能必须标注真实状态，区分"已实现"和"UI占位"

| 功能 | 状态 | 说明 | 优先级 |
|:----|:----|:-----|:------|
| 首页Hero区 | 🟢 已实现 | 有真实数据 | P0 |
| 搜索功能 | 🟡 UI占位 | 有界面，数据从客户端索引来，无后端 | P0 |
| Newsletter | 🔴 待实现 | 需接第三方邮件服务 | P1 |
| 对比功能 | ❌ 已排除 | MVP暂不做 | P3 |

### 状态说明
- 🟢 **已实现** — 有真实数据/API/交互，可正常工作
- 🟡 **UI占位** — 界面存在，但数据是伪造的或功能未接通
- 🔴 **待实现** — 界面/功能都未开始
- ❌ **已排除** — 明确决定不做

---

## 🎨 颜色系统

### 主色
- Primary: `#6366f1` (Indigo 500)
- Primary Hover: `#818cf8` (Indigo 400)
- Primary Gradient: `#6366f1` → `#9333ea` (Indigo → Purple)

### 暗色模式 (`html.dark`, `class="dark"`)
- Background: `#09090b` (zinc-950)
- Card/Container: `#18181b` (zinc-900)
- Border: `#27272a` (zinc-800)
- Text Primary: `#fafafa` (zinc-50)
- Text Secondary: `#a1a1aa` (zinc-400)
- Text Muted: `#71717a` (zinc-500)
- Hover State: `#3f3f46` (zinc-700)

### 亮色模式 (`html.light` 或无dark类)
- Background: `#ffffff` (white)
- Card/Container: `#f4f4f5` (zinc-100)
- Border: `#e4e4e7` (zinc-200)
- Text Primary: `#18181b` (zinc-900)
- Text Secondary: `#52525b` (zinc-600)
- Text Muted: `#a1a1aa` (zinc-400)
- Hover State: `#d4d4d8` (zinc-300)

### 语义色
- Success: `#22c55e` (green-500)
- Warning: `#eab308` (yellow-500)
- Error: `#ef4444` (red-500)
- Info: `#3b82f6` (blue-500)

---

## 🔤 字体系统

### Font Family
- Sans: `Inter`, system-ui, sans-serif
- Mono: `JetBrains Mono`, monospace (for code)

### Font Sizes
| Token | Size | Weight | Usage |
|:------|:-----|:-------|:------|
| xs | 10px | 500 | Badge, meta |
| sm | 12px | 400 | Description, footer |
| base | 13px | 400 | Body text |
| md | 14px | 500 | Card titles |
| lg | 16px | 600 | Section headings |
| xl | 20px | 700 | Page titles |
| 2xl | 24px | 700 | Hero heading |
| 3xl | 32px | 800 | Hero large |

---

## 📐 间距系统

- Base unit: `4px`
- Grid: `8px` (2x base)
- Section padding: `64px` (16x)
- Card padding: `16px` (4x)
- Gap between cards: `12px` (3x)

---

## 🎯 圆角系统

| Token | Value | Usage |
|:------|:------|:------|
| sm | `6px` | Buttons, inputs |
| md | `8px` | Cards |
| lg | `12px` | Modals, large cards |
| xl | `16px` | Hero, sections |
| full | `9999px` | Badges, pills |

---

## 🌗 主题切换实现规范

> ⚠️ 重要：必须使用CSS变量 + `next-themes`，**不得**使用硬编码Tailwind色系类

```css
/* globals.css — 正确方案 */
@import "tailwindcss";

:root {
  --color-background: #ffffff;
  --color-foreground: #18181b;
  --color-card: #f4f4f5;
  --color-border: #e4e4e7;
  --color-muted: #a1a1aa;
  --color-muted-foreground: #71717a;
}

.dark {
  --color-background: #09090b;
  --color-foreground: #fafafa;
  --color-card: #18181b;
  --color-border: #27272a;
  --color-muted: #52525b;
  --color-muted-foreground: #a1a1aa;
}

@theme inline {
  --color-background: var(--color-background);
  --color-foreground: var(--color-foreground);
  --color-card: var(--color-card);
  --color-border: var(--color-border);
  --color-muted: var(--color-muted);
  --color-muted-foreground: var(--color-muted-foreground);
}

body {
  background: #09090b;  /* hex fallback for wkhtmltoimage */
  background-color: var(--color-background);
  color: var(--color-foreground);
}
```

```tsx
// 组件使用方式 — 使用CSS变量类，不用硬编码色系
<div className="bg-background text-foreground border-border" />
// ❌ 不要用：<div className="bg-zinc-950 text-zinc-50 border-zinc-800" />
```

---

## 🧩 组件定义

### Header
- Height: `64px` (h-16)
- Background: glass (transparent with blur)
- Layout: logo left, nav center, actions right
- Sticky: `sticky top-0 z-50`

### Card
- Background: `bg-card` (uses CSS var)
- Border: `border border-border`
- Radius: `rounded-xl`
- Padding: `p-4` (16px)
- Hover: `hover:-translate-y-0.5 hover:border-indigo-500/40 hover:shadow-lg`
- Transition: `duration-300`

### Button Primary
- Background: `bg-indigo-500`
- Hover: `hover:bg-indigo-400`
- Shadow: `hover:shadow-lg hover:shadow-indigo-500/25`
- Padding: `px-5 py-2.5`
- Radius: `rounded-lg`
- Text: `text-sm font-medium text-white`

### Input
- Background: `bg-card`
- Border: `border border-border`
- Focus: `focus:border-indigo-500/50 focus:ring-2 focus:ring-indigo-500/20`
- Radius: `rounded-lg`
- Padding: `px-4 py-2.5`

---

## 📄 页面清单

| 页面 | URL | 状态 | 
|:----|:----|:-----|
| 首页 | / | 🟢 已完成 |
| 工具详情 | /tools/[slug] | 🟢 已完成 |
| 文章列表 | /articles | 🟢 已完成 |
| 文章详情 | /articles/[slug] | 🟢 已完成 |
| 分类页 | /category/[slug] | 🟢 已完成 |
| 提交工具 | /submit | 🟡 UI占位(后端待实现) |
| 排行榜 | /rankings | 🟢 已完成 |
| 对比工具 | /compare | 🔴 未实现 |

---

## 🎬 动画与交互

- Hero entrance: `animate-fade-in-up`
- Section fade: `animate-fade-in`
- Card hover: scale transform (0.5px lift)
- Nav links: color transition 200ms
- Button: shadow growth on hover
- Theme toggle: no animation (instant swap)
- Loading: skeleton placeholder (if applicable)

---

## 📱 响应式断点

- Mobile: `375px` (tailwind: sm 640px)
- Tablet: `768px` (tailwind: md 768px)
- Desktop: `1024px` (tailwind: lg 1024px)
- Wide: `1440px` (tailwind: xl 1280px)

Navigation:
- Mobile: hamburger menu
- Desktop: horizontal nav

---

## 🧪 极端状态设计

| 状态 | 处理方式 |
|:----|:--------|
| 空分类（0个工具） | 显示"暂无工具，敬请期待" + 建议浏览其他分类 |
| 搜索无结果 | 显示"未找到匹配工具" + 建议换关键词 |
| 单条数据（1个工具） | 卡片正常显示，不出现布局断裂 |
| 加载中 | skeleton loading（如适用） |
| 错误/404 | 自定义404页面，返回首页按钮 |
