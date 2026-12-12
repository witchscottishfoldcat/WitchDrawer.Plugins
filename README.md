# WitchDrawer.Plugins

[WitchDrawer](https://github.com/witchscottishfoldcat/WitchDrawer) 的官方插件目录和开发示例。时钟、性能组件等扩展通过原生 WPF 按需安装。

在支持插件 API v1 的 WitchDrawer 1.4.4 或更高版本中，打开「插件中心」并刷新目录即可安装。也可以下载下方版本页面中的 ZIP，通过「安装本地插件」导入。更新已有插件时，先停用再更新，完成后重新启用。

| 插件 | 版本 | 功能 |
| --- | --- | --- |
| 桌面时钟 | [v1.2.0](https://github.com/witchscottishfoldcat/WitchDrawer.Plugins/releases/tag/witchdrawer.clock-v1.2.0) | 时间、日期与今日进度 |
| 性能监控 | [v1.1.0](https://github.com/witchscottishfoldcat/WitchDrawer.Plugins/releases/tag/witchdrawer.performance-v1.1.0) | CPU、物理内存与最近一分钟的趋势 |

## 提交插件

1. 在自己的公开 GitHub 仓库维护插件源码，发布固定版本的 Release ZIP。
2. Fork 本仓库，复制 `plugins/templates/catalog-entry.json` 到 `plugins/entries/{id}.json`，填写元数据、包地址和 SHA-256。
3. 在仓库根目录生成并检查目录：

   ```powershell
   dotnet run --project tools/PluginCatalog -- --write
   dotnet run --project tools/PluginCatalog -- --check
   ```

4. 向本仓库的 `main` 提交 PR，填写默认模板。维护者审核合并后上架。

也可以填写 [插件收录申请](https://github.com/witchscottishfoldcat/WitchDrawer.Plugins/issues/new?template=plugin-submission.yml)，由维护者审核后帮助加入目录。

[完整开发与投稿指南](plugins/README.md) 包含接口、权限说明、生命周期、资源开销要求和审核规则。插件与本体共享进程权限，启用前需要用户确认信任。

## 目录结构

桌面时钟和性能监控共用进度环与数字样式，颜色随宿主主题变化。时钟支持切换 12/24 小时制、隐藏秒数和日期，右侧显示今日进度。性能监控每 2 秒在后台采集 CPU 和物理内存占用，显示近 60 秒的趋势，停用后释放查询。两个插件均无新增第三方运行时依赖。

[浅色预览](docs/images/plugin-widgets-light.png) · [深色预览](docs/images/plugin-widgets-dark.png)

```powershell
.\tools\Pack-Plugin.ps1 -Project plugins\samples\Performance\WitchDrawer.Performance.csproj
```

| 路径 | 用途 |
| --- | --- |
| `plugins/entries/` | 经 PR 审核的插件条目 |
| `plugins/catalog.json` | 应用读取的目录，由工具生成 |
| `plugins/templates/` | 投稿条目模板 |
| `plugins/samples/Clock/` | 可打包的原生 WPF 时钟示例 |
| `plugins/samples/Performance/` | CPU/物理内存监控与轻量趋势图 |
| `plugins/samples/Shared/` | 编译进两个插件的进度环与布局源码 |
| `src/WitchDrawer.PluginSdk/` | 插件 API v1 合约 |
| `src/WitchDrawer.Native/Metrics/` | 源文件链接到性能插件的 Windows 原生采集器 |
| `tools/Pack-Plugin.ps1` | 本地打包脚本，输出 ZIP 和 SHA-256 |
| `tools/PluginCatalog/` | 无第三方依赖的目录检查工具 |

在 Windows 上安装 .NET 10 SDK 后，运行 `.\tools\Pack-Plugin.ps1` 打包时钟。目录检查可在 Windows、Linux 或 macOS 上运行。GitHub Actions 自动检查元数据和生成目录的一致性；投稿 ZIP 不会在 CI 中下载或执行。

线上目录：[catalog.json](https://raw.githubusercontent.com/witchscottishfoldcat/WitchDrawer.Plugins/main/plugins/catalog.json)。

SDK 与检查工具的 v1 合约源自 WitchDrawer 本体；维护者修改协议时应同步两仓库并保持兼容。开发示例采用与本体一致的 [软件许可证](LICENSE) 和 [文档许可证](LICENSE-DOCS)，保留原作者声明。作者自己的插件应明确各自的代码与素材许可证。
