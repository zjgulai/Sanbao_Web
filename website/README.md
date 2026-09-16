# WorldPilot 官网最终版

这是可直接打开的完整官网与可编辑源代码，无需安装前端依赖。

## 打开与构建

- 直接打开根目录的 `index.html` 即可预览。
- 修改 `src/` 下的源代码或 `assets/` 图片后，在本目录运行 `python3 build.py`，重新生成独立的 `index.html`。需要 Python 3，不使用第三方库。
- 如需通过本地网页地址预览，在本目录运行 `python3 -m http.server 8000`，然后访问 `http://localhost:8000`。
- 静态托管时上传生成的 `index.html` 即可，样式、脚本、业务数据和图片均已内嵌。

## 文件说明

| 文件 | 用途 |
| --- | --- |
| `index.html` | 可直接打开、分享或静态部署的最终单文件网页 |
| `src/index.template.html` | 页面结构及构建占位符 |
| `src/styles.css` | 页面样式、响应式布局与动效 |
| `src/app.js` | 语言、明暗模式、图谱、员工轮播及弹窗交互 |
| `src/data/business.json` | 业务场景与数字员工等原始业务数据 |
| `src/data/en.json` | 英文界面译文 |
| `assets/favicon.svg` | 网站图标 |
| `assets/dsh-reference.jpg` | 原版 DSH 内嵌图片 |
| `assets/earth-texture.png` | 原版地球纹理图片 |
| `build.py` | 将独立源文件与图片重新内嵌到最终 HTML |

## 本版设计与行为

- 固定钛银主色，已移除主色筛选入口及蓝、绿两套品牌主色。
- 明暗模式独立切换，保留简体中文与 English。
- 保留原来的彩色网状知识图谱和动效；图谱中的业务分类颜色不属于品牌主色选项。
- 保留 50 位数字员工的自动轮播、交互与详情展示。
- 保留已有业务内容与功能边界；代码包没有新增后端服务或安装包。

请编辑 `src/` 与 `assets/` 后再构建，避免直接修改 `index.html` 后被下一次构建覆盖。模板中的 `{{WORLD_PILOT_...}}` 是构建占位符，应保留。
