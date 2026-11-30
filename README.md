# Novel

供 5 寸阅读器下载的公开小说配置和加密内容。

- `catalog.json`：小说列表、作者、标签、价格、合集关系、密文路径与校验值。
- `books/`：每篇正式版密文与单独的前 2000 字试读密文。每篇正式版使用独立 AES-256-GCM 密钥。
- 目录中的 `previewKey` 仅解密独立试读版本，允许公开；正式内容密钥和 CDKey 签名私钥均不在此仓库。

设备的在线书库基地址：

```text
https://raw.githubusercontent.com/ryg4cw4csg-create/Novel/main/
```

配置直链：https://raw.githubusercontent.com/ryg4cw4csg-create/Novel/main/catalog.json

此仓库由阅读器项目的 `tools/build-novel-library.mjs` 生成内容，使用时上传整个 `catalog.json` 和 `books/`，不得上传供应商 App 密钥或原文。
