# 图表高清导出工具

单文件 Web 应用，自动识别 HTML 页面中的图表（Canvas/SVG/HTML）并导出为高清 PNG/SVG/PDF。

## Core Value

用户粘贴任意包含图表的 HTML 页面 → 工具自动识别所有图表 → 一键导出高清图片。
唯一不可妥协的能力：**图表识别的准确性和导出的保真度。**

## Context

- **现状:** 1285 行单文件（change.html），功能可用但未打磨
- **技术栈:** 浏览器原生 API，零本地依赖，html2canvas CDN
- **Git:** 刚初始化
- **目标:** 打造成图表导出的 go-to 工具

## Requirements

### Validated

- ✓ 文件拖放上传 HTML — 已实现
- ✓ HTML 源码粘贴解析 — 已实现
- ✓ Canvas 图表识别（Chart.js / 原生）— 已实现
- ✓ SVG 图表识别（D3.js / 内联）— 已实现
- ✓ HTML 数据卡片识别 — 已实现
- ✓ 4 种导出样式预设（学术/原版/灰阶/透明）— 已实现
- ✓ 多倍率 PNG 导出（2×/4×/6×）— 已实现
- ✓ SVG 矢量文件导出 — 已实现
- ✓ Canvas 三级降级策略（Chart.js resize → 原生 → 手动缩放）— 已实现
- ✓ iframe sandbox 安全渲染 — 已实现
- ✓ Toast 提示系统 — 已实现

### Active

- [ ] **CHART-01**: 支持 ECharts (WebGL/Canvas 混合) 识别和导出
- [ ] **CHART-02**: 支持 Plotly 图表识别
- [ ] **CHART-03**: WebGL Canvas 的像素读取（当前默认失败）
- [ ] **UI-01**: 响应式布局（移动端可操作）
- [ ] **UI-02**: 暗色模式支持
- [ ] **UI-03**: 拖放多文件批量上传
- [ ] **UI-04**: 键盘快捷键（Ctrl+Enter 已有，补全其他）
- [ ] **PERF-01**: 批量导出并发处理（Promise.all 替代串行）
- [ ] **PERF-02**: 大文件（>1MB HTML）流式处理
- [ ] **PERF-03**: 导出进度条改进（显示文件名和百分比）
- [ ] **TEST-01**: 核心识别逻辑的单元测试
- [ ] **TEST-02**: 导出引擎的回归测试
- [ ] **TEST-03**: 跨浏览器兼容性测试
- [ ] **RELI-01**: 跨域图片的 CORS 代理方案
- [ ] **RELI-02**: Google Fonts 离线内联/缓存
- [ ] **RELI-03**: SVG 外部 CSS 内联增强
- [ ] **RELI-04**: CDN 资源的离线 fallback

### Out of Scope

- 服务端渲染导出 — 保持纯浏览器方案
- 视频/动画导出 — 工具定位为静态图表
- 图表编辑/修改功能 — 只导出不做编辑
- 用户账号/云端存储 — 纯本地工具

## Key Decisions

| Decision | Rationale | Outcome |
|----------|-----------|---------|
| 保持单文件架构 | 浏览器直接打开，零门槛 | — Pending |
| 零本地依赖 | 不需要 node_modules | — Pending |
| 不做服务端 | 隐私优先，所有数据留在本地 | — Pending |
| GSD 三标准默认启用 | Conventional Commits + DDSE + SDD | ✅ 已配置 |

## Evolution

This document evolves at phase transitions and milestone boundaries.

**After each phase transition** (via `/gsd-transition`):
1. Requirements invalidated? → Move to Out of Scope with reason
2. Requirements validated? → Move to Validated with phase reference
3. New requirements emerged? → Add to Active
4. Decisions to log? → Add to Key Decisions
5. "What This Is" still accurate? → Update if drifted

**After each milestone** (via `/gsd-complete-milestone`):
1. Full review of all sections
2. Core Value check — still the right priority?
3. Audit Out of Scope — reasons still valid?
4. Update Context with current state

---
*Last updated: 2026-05-21 after initialization*
