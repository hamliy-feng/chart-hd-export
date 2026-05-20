---
last_mapped_commit: null
mapped_at: 2026-05-21
---

# Concerns

## 安全
- iframe sandbox 属性合理，限制了不必要的权限
- Canvas 跨域污染已检测并提供用户提示

## 可靠性
- 无测试覆盖（0 tests）
- html2canvas CDN 依赖（网络不可用时 HTML 卡片导出失败）
- waitForRender 轮询有超时保护（5 秒）

## 兼容性
- XMLSerializer + encodeURIComponent 用于 SVG 序列化（主流浏览器支持）
- Chart.js resize API 依赖库版本

## 性能
- 单文件加载，首屏无延迟
- html2canvas 懒加载不影响初始加载
- 批量导出是串行的（可改为并发）

## 已知限制（代码内已记录）
- Google Fonts 离线回退
- SVG 外部 CSS 不会内联
- 跨域图片无法导出
- CDN 资源需要网络
- WebGL Canvas 不支持
