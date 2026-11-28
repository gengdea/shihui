[README.md](https://github.com/user-attachments/files/35550296/README.md)
# 拾惠 · Shihui

拾惠是一个 Windows 桌面比价工具。你可以比较商品报价、运费、质量和预计到手时间，查看已有的价格记录，设定目标价，或者用 AI 整理当前商品的购买信息。

## 快速开始

需要 Windows 10/11 x64、Node.js 22.12 或更高版本及 npm。以下命令在包含 `package.json` 的项目根目录执行。

```powershell
npm ci
npm start
```

Electron 首次运行会下载对应平台的运行程序。打开应用后，先创建本地账号，再从首页搜索商品。演示数据无需配置 API Key 或安装 Python。开发时可以使用 `npm run dev`，热更新服务只监听本机。

## 数据来源

| 功能 | 数据现状 |
| --- | --- |
| 搜索和报价 | 默认提供带标记的演示数据。京东可选真实采集。其他平台当前主要提供演示数据和平台搜索链接。 |
| 市场热榜、价格异动、首页推荐 | 使用演示市场数据，包含品类示意图。 |
| 价格历史 | 演示商品使用样例。真实商品的历史从本机首次记录开始积累，两种来源分别计算。 |
| 关注提醒 | 拾惠在前台或托盘运行期间检查本机最近一次取得的报价。从托盘退出后停止检查。 |
| AI 助手和简报 | 默认使用本地演示逻辑。配置自己的模型服务后可生成在线回答。 |

找到真实报价时，价格比较和目标价以真实报价计算。演示价格用于体验功能。真实价格会因地区、账号、优惠券和会员条件而变化，下单时以平台显示为准。

### 启用京东真实采集

1. 安装 Python 3.10 或更高版本。
2. 在项目目录运行 `npm run python:setup`，也可双击 `安装京东采集器.bat`。安装过程会下载 Python 依赖和浏览器组件。
3. 重启拾惠，在「设置 → 数据源 → 京东」登录并将模式设为「自动」。升级后若看到登录失效，请在当前拾惠账号下重新登录京东。

采集器在本机运行，只处理京东页面可见报价及产品信息。未安装、未登录、页面变化或平台要求验证时，应用会提示原因。演示与真实来源分别标记。

## AI 与数据隐私

在「设置 → AI」填写模型、服务地址和你自己的 API Key。默认入口为 DeepSeek，也支持 OpenAI 兼容的自定义服务。远程地址使用 HTTPS，本机回环服务支持 HTTP。更换服务地址时需为新地址填写 Key。

- API Key 保存在本机，由 Electron `safeStorage` 加密。系统加密不可用时应用会提示。设置页只显示是否已保存，不会回填密钥原文。
- 本地账号、设置、关注列表和价格记录位于 `%APPDATA%\Shihui`。密码使用带盐哈希。备份数据库前请完全退出应用。
- 使用在线 AI 时，提问和本次回答所需的商品上下文会发送给你配置的模型服务。京东登录态用于本机访问京东，按拾惠本地账号隔离。
- 提交问题时，仅提供复现步骤和脱敏日志。API Key、Cookie、个人数据库和本地截图产物请留在本机。

## 验证与打包

```powershell
npm run typecheck
npm test
npm run build
npm run smoke
npm run smoke:security
npm run dist:win
```

`npm run smoke` 需要先构建，并以临时账号验证桌面主流程。`npm run smoke:security` 使用本机模拟模型验证 Key、账号、数据与价格隔离。京东采集器离线测试可运行 `python -m unittest discover -s python -p 'test_*.py'`。`npm run dist:win` 生成 Windows NSIS 安装包到 `release/`。安装包默认不包含签名证书。

```text
src/       React 界面、页面状态和本地演示逻辑
electron/  Electron 主进程、SQLite、窗口、数据源和模型请求
shared/    类型、品类、报价链接和算法设置
python/    可选的京东采集器
scripts/   构建、安装和本地验证
docs/      数据源与接口说明
```

数据适配器约定见 [API 契约](docs/API-CONTRACT.md)。

发布源码时，以包含本页与 `package.json` 的目录作为仓库根。构建产物、安装包和本机数据由 `.gitignore` 排除。发布 Windows 安装包时，请用准备提交的同一份源码重新构建。

## 素材与许可

项目代码使用 MIT 许可证，见 [LICENSE](LICENSE)。渲染层构建会生成 `dist/THIRD-PARTY-NOTICES.md`，记录随前端分发的依赖许可。品类示意图说明见 [素材文档](src/assets/banners/README.md)。从电商页面下载的图片仅供本机调试，通过 `src/assets/products/` 排除在 Git 提交和发布构建外。拥有使用权限时，可以在开发环境中设置 `VITE_SHIHUI_LOCAL_PRODUCT_IMAGES=1` 预览。平台品牌、商品和平台返回的素材遵循各自权利人的使用条件。
