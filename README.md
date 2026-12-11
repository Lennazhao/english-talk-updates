# 开口英语更新发布包

本目录可直接提交到仓库根目录，以供 GitHub Pages 托管。

## 要上传的文件

- `update.json`：App 检查更新时读取的公开清单。
- `releases/english-talk-v1.1.0.apk`：已签名的 Android 安装包。
- `web/english-talk-web-v1.1.0.zip`：离线网页版资源包（供留档或手工分发）。

## GitHub Pages 设置

在仓库 **Settings → Pages**：

1. Source 选 **Deploy from a branch**。
2. Branch 选发布文件所在分支（通常是 `main`）。
3. Folder 选 `/(root)`。
4. 保存后，等待 Pages 地址变为可访问。

发布后必须确认下面地址返回 JSON，而非 404：

`https://lennazhao.github.io/english-talk-updates/update.json`

## 安全规则

这个仓库和 Pages 是公开的。不要提交密码、GitHub 令牌、签名密钥（`.jks`）、学习记录或其他隐私数据。

下一次发布 APK 时：提高 `versionCode`，替换 APK，重新计算 SHA-256，并同步修改 `update.json` 中的 `versionCode`、`versionName`、`apkUrl`、`sha256` 和 `notes`。
