# BatteryBridge (电池桥) 1.1

English | [中文](#电池桥-batterybridge-11)

A WebView shell plus a native `BatteryManager` / `PowerManager` data bridge that renders the phone's real battery data onto a web dashboard in real time.

## Version info

| Item | Value |
| --- | --- |
| App name | 电池桥 (BatteryBridge) |
| Version | 1.1 |
| versionCode | 2 |
| Package | `com.batterybridge` |
| File | `battery-bridge-1.1-release.apk` |
| Size | 38,912 bytes (~38 KB) |
| Build date | 2026-12-15 |
| SHA-256 | `62F1EDB308196210517041407B2509EB1BA880973B5B3109A45756B9C934AB5E` |

Build environment: JDK 17 · Gradle 8.9 · AGP 8.7.3 · compileSdk / targetSdk 35 · minSdk 24 (Android 7.0).
Permissions: `INTERNET`, `ACCESS_NETWORK_STATE` (required by WebView). No dangerous permissions, no root.

## What's new in 1.1

- The ETA block now shows **正在预估** while the charge / discharge rate is still being sampled (instead of "样本不足，稍等十几秒" or "电量变化不明显"). Once an estimate is available it still shows "xx 分钟后充满 / 耗尽".
- The "充电状态" (charging status) row no longer appends "（是）/（否）"; it now shows the plain status: 充电中 / 放电中 / 已充满 / 未充电.
- 1.1 installs directly over 1.0 (same signing key, versionCode 2); no uninstall is needed.

## Download

Release asset: <https://github.com/LeoHwang74/battery-bridge/releases/download/v1.1/battery-bridge-1.1-release.apk>
Same file in this repo: [battery-bridge-1.1-release.apk](battery-bridge-1.1-release.apk)

## Features

- Samples the system battery broadcast every 2 seconds, and pushes immediately on state changes (plug / unplug, sudden jumps).
- The page pulls data through the injected `NativeBridge`: `snapshot()` returns a full snapshot, `appInfo()` returns the app's own metadata.
- Shows level, charging / discharging state, plug type, temperature, voltage, current, power, charge counter, energy, health, cell technology, device thermal status, and battery saver mode.
- Derives the charge rate (% per hour) and the estimated time to full / empty from rolling history, without relying on a guessed battery capacity.
- Device info: model, brand, ABI, Android version, security patch, resolution and refresh rate, memory, storage, uptime, time zone.
- Trend chart over 180 samples (roughly 6 minutes).

## Install

```bash
adb install -r battery-bridge-1.1-release.apk
```

You can also open the Release link above on the phone and install directly; allow "install unknown apps" first.

## Notes

- The release build is signed with the debug keystore, so it is meant for personal use; publishing it requires switching to your own signing key.
- Coexists with the debug build: the debug package is `com.batterybridge.debug`, the release package is `com.batterybridge`.
- A negative current means discharging; vendor placeholder values (0 / 1 / 2 / -1) on some models are treated as no reading.
- History is kept in memory only and cleared on exit; no files are written and nothing goes over the network.

---

# 电池桥 BatteryBridge 1.1

WebView 外壳 + 原生 `BatteryManager` / `PowerManager` 数据桥，把手机真实的电池数据实时渲染到一个网页仪表盘上。

## 版本信息

| 项 | 值 |
| --- | --- |
| 应用名 | 电池桥（BatteryBridge） |
| 版本 | 1.1 |
| versionCode | 2 |
| 包名 | `com.batterybridge` |
| 文件 | `battery-bridge-1.1-release.apk` |
| 大小 | 38,912 字节（约 38 KB） |
| 构建时间 | 2026-12-15 |
| SHA-256 | `62F1EDB308196210517041407B2509EB1BA880973B5B3109A45756B9C934AB5E` |

构建环境：JDK 17 · Gradle 8.9 · AGP 8.7.3 · compileSdk / targetSdk 35 · minSdk 24（Android 7.0）。
权限：`INTERNET`、`ACCESS_NETWORK_STATE`（WebView 需要），无危险权限，不用 root。

## 1.1 更新内容

- 「预计」在速率采样阶段显示 **正在预估**（不再显示「样本不足，稍等十几秒」「电量变化不明显」）；估算出结果后仍显示「xx 分钟后充满 / 耗尽」。
- 「充电状态」一行去掉了「（是）/（否）」后缀，直接显示 充电中 / 放电中 / 已充满 / 未充电。
- 1.1 可直接覆盖安装 1.0（同一签名，versionCode 2），无需先卸载。

## 下载

Release 附件：<https://github.com/LeoHwang74/battery-bridge/releases/download/v1.1/battery-bridge-1.1-release.apk>
仓库内同一份文件：[battery-bridge-1.1-release.apk](battery-bridge-1.1-release.apk)

## 功能

- 2 秒采样一次系统电池广播，状态变化（插拔、跳变）时立即推送
- 页面通过注入的 `NativeBridge` 取数：`snapshot()` 拿完整快照，`appInfo()` 拿应用自身信息
- 展示电量、充放电状态、插头类型、温度、电压、电流、功率、电量计、能量、健康度、电芯类型、整机热状态、省电模式
- 由滚动历史推算电量变化速率（%/小时）与充满 / 耗尽预计时间，不依赖猜测的电池容量
- 设备信息：机型、品牌、ABI、Android 版本、安全补丁、分辨率与刷新率、内存、存储、开机时长、时区
- 180 个采样点的走势图（约 6 分钟）

## 安装

```bash
adb install -r battery-bridge-1.1-release.apk
```

手机端也可直接打开上面的 Release 链接安装，需允许「安装未知来源应用」。

## 注意

- release 包沿用 debug keystore 签名，只适合自用；上架需换成自有签名。
- 与 debug 包共存：debug 包名是 `com.batterybridge.debug`，release 是 `com.batterybridge`。
- 电流负值表示放电；部分机型厂商占位值（0 / 1 / 2 / -1）会被判为无读数。
- 历史记录仅保存在内存中，退出即清空，不写文件、不联网。
