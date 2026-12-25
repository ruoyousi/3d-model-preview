# 3D 模型预览器（Toy Horse Preview）

纯静态的浏览器端 3D 模型预览页面，基于 Three.js（`lib/` 内本地化依赖，无 CDN 依赖），支持轨道控制、光照、模型切换与多视角取景。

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

## 许可证

本项目代码采用 [MIT](./LICENSE) 许可证。`lib/` 下的 Three.js 及其 addons 为 MIT 许可（Copyright © 2010-2024 three.js authors）。
