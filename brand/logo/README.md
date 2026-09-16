# WorldPilot WP Logo · 方案 1

本套素材采用已确认的第一张 WP 字母标。图形直接追踪选中图的轮廓；字标使用产品已有的 Inter SemiBold，并转为路径。所有 SVG 都是真实矢量，不含嵌入位图。

## 文件

| 目录 | 用途 |
| --- | --- |
| `svg/worldpilot-mark-dark.svg` | 黑色、炭灰背景上的钛银独立标识 |
| `svg/worldpilot-mark-light.svg` | 白色、冷白背景上的深钢蓝独立标识 |
| `svg/worldpilot-lockup-*.svg` | 图形在左、WorldPilot 在右的横版组合 |
| `svg/worldpilot-stacked-*.svg` | 图形在上、字标在下的组合 |
| `svg/worldpilot-square-*.svg` | 带留白的透明正方形图标 |
| `svg/worldpilot-favicon.svg` | 随系统明暗模式变色的浏览器图标 |
| `png/dark/`、`png/light/` | 明暗背景用的透明 PNG |
| `png/black/`、`png/white/` | 单黑、反白版本 |
| `app-icons/` | 128 / 256 / 512 / 1024px 应用图标及 ICO |
| `integration/brand.css` | 复用同一 SVG 的主题接入示例 |
| `WorldPilot_WP_Logo_Preview.png` | 明暗、横版和小尺寸素材总览 |
| `sources/` | 选中图的局部、二值轮廓、自动追踪记录与字标字体 |
| `validation.json` | 文件哈希、尺寸、几何一致性与轮廓比对记录 |

独立标识 PNG 的画布宽度为 16、20、24、25、28、32、48、64、128、256、512、1024px；横版及上下组合另有 512、1024px 宽版本。

## 使用

- 深色图形 `#c4d0dc`，浅色图形 `#344b61`。组合字标分别为 `#edf2f6`、`#141515`。
- 导航中采用 28×25px 容器，`contain` 等比居中，搭配已有 17px WorldPilot 字标。
- 常规产品导航优先使用 24px 及以上宽度；16px 留作浏览器标签等空间受限场景。
- 标志四周留出至少一个主笔画宽度的空间。缩放时保持比例，不拉伸，不给图形添加边框。
- 主题切换只改变颜色，不替换轮廓。产品现有钛银蒙版可保留轻微金属表面效果。
- 横版和上下组合的字标已转为路径，无需安装字体。若需要修改字标文字，可参考 `sources/Inter-SemiBold.ttf`；其授权见 `licenses/Inter-OFL-1.1.txt`。

## 本轮接入

新版产品 HTML 已替换导航 Logo，并在组件套件的设计基础中展示标识与小尺寸示例。当前动态图册的页头也复用相同 SVG。此包的 favicon 和应用图标为独立接入素材，不会自动修改真实 DSH 安装包或已发布官网。

已检查矢量路径、透明通道、明暗几何一致性和原生尺寸渲染。产品构建与离线资源一致性另见代码包中的 Logo 检查记录；浏览器视觉预览仍受当前环境限制。
