# 拾阅（ShiYue）

基于 [Legado](https://github.com/gedoor/legado) 与 [legado-with-MD3](https://github.com/HapeLee/legado-with-MD3) 的个人自用阅读器，支持导入 Legado 格式书源。

- 应用名：拾阅
- 包名：`io.github.ewwccx.reader`
- 签名：个人自签，证书 SHA-256 `CE47BC68EE7B6A34E07B1324747FA83115176AC58858EE65E9F52B65AB1AAFC5`
- 更新：App 内「检查更新」读取本仓库 `update-manifests` 分支的 `official.json`

## 发版流程

1. 修改 `app/version.properties` 里的版本号（例如 `1.0.0` → `1.0.1`）
2. 提交并推送到 `main`
3. GitHub → Actions → **Release APK** → Run workflow
4. 工作流会编译 core/comic 两套包、签名、创建 GitHub Release，并把更新清单推到 `update-manifests` 分支
5. 已安装的旧版在 App 内即可收到更新

所需 Secrets：`SIGNING_KEY`（keystore 的 base64）、`KEYSTORE_PASSWORD`、`KEY_ALIAS`、`KEY_PASSWORD`。

## 本地构建

```bash
# JDK 21，Android SDK 37
./gradlew assembleAppCoreRelease
```

产物在 `app/build/outputs/apk/appCore/release/`。

## 许可

GPL-3.0。本项目是 Legado 的衍生作品，保留上游版权与许可声明；若对外分发，需同时提供完整源码。
