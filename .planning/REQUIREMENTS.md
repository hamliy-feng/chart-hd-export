# Requirements — 图表高清导出工具

## v1 Requirements

### 图表识别增强 (CHART)
- [ ] **CHART-01**: ECharts (Canvas/WebGL 混合) 图表识别和导出 — 支持 `echarts.init` 创建的图表实例，正确获取 ECharts 渲染的 Canvas 像素数据
- [ ] **CHART-02**: Plotly 图表识别 — 支持 `Plotly.newPlot` 创建的图表，处理 Plotly 多层 Canvas/SVG 结构

### UI/UX 优化 (UI)
- [ ] **UI-01**: 响应式布局 — 移动端（320px+）可正常操作上传、选择、导出全流程
- [ ] **UI-03**: 拖放多文件批量上传 — 同时上传多个 HTML 文件，独立处理每个文件

### 健壮性 (RELI)
- [ ] **RELI-01**: 跨域图片 CORS 代理 — 提供可选的 CORS 代理方案，让含跨域图片的页面也能导出
- [ ] **RELI-04**: CDN 离线 fallback — html2canvas 等 CDN 资源离线时的优雅降级提示

## v2 Requirements (后续)

- [ ] **CHART-03**: WebGL Canvas 像素读取
- [ ] **UI-02**: 暗色模式支持
- [ ] **UI-04**: 键盘快捷键补全
- [ ] **PERF-01**: 批量导出并发处理
- [ ] **PERF-02**: 大文件（>1MB HTML）流式处理
- [ ] **PERF-03**: 导出进度条改进
- [ ] **RELI-02**: Google Fonts 离线内联/缓存
- [ ] **RELI-03**: SVG 外部 CSS 内联增强

## v3 Requirements (后续)

- [ ] **TEST-01**: 核心识别逻辑单元测试
- [ ] **TEST-02**: 导出引擎回归测试
- [ ] **TEST-03**: 跨浏览器兼容性测试

## Traceability

| REQ-ID | Phase | Status |
|--------|-------|--------|
| CHART-01 | 1 | pending |
| CHART-02 | 1 | pending |
| RELI-01 | 2 | pending |
| RELI-04 | 2 | pending |
| UI-01 | 3 | pending |
| UI-03 | 3 | pending |

---
*Last updated: 2026-05-21*
