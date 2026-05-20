# 图表高清导出工具

单文件 Web 应用，将 ECharts/Chart.js 等图表导出为高清 PNG/SVG/PDF。

## 上次进度

- 2026-05-10：功能完成（1285 行单文件 `change.html`）
- 2026-05-21：初始化 GSD 项目结构，激活三标准集成

## 关键文件

- `change.html` — 主程序，浏览器直接打开即可
- `.planning/config.json` — GSD 配置（标准开关见 `_standards` 块）

## 运行方式

浏览器打开 `change.html`，无构建工具，无依赖。

## 注意事项

- 待 `git init`
- 输出格式：PNG（1x/2x/3x）、SVG、PDF
- Canvas/SVG/混合模式自动识别
