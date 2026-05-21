# 图表高清导出工具

单文件 Web 应用，自动识别网页中的图表并导出为高清图片。零依赖，浏览器直接打开。

**支持图表库：** ECharts · Plotly · Chart.js · D3.js · 原生 Canvas/SVG/HTML

## 快速开始

### 方式一：直接打开（推荐）

```bash
# 下载 change.html，浏览器直接打开
curl -O https://raw.githubusercontent.com/hamliy-feng/chart-hd-export/main/change.html
```

### 方式二：在线使用

访问 [GitHub Pages]() 或直接在浏览器打开 `change.html`。

## 功能

| 功能 | 说明 |
|------|------|
| **多格式输入** | 拖放 HTML 文件 / 粘贴源码 / 输入 URL（含 CORS 代理） |
| **智能识别** | 自动识别 ECharts / Plotly / Chart.js / D3.js / 原生 Canvas / SVG |
| **高清导出** | PNG（2×/4×/6×，最高 300+ DPI）· SVG 矢量 · PDF 多页 |
| **导出预设** | 学术白底 / 保留原版 / 灰阶学术 / 透明背景 |
| **暗色模式** | 一键切换，偏好记忆 |
| **响应式** | 桌面端 + 移动端（320px+）均可操作 |
| **批量处理** | 多文件上传，标签切换，并行导出 |
| **键盘快捷键** | `Ctrl+E` PNG · `Ctrl+S` SVG · `Ctrl+A` 全选 · `Ctrl+D` 暗色 · `Esc` 菜单 |

## 导出示意

```
用户上传/粘贴/输入 URL
    → iframe 安全渲染
    → 自动识别所有图表（ECharts/Plotly/Chart.js/D3.js/Canvas/SVG）
    → 选择样式 + 倍率
    → 一键导出高清 PNG / SVG / PDF
```

## 导出原理

| 图表类型 | 导出方法 | 降级策略 |
|----------|---------|---------|
| ECharts | `getDataURL({pixelRatio})` | Canvas toDataURL → 手动缩放 |
| Plotly | `Plotly.toImage({scale})` | Canvas toDataURL → SVG→Canvas |
| Chart.js | `chart.resize()` + toDataURL | Canvas toDataURL → 手动缩放 |
| 原生 Canvas | `canvas.toDataURL()` | 手动缩放 Canvas |
| SVG | XMLSerializer → Image → Canvas | — |
| HTML 卡片 | html2canvas CDN | — |

## 隐私

所有处理在浏览器本地完成，不上传任何数据到服务器。ifrane 使用 `sandbox` 属性隔离渲染。

## 限制

- WebGL 渲染的 Canvas 不支持像素读取
- 跨域图片需通过 CORS 代理
- 外部字体/样式离线时可能回退

## 开源协议

MIT License

## 开发

```bash
git clone https://github.com/hamliy-feng/chart-hd-export.git
cd chart-hd-export
# 浏览器打开 change.html 即可，无需构建
```
