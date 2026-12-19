# 三爷 CAN 控制台 · 云端更新源

"三爷"APP 的固件与自身更新源。APP 读取本仓库 `main` 分支的 `manifest.json` 获取可用固件和最新版本；有新版会提示下载，固件下载后缓存在手机本地，连接设备热点后即可刷入。

## 四个文件分别是什么

| 文件 | 作用 |
|---|---|
| `manifest.json` | 版本清单，APP 只读这一个文件，用来判断固件和 APP 有没有新版 |
| `sanye-console-v3.0.apk` | "三爷"APP 安装包本体（v3.0） |
| `P4can-universal-noreboot.C6.zh-CN.OTA.REV3.X.bin` | P4 板 C6 固件：noreboot 3.35.3.12 中文版，REV3.X |
| `README.md` | 本说明文档 |

四个文件都平铺在仓库根目录（没有子目录），APP 的下载路径由 `manifest.json` 里的 `file` 字段指定。

## 如何更新固件（你自己改固件后用）

1. 把改好的固件 `.bin` 放进仓库**根目录**（**注意 C5/C6 不能混刷**，当前固件适配 C6 板）。
2. 计算新固件的 SHA256：
   ```
   sha256sum 你的固件.bin
   ```
3. 编辑 `manifest.json`，在 `firmware` 数组里修改对应项：
   ```json
   {
     "key": "c6noreboot",
     "label": "显示名称",
     "version": "版本号",
     "chip": "C6",
     "file": "你的固件.bin",
     "sha256": "上一步算出的哈希",
     "size": 文件大小,
     "note": "备注"
   }
   ```
4. 提交推送。APP 下次打开"固件"按钮即可看到新固件；开启自动更新后，连上热点会自动刷入。

> `sha256` 是安全校验：APP 下载后会比对，不符则拒绝刷入，防止文件损坏或刷错板子。

## 如何更新 APP 本身

1. 把新的 APK 放进仓库**根目录**。
2. 编辑 `manifest.json` 的 `app` 段：`versionCode`（必须递增）、`versionName`、`file`、`sha256`、`changelog`。
3. 提交推送。APP 启动时会检查（每天一次），发现 `versionCode` 更高会提示下载安装。

> Android 不允许 APP 静默安装，下载完成后系统会弹出安装确认，需手动点"安装"。

## 重要提醒

- **C5 与 C6 固件不通用**：混刷会导致协处理器不匹配、设备无热点。当前仓库固件为 C6 版。
- 刷机会清空设备配置，刷完需重新进 `192.168.4.1` 选车型和接线方式。
- 固件下载走 GitHub raw，国内若慢，APP 会自动尝试 jsDelivr CDN 和 ghfast 镜像。
- 仓库需为**公开**仓库，否则 raw 地址 APP 无法匿名读取。
