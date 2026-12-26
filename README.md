# 3D 模型预览器（Toy Horse Preview）

纯静态的浏览器端 3D 模型预览页面，基于 Three.js（`lib/` 内本地化依赖，无 CDN 依赖），支持轨道控制、光照、模型切换与多视角取景。

在线版（网页）：<https://3d-model-preview.cd-ii.com> —— 因模型授权不明，线上不含 `3d-models/*.glb`，打开后点左上角「打开模型...」或把 `.glb` / `.gltf` / `.obj` 拖进页面即可预览。

## 目录结构

```
3d-model-preview/
├── index.html                  # 页面结构与样式、渲染逻辑
├── 3d-models/                  # 模型与缩略图（*.glb 不入库，见下）
│   ├── front.jpg / back.jpg / left.jpg   # 视角缩略图
│   └── *.glb                   # 模型文件（需自行准备）
└── lib/
    ├── three.core.js / three.module.js
    ├── loaders/GLTFLoader.js
    ├── controls/OrbitControls.js
    ├── libs/meshopt_decoder.module.js
    └── utils/BufferGeometryUtils.js
```

## 本地运行

页面使用 ES Module 与 `fetch` 读取模型，**不能双击 `index.html` 打开**，需启动静态服务器：

```bash
npx http-server -p 8000
# 或
python -m http.server 8000
```

然后访问 <http://127.0.0.1:8000/>。

## 关于模型文件（重要）

本仓库**不包含** `3d-models/*.glb`：

- 这些 glb 的 glTF 元数据里没有 `copyright` / `license` 字段（`asset.generator` 仅为 `gltfpack`），来源与授权无法追溯；
- 为避免公开分发未经授权的第三方模型，`.gitignore` 已排除 `3d-models/*.glb`。

如需运行预览，请自备自有或已获授权的 glb 模型放入 `3d-models/`，并在 `index.html` 中按原有模型列表配置文件名。

## 在线部署（Cloudflare Workers）

线上地址：<https://3d-model-preview.cd-ii.com>（备用 <https://3d-model-preview.yxming99.workers.dev>）

纯静态站点，用 Cloudflare Workers「静态资源」托管，自定义域由 Workers 自动创建 DNS 记录并签发证书。**不要用 Cloudflare Pages 的自定义域**：Pages 需要 Zone.DNS 编辑权限（普通 wrangler OAuth 令牌没有）。

### 关键约束：被 git 忽略的文件不能上线

`3d-models/*.glb` 在 `.gitignore` 中（授权无法追溯），因此**不能把项目根目录直接当 assets 目录**——那样会把约 70 MB 的模型一起传上去。这里用部署暂存目录 `dist/`，只复制 **git 跟踪的文件**，忽略项永远不会进入产物：

```powershell
cd D:\opensource\3d-model-preview
$files = git ls-files | Where-Object { $_ -match '^(index\.html|lib/|3d-models/)' }
if (Test-Path dist) { Remove-Item -LiteralPath dist -Recurse -Force }
foreach ($f in $files) {
  $dst = Join-Path (Join-Path $PWD 'dist') $f
  New-Item -ItemType Directory -Force -Path (Split-Path $dst) | Out-Null
  Copy-Item -LiteralPath (Join-Path $PWD $f) -Destination $dst -Force
}
```

`dist/` 已加入 `.gitignore`。产物固定为 13 个文件：`index.html`、`3d-models/` 三张视角缩略图、`lib/` 下 9 个 Three.js 文件。

### 部署配置

`wrangler.toml`（项目根目录）：

```toml
name = "3d-model-preview"
compatibility_date = "2025-12-01"
workers_dev = true

routes = [
  { pattern = "3d-model-preview.cd-ii.com", custom_domain = true }
]

[assets]
directory = "./dist"
```

- `routes` 必须写在 `[assets]` 之前，否则会被 TOML 归入 assets 字段并报 `Unexpected fields`；
- 纯静态资源 Worker 不写 `main` 入口，只声明 `[assets]`。

### 部署步骤

```powershell
# 1. 认证（二选一）
npx wrangler login
# 或用环境变量
$env:CLOUDFLARE_API_TOKEN  = "<Cloudflare API token>"
$env:CLOUDFLARE_ACCOUNT_ID = "<account id>"

# 2. 生成部署暂存目录（见上一节脚本），然后在项目根目录部署
npx wrangler deploy
```

成功输出 `https://3d-model-preview.yxming99.workers.dev` 与 `3d-model-preview.cd-ii.com (custom domain)`，本次上传 13 个文件。

### 部署后核对

```powershell
Resolve-DnsName 3d-model-preview.cd-ii.com -Server 1.1.1.1     # Cloudflare 代理 A 记录
curl.exe -I https://3d-model-preview.cd-ii.com/                 # 200 text/html
curl.exe -I https://3d-model-preview.cd-ii.com/3d-models/front.jpg   # 200 image/jpeg
curl.exe -I https://3d-model-preview.cd-ii.com/3d-models/toy-horse-figurine.glb   # 必须 404：模型未上线
```

- `/index.html` 307 跳转 `/` 属正常；自定义域刚生效时首次访问可能 500，重试即 200；
- 线上无内置模型，页面显示「尚未装载模型」空态，点左上角「打开模型...」或拖入本地文件即可正常预览，其余 UI（视图切换、显示设置、模型信息）均可用。

## 许可证

本项目代码采用 [MIT](./LICENSE) 许可证。`lib/` 下的 Three.js 及其 addons 为 MIT 许可（Copyright © 2010-2024 three.js authors）。
