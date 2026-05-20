---
last_mapped_commit: null
mapped_at: 2026-05-21
---

# Conventions

- **命名:** camelCase (JS), kebab-case (CSS classes, HTML ids)
- **状态管理:** 全局 `state` 对象，无框架
- **DOM 引用:** `const $ = id => document.getElementById(id)` 简化
- **注释:** `// ===== Section Name =====` 分隔代码块
- **CSS:** CSS 变量系统 (`:root`)，无预处理器
- **异步:** async/await + Promise
- **错误处理:** try/catch + showToast 用户提示

## 关键模式

- **注入模式:** helperScript 注入到 iframe 的 HTML 中等待渲染就绪
- **轮询模式:** waitForRender 用 setInterval 检测多个就绪条件
- **降级模式:** Canvas 导出从 Chart.js resize → 原生 toDataURL → 手动缩放 三级降级
