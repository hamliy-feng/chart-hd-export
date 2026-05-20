---
last_mapped_commit: null
mapped_at: 2026-05-21
---

# Stack

- **Runtime:** 浏览器（无服务端）
- **Languages:** HTML5, CSS3, Vanilla JavaScript (ES6+)
- **Chart Libraries (detected, not bundled):** Chart.js, D3.js, 原生 Canvas API
- **External CDN:** html2canvas v1.4.1 (懒加载)
- **Build Tools:** 无
- **Package Manager:** 无
- **Dependencies:** 零本地依赖

## Architecture Decision

选择单文件架构的原因：工具定位是轻量图表导出，无状态管理需求，所有逻辑在浏览器端运行。不需要构建步骤或包管理器。
