# 开发者工具助手

一个面向日常开发调试的 Chrome 扩展（Manifest V3），把内容对比、cURL 调试、MySQL 建表代码生成和图标处理等常用能力集中在一个弹窗中。所有工具均在浏览器本地运行，无需后端服务。

`Manifest V3` · `Chrome / Edge` · `React + Ant Design` · `CodeMirror` · `Vite`

## 功能总览

<p align="center">
  <img src="docs/screenshots/popup.png" alt="开发者工具助手工具面板" width="360">
</p>

| 工具 | 说明 |
| --- | --- |
| 内容对比 | 并排对比两段文本，支持多种文件格式与忽略规则 |
| cURL 参数对比 | 解析两条 cURL 命令，按 URL、方法、Header、参数逐项对比 |
| cURL 参数解析 | 拆解 cURL 请求，编辑参数/Header，并可直接发起请求 |
| SQL 代码生成器 | 由 MySQL 建表语句生成 Java CRUD 代码与 Mock 数据 |
| Logo 图标处理 | 裁剪、旋转、缩放图片，批量导出多尺寸扩展图标 |

## 功能详解

### 内容对比

![内容对比](docs/screenshots/diff.png)

- 支持纯文本、JSON、Markdown、SQL、XML、YAML、Properties、JavaScript、TypeScript、HTML、CSS、Python、Java 共 13 种格式，并可自动检测。
- 左右并排编辑，支持加载示例、交换两侧内容、一键清空。
- 可忽略空白、换行、缩进和大小写差异。
- 对比结果按行号对齐，统计新增、删除、修改数量，并在行内高亮字符级差异。
- 适合配置文件 diff、接口报文核对、代码片段比对等场景。

### cURL 参数对比

![cURL 参数对比](docs/screenshots/curl-compare.png)

- 粘贴左侧 A、右侧 B 两条 cURL 命令，自动解析请求地址、请求方法、Header、Cookie 以及 Query/Body 参数。
- 实时标记命令是否有效，汇总总参数、相同、修改、仅 A 有、仅 B 有等数量。
- 按“请求地址 / 请求方法 / 请求头 / 请求参数”分组展示差异；Cookie、嵌套 JSON 等复合字段可展开查看。
- 支持“只看差异”、加载示例、清空和重新对比。
- 纯本地解析，不会发出真实请求。

### cURL 参数解析

![cURL 参数解析](docs/screenshots/curl-parse.png)

- 解析请求方式、域名、路径、Query 参数、Body 参数和请求头，并统计输入字符数与字节数。
- 支持 URL 参数解码、请求参数与 Header 表格化展示、搜索过滤。
- Header 可新增、编辑，参数修改后可一键“应用更改”重新生成 cURL 命令。
- 请求体支持 JSON 美化、压缩、过滤空值、复制。
- 可直接发送请求：由后台 Service Worker 执行，展示响应状态、耗时、响应头与响应体。

### SQL 代码生成器

![SQL 代码生成器](docs/screenshots/sql-generator.png)

- 输入 MySQL `CREATE TABLE` 语句，支持一次解析多张表，识别字段、类型、注释和主键。
- 按表生成 Entity、Mapper、Mapper XML、Service、ServiceImpl、Controller 全套代码。
- 生成配置包括：包名、作者、Lombok、MyBatis-Plus、日期类型、ID 策略（数据库自增 / 手动输入 / 雪花算法）、注释、Swagger、参数校验、Mock 数据。
- 高级选项支持 Mock 条数与语言/地区、乐观锁字段（`@Version`）、逻辑删除字段（`@TableLogic`）。
- 代码预览提供文件树、深色/浅色主题、默认/宽屏布局、自动换行、复制、单文件下载与打包下载。
- 附带 Mock 数据预览和表结构信息面板，内置多表建表示例。

### Logo 图标处理

![Logo 图标处理](docs/screenshots/logo-processor.png)

- 点击或拖拽上传 PNG、JPG、WEBP、GIF 图片，在画布中完成编辑。
- 支持缩放、任意角度旋转、左转/右转 90°、水平/垂直翻转，以及撤销、重做、重置、删除。
- 裁剪比例支持自由、1:1、4:3、16:9；裁剪形状支持方形、圆形、圆角；位置与尺寸可精确调整。
- 导出格式支持 PNG、JPEG、WebP，可设置透明背景或自定义背景色。
- 自动预览 16×16、32×32、48×48、128×128 及自定义尺寸图标，一键打包下载 ZIP。

## 安装

1. 下载或克隆本项目到本地。
2. 打开 Chrome 的 `chrome://extensions/`（Edge 为 `edge://extensions/`）。
3. 打开右上角“开发者模式”。
4. 点击“加载已解压的扩展程序”，选择包含 `manifest.json` 的项目根目录。
5. 将“开发者工具助手”固定到工具栏，点击图标即可使用。

## 使用

点击扩展图标打开工具面板，选择任意工具后会在新标签页中打开独立工作区。各工具页面之间互不影响，可同时打开多个标签页使用。

## 目录结构

```text
browser-plugin-develop-tools/
├── manifest.json              # 扩展清单（Manifest V3）
├── background.js              # 后台 Service Worker：打开工具页、代理请求
├── popup.html                 # 工具栏弹窗入口
├── diff.html                  # 内容对比
├── curl.html                  # cURL 参数对比
├── curl-parse.html            # cURL 参数解析
├── sql.html                   # SQL 代码生成器
├── logo.html                  # Logo 图标处理
├── assets/                    # 构建产物（JS / CSS / Worker / 语法高亮）
├── icons/                     # 扩展图标
├── codicon.ttf                # 图标字体
└── docs/screenshots/          # README 功能截图
```

## 实现说明

- 基于 Manifest V3，`background.js` 作为 Service Worker 负责打开各工具页面，并执行“cURL 参数解析”中发起的网络请求。
- 工具页面由 React + Ant Design 构建，代码编辑器使用 CodeMirror，构建产物通过 Vite 输出到 `assets/`，页面通过哈希文件名加载，无外部 CDN 依赖。
- 当前仓库保存的是构建后的静态文件，未包含源码与构建脚本；二次开发后重新构建并替换入口 HTML 与 `assets/` 即可。

## 权限与隐私

- `permissions` 为空，未申请存储、Cookie、历史记录等额外权限。
- `host_permissions` 为 `<all_urls>`，仅用于“cURL 参数解析”向用户填写的任意地址发起请求。如果不需要该功能，可以移除该权限，“内容对比”“cURL 参数对比”“SQL 代码生成器”“Logo 图标处理”仍可正常使用。
- 文本、cURL 命令、建表语句和图片均在本地浏览器中处理，不会上传到任何服务器；只有用户主动点击“请求”时，才会访问对应的目标地址。
- 扩展不包含统计、埋点或远程配置。

## 浏览器兼容性

- Chrome 88+ / Edge 88+（Manifest V3）。
- 需要支持 ES Modules、Canvas 和 Web Worker 的现代浏览器。

## 常见问题

**加载扩展时提示清单文件无效？**

请确认选择的是包含 `manifest.json` 的项目根目录，而不是 `assets/` 或 `docs/` 子目录。

**点击工具没有反应？**

在扩展管理页确认扩展已启用，并重新加载扩展；工具页面由后台 Service Worker 创建，若 Service Worker 被禁用会导致无法打开。

**“请求”发送失败？**

请求由扩展后台发起，不受页面同源策略限制，但仍受目标服务器访问控制、网络连通性和证书影响。需要登录态的接口请自行在 Header 中补充 `Authorization` 或 Cookie。

**为什么下载的是 ZIP？**

Logo 图标处理会按 16/32/48/128 及自定义尺寸批量导出，统一打包为 ZIP 便于直接放入扩展目录。

**输入内容刷新后会保留吗？**

不会。工具未申请存储权限，刷新或关闭页面后输入内容会清空。
