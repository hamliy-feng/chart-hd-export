---
last_mapped_commit: null
mapped_at: 2026-05-21
---

# Architecture

## 组件结构

```
change.html (1285 lines)
├── <style> (CSS, ~200 lines)
│   ├── CSS 变量系统 (:root, ~15 个变量)
│   ├── 布局 (header / sidebar / preview-area)
│   ├── 组件样式 (upload-zone, chart-list, style-grid, export-grid)
│   └── 状态样式 (toast, loading, progress, empty-state)
│
├── <body> (HTML, ~200 lines)
│   ├── header — 标题栏
│   ├── sidebar — 左侧控制面板
│   │   ├── upload-zone — 文件拖放上传
│   │   ├── paste-area — HTML 源码粘贴
│   │   ├── detect-status — 识别状态
│   │   ├── chart-list — 图表列表（多选）
│   │   ├── style-section — 样式预设（4 种）
│   │   ├── export-section — 导出控制（倍率 + PNG/SVG 按钮）
│   │   └── limits-section — 已知限制
│   └── preview-area — 右侧预览区
│       ├── iframe-wrap — iframe 渲染预览
│       └── export-previews — 导出预览卡片
│
└── <script> (JS, ~870 lines)
    ├── state — 全局状态管理
    ├── 文件处理 — FileReader + 拖放
    ├── 注入引擎 — injectHelperScript (iframe 注入)
    ├── 渲染等待 — waitForRender (轮询 + fallback)
    ├── 图表识别 — detectCharts (Canvas/SVG/HTML)
    ├── 样式控制 — applyStyleToIframe (4 预设)
    ├── 导出引擎
    │   ├── Canvas → PNG (Chart.js resize / 原生 / 缩放)
    │   ├── SVG → PNG (序列化 → Image → Canvas)
    │   ├── HTML → PNG (html2canvas)
    │   └── SVG 文件导出 (XMLSerializer)
    └── 工具函数 — downloadDataUrl, showToast 等
```

## 数据流

```
用户上传/粘贴 HTML
  → FileReader / textarea
  → state.rawHtml
  → injectHelperScript (注入标记)
  → iframe srcdoc 渲染
  → waitForRender (轮询 __exporterReady)
  → detectCharts (querySelector canvas/svg)
  → state.detectedCharts
  → renderChartList + generatePreviews (UI 更新)
  → 用户选择 → 导出
      ├── Canvas: toDataURL → download
      ├── SVG: XMLSerializer → Image → Canvas → download
      └── HTML: html2canvas → toDataURL → download
```

## 安全模型

- iframe `sandbox="allow-scripts allow-same-origin"` 隔离渲染
- Canvas 跨域污染检测 (tainted canvas → 错误提示)
- 无外部数据提交（纯本地处理）
