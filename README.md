# 三爷 CAN 控制台 - 云端更新源
三爷APP 的固件与自身更新源。APP 读取 main 分支的 manifest.json 获取固件和最新版本。

文件（均在仓库根目录）：
- manifest.json  版本清单，APP 只读这个文件
- sanye-console-v3.0.apk  APP 安装包
- P4can-universal-noreboot.C6.zh-CN.OTA.REV3.X.bin  C6 固件

更新固件：把新 bin 放根目录，算 sha256，改 manifest.json 的 firmware 项，提交。
更新APP：把新 APK 放根目录，递增 versionCode，改 app 段，提交。

注意：C5 与 C6 固件不通用，混刷会导致无热点。当前固件为 C6 版。
仓库须为公开，否则 APP 无法匿名读取 raw 地址。
