# Roadmap — 图表高清导出工具

## Overview

**3 phases** | **6 requirements** | v1 全覆盖 ✓

| # | Phase | Goal | Requirements | Success Criteria |
|---|-------|------|--------------|------------------|
| 1 | 图表识别增强 | 支持 ECharts + Plotly 识别导出 | CHART-01, CHART-02 | 3 |
| 2 | 健壮性增强 | CORS 代理 + CDN fallback | RELI-01, RELI-04 | 2 |
| 3 | UI/UX 优化 | 响应式 + 批量上传 | UI-01, UI-03 | 3 |

## Phase 1: 图表识别增强

**Goal:** 扩展图表库支持范围，覆盖国内最常用的 ECharts 和数据科学常用的 Plotly。

**Requirements:** CHART-01, CHART-02

**Success Criteria:**
1. 粘贴含 ECharts 图表的 HTML 页面 → 自动识别所有 ECharts 实例 → 导出 PNG 与实际渲染一致
2. 粘贴含 Plotly 图表的 HTML 页面 → 自动识别所有 Plotly 图表 → 导出 PNG 与实际渲染一致
3. 现有 Chart.js/SVG/HTML 识别不受影响（回归）

**UI hint:** no

## Phase 2: 健壮性增强

**Goal:** 解决实际使用中的可靠性问题——跨域图片和 CDN 不可用场景。

**Requirements:** RELI-01, RELI-04

**Success Criteria:**
1. 含跨域图片的页面提供 CORS 代理选项 → 用户可选择启用代理导出
2. CDN 资源不可用时 → 显示清晰提示，不影响其他功能使用

**UI hint:** no

## Phase 3: UI/UX 优化

**Goal:** 移动端可用 + 批量处理能力。

**Requirements:** UI-01, UI-03

**Success Criteria:**
1. 320px 宽度设备上可完成上传→选择→导出全流程，无需缩放
2. 同时拖放 3+ 个 HTML 文件 → 每个文件独立识别 → 分别预览和导出
3. 现有单文件流程不受影响

**UI hint:** yes

## Future Milestones

| Milestone | Scope |
|-----------|-------|
| v2 | CHART-03, UI-02, UI-04, PERF-01/02/03, RELI-02/03 |
| v3 | TEST-01/02/03 |

---
*Last updated: 2026-05-21*
