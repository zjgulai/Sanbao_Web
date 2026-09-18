# WorldPilot

WorldPilot 官网、102 位数字员工头像素材与 WP Logo 设计资源。

## 仓库结构

- `website/`：可直接打开和静态部署的官网，以及可编辑源代码。
- `digital-employees/`：102 位数字员工的明暗主题头像、尺寸变体、清单和接入示例。
- `brand/logo/`：WP Logo 的 SVG、PNG、应用图标、设计源文件和接入示例。

## 官网构建

官网无需安装前端依赖。编辑 `website/src/` 或 `website/assets/` 后运行：

```bash
cd website
python3 build.py
```

生成后的 `website/index.html` 可直接打开或部署到静态托管服务。

## 许可证

Logo Kit 中的 Inter 字体依据 SIL Open Font License 1.1 分发，详见
`brand/logo/licenses/Inter-OFL-1.1.txt`。除文件中明确注明的第三方素材外，
本仓库未附加通用开源许可证。
