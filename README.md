# 电池桥 BatteryBridge 1.0

WebView 外壳 + 原生 `BatteryManager` / `PowerManager` 数据桥，把手机真实的电池数据实时渲染到一个网页仪表盘上。

## 版本信息

| 项 | 值 |
| --- | --- |
| 应用名 | 电池桥（BatteryBridge） |
| 版本 | 1.0 |
| versionCode | 1 |
| 包名 | `com.batterybridge` |
| 文件 | `battery-bridge-1.0-release.apk` |
| 大小 | 38,980 字节（约 38 KB） |
| 构建时间 | 2026-12-13 |
| SHA-256 | `BED2E77A1AF1AEA007B8D992753EC6A9898834CB2B9972A5D923E694F9F94C52` |

构建环境：JDK 17 · Gradle 8.9 · AGP 8.7.3 · compileSdk / targetSdk 35 · minSdk 24（Android 7.0）。

权限：`INTERNET`、`ACCESS_NETWORK_STATE`（WebView 需要），无危险权限，不用 root。

## 下载

Release 附件：<https://github.com/LeoHwang74/battery-bridge/releases/download/v1.0/battery-bridge-1.0-release.apk>

仓库内同一份文件：[battery-bridge-1.0-release.apk](battery-bridge-1.0-release.apk)

## 功能

- 2 秒采样一次系统电池广播，状态变化（插拔、跳变）时立即推送
- 页面通过注入的 `NativeBridge` 取数：`snapshot()` 拿完整快照，`appInfo()` 拿应用自身信息
- 展示电量、充放电状态、插头类型、温度、电压、电流、功率、电量计、能量、健康度、电芯类型、整机热状态、省电模式
- 由滚动历史推算电量变化速率（%/小时）与充满 / 耗尽预计时间，不依赖猜测的电池容量
- 设备信息：机型、品牌、ABI、Android 版本、安全补丁、分辨率与刷新率、内存、存储、开机时长、时区
- 180 个采样点的走势图（约 6 分钟）

## 安装

```bash
adb install -r battery-bridge-1.0-release.apk
```

手机端也可直接打开上面的 Release 链接安装，需允许「安装未知来源应用」。

## 注意

- release 包沿用 debug keystore 签名，只适合自用；上架需换成自有签名。
- 与 debug 包共存：debug 包名是 `com.batterybridge.debug`，release 是 `com.batterybridge`。
- 电流负值表示放电；部分机型厂商占位值（0 / 1 / 2 / -1）会被判为无读数。
- 历史记录仅保存在内存中，退出即清空，不写文件、不联网。