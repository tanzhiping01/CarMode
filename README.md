<p align="center">
  <img src="assets/icon.png" width="96" alt="CarMode">
</p>

<h1 align="center">CarMode</h1>

<p align="center">不用车机，不用盒子。一台手机，直接跑原厂车联。</p>

<p align="center">
  <a href="docs/compatibility.md"><img src="https://img.shields.io/badge/platform-iOS%2016.4%2B%20%7C%20Android%2013%2B-blue" alt="platform"></a>
  <a href="CHANGELOG.md"><img src="https://img.shields.io/badge/version-iOS%203.0%20%C2%B7%20Android%203.0-green" alt="version"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-GPL--3.0-orange" alt="license"></a>
  <a href="https://github.com/tanzhiping01/CarMode/releases/latest"><img src="https://img.shields.io/github/v/release/tanzhiping01/CarMode?label=%E4%B8%8B%E8%BD%BD&color=brightgreen" alt="下载"></a>
</p>

<p align="center"><sub>本仓库提供安装包直链下载与完整说明文档，源码未公开。</sub></p>

CarMode 在手机端直接调用系统自带的**原厂车联**能力，把车联画面送到三个地方：手机自己的屏幕、同一局域网内的**车机浏览器**、以及支持无线 CarPlay 的**车机大屏**。

它不做屏幕镜像，也不模拟车机桌面——显示的是手机原厂车联输出的真实画面。

## 四个使用场景

| 场景 | 做法 |
| --- | --- |
| **没有车机** | 手机自己当车机，直接在手机屏幕上用车联界面 |
| **车机装不了软件** | 用车机自带浏览器当显示屏，车机上不装任何东西 |
| **原车不支持手机互联** | 手机跑车联，浏览器负责显示，绕开原车限制 |
| **原车只有无线 CarPlay** | 3.0 起安卓手机也能连：手机按 CarPlay 协议把画面送进车机，车机以为接的是一台 iPhone |

## 功能

| 能力 | 说明 |
| --- | --- |
| 本机显示 | 手机屏幕直接显示原厂车联界面，支持单指触控 |
| 浏览器无线投屏 | 2.0 新增。同一局域网内，车机浏览器打开地址即可接收，无需在车机安装任何应用 |
| **无线 CarPlay 输出** | **3.0 新增（Android）**。手机与车机蓝牙配对后，按无线 CarPlay 协议把画面送进车机，车机端不用装任何东西 |
| 触控回传 | 在车机屏幕上点击，操作的是手机里的车联界面 |
| 音频输出 | 车机端播放互联音频与导航播报；浏览器限制自动播放时可手动开启声音 |
| 全无线 | 不占用蓝牙通道，蓝牙仍由原厂车联组件处理 |
| 画质自适应 | 按接收端窗口尺寸重新适配车联分辨率（2.5 起，3.0 继续沿用） |

## 截图

**手机端** — 首页显示连接状态与访问地址，点「开始连接」后等浏览器接入；设置里可改车联来源、输出方式、解码方式与画面参数。

<p align="center">
  <img src="assets/screenshots/01-home.jpg" width="240" alt="首页：未连接">
  <img src="assets/screenshots/02-waiting.jpg" width="240" alt="等待浏览器接入">
  <img src="assets/screenshots/03-settings.jpg" width="240" alt="设置">
</p>

<p align="center"><sub>首页（未连接） · 等待浏览器接入 · 设置</sub></p>

**连接后的车联界面** — 左侧功能栏、中间导航、右侧音乐与快捷卡片，都是车联组件输出的真实画面，点屏幕就是在操作它。

![车联界面](assets/screenshots/04-headunit-map.jpg)

**应用列表** — 车联界面自带的应用抽屉，装着地图、音乐、电话这些。

![应用列表](assets/screenshots/05-headunit-apps.jpg)

> 截图取自实际设备（vivo 手机，车联来源 vivo Jovi InCar）。界面细节随版本与机型不同。

## 支持设备

| 平台 | 版本 | 系统要求 | 安装包 |
| --- | --- | --- | --- |
| iPhone / iPad | 3.0 (build 19) | iOS **16.4 及以上**，arm64 | [CarMode-3.0-ios.ipa](releases/CarMode-3.0-ios.ipa) · 4.6 MB |
| Android | 3.0（versionCode 165） | **Android 13 及以上**（API 33），arm64-v8a | [CarMode-3.0-android.apk](releases/CarMode-3.0-android.apk) · 8.1 MB |

> 两个平台的系统门槛都写死在安装包里：iOS 最低 16.4，Android 最低 API 33（对应 Android 13）。低于这个版本装不上，不是配置问题。

已支持手机品牌：

- **苹果**：iPhone（走系统 CarPlay 组件）
- **安卓**：小米 / Redmi、OPPO / 一加 / realme、vivo / iQOO、荣耀、三星

> 前提是手机本身具备原厂车联组件（CarPlay / 厂商车联服务）。CarMode 不创造车联能力，只负责接收与转发。

## 下载

**[→ 打开下载页 Releases](https://github.com/tanzhiping01/CarMode/releases/latest)**

| 文件 | 用途 | 大小 |
| --- | --- | --- |
| [CarMode-3.0-ios.ipa](https://github.com/tanzhiping01/CarMode/releases/download/v3.0/CarMode-3.0-ios.ipa) | iPhone / iPad 安装包（需自签或 TrollStore） | 4.6 MB |
| [CarMode-3.0-android.apk](https://github.com/tanzhiping01/CarMode/releases/download/v3.0/CarMode-3.0-android.apk) | Android 安装包 | 8.1 MB |
| [CarMode-Install-Guide.pdf](https://github.com/tanzhiping01/CarMode/releases/download/v3.0/CarMode-Install-Guide.pdf) | 图文安装教程（2.0 时期整理，签名与安装步骤仍适用；仓库内名为 `CarMode-安装教程.pdf`） | 4.7 MB |

仓库内 [`releases/`](releases) 目录有同样的文件，Release 打不开时可以从这里取。**旧版本（iOS 2.5 / Android 2.0）仍在 [v2.5 Release](https://github.com/tanzhiping01/CarMode/releases/tag/v2.5)，链接不会失效。**

校验值（SHA-256），下载后可自行核对：

```
d74992378ef5d01c99f6085e18415a428713569aa16f747bece082fb719f2916  CarMode-3.0-android.apk
cf9065178513803c1eba8cb7fd4793d39c2661c52e396c6f17d5c791f66500b5  CarMode-3.0-ios.ipa
656f5288becb2555368b08cd7b19c7af6677fbe4cdd3fba52cf3652a98f99bae  CarMode-安装教程.pdf
```

**装之前先看两件事**

- iOS 端未上架 App Store，需要自签（Sideloadly / AltStore / 爱思助手）或用 TrollStore，签名过期后要重新装
- Android 端为侧载包，安装时系统会提示「未知来源」与「Play 保护机制」，允许后继续即可

## 快速开始

**iOS**

1. 下载 [CarMode-3.0-ios.ipa](releases/CarMode-3.0-ios.ipa)
2. 用 TrollStore 安装，或用 Sideloadly / AltStore / 爱思助手自签安装
3. 首次启动授予局域网权限

详见 [iOS 安装说明](docs/install-ios.md)

**Android**

1. 下载 [CarMode-3.0-android.apk](releases/CarMode-3.0-android.apk)
2. 允许「安装未知来源应用」后安装
3. 首次启动按提示授予通知、蓝牙与附近设备权限

详见 [Android 安装说明](docs/install-android.md)

**投到车机浏览器**

1. 手机与车机连同一个 Wi-Fi（或手机开热点，车机连热点）
2. 手机上把「输出方式」设为**车机浏览器**，首页会出现访问地址，形如 `http://192.168.x.x:8787`
3. 车机浏览器打开该地址，点「开始连接」（手机或车机页面上点都行）→ 画面出现在车机上

详见 [浏览器投屏说明](docs/browser-projection.md)

**投到无线 CarPlay 车机（Android 3.0）**

1. 手机蓝牙与车机完成配对（先在系统设置里配对，配对不等于已连接）
2. CarMode 首页点「开始连接」，输出方式选**无线 CarPlay**
3. 同时在车机上打开无线 CarPlay，按提示确认
4. 手机弹出 WLAN 连接提示时确认，或手动点选车机热点 → 车机大屏出现车联画面

详见 [无线 CarPlay 说明](docs/wireless-carplay.md)

## 工作原理

```
原厂车联组件 ──H.264 / Opus──▶ CarMode（手机）
                                   │
        ┌──────────────────────────┴──────────────────────────┐
        │                                                     │
  浏览器通道                                            无线 CarPlay 通道
  WebRTC DataChannel · TCP 8787                         蓝牙 iAP2 交换连接信息
  DTLS-SRTP 加密                                        车机热点 · AirPlay 传输
        │                                                     │
        ▼                                                     ▼
  浏览器（车机 / 平板 / 电脑）                        支持无线 CarPlay 的车机
  触控事件 ──▶ 回传手机                              触控事件 ──▶ 回传手机
```

- 视频为 H.264，音频为 Opus，经 RTP 打包后在 WebRTC DataChannel 上传输
- 手机端监听 TCP **8787**，**第一个接入的浏览器自动成为本次唯一接收端**，后来的页面不能抢占
- 触控采用单指事件回传，车机屏幕点击即操作手机侧车联界面
- **无云中转、无 STUN / TURN 服务器**，全部流量在同一局域网内
- 音视频经 DTLS-SRTP 加密；HTTP 页面、接入凭据与会话信令为局域网明文，建议在可信热点下使用
- 无线 CarPlay 通道由蓝牙先交换连接信息（iAP2），随后手机加入车机热点，画面按 AirPlay 协议送到车机；链路同样是手机与车机直连，不经过服务器

## 隐私

不注册账号、不接广告与统计 SDK、不读取通讯录与相册、不申请定位权限。车联画面与音频只在本机与局域网内处理，不上传云端。

完整说明见应用内「隐私与权限说明」（`设置 → 关于`），或看 [隐私摘要](docs/privacy.md)。

## 已知限制

- iOS 端为侧载应用，**签名过期后需要重新签名安装**（自签通常 7 天，TrollStore 不受此限）
- 仅支持 **arm64** 设备
- 同一时间只允许**一个浏览器**接收；换接收端需先在手机结束投屏
- 手机必须存在原厂车联组件，缺组件的机型无法使用
- **无线 CarPlay 输出只有 Android 3.0 提供**，且要求车机本身支持**无线** CarPlay（只支持有线 CarPlay 的车机不行）
- 无线 CarPlay 需要手机与车机先完成蓝牙配对；车机若已连着别的 iPhone，要先在车机上断开
- 部分车机浏览器不支持自动播放，需要手动点一次「开启声音」
- 局域网质量决定延迟；跨网段、AP 隔离、企业网络通常会连不上

## 关于本仓库

本仓库是 CarMode 的**发布与文档仓库**：托管安装包、安装说明、兼容性列表、常见问题与更新记录。

安装包同时放在 [Releases](https://github.com/tanzhiping01/CarMode/releases/latest) 和仓库内 [`releases/`](releases) 目录，两处文件完全一致，直接下载即可，不需要注册或跳转。iOS 端因未上架 App Store，需要自行签名安装。

应用程序由独立开发者维护。**源码未公开**，本仓库分发的是预编译安装包，不是源码工程；应用随包声明 GPL-3.0，若后续公开源码，将在此仓库同步。

- 遇到问题：[提交 Issue](https://github.com/tanzhiping01/CarMode/issues)
- 想知道某机型能不能用：[机型支持登记](https://github.com/tanzhiping01/CarMode/issues/new?template=device_report.yml)

## 许可

应用随包声明 **GNU General Public License v3.0**，本仓库沿用同一许可，见 [LICENSE](LICENSE)。

第三方组件（AndroidX、Guava、Kotlin、WebRTC、JMuxer）遵循各自许可，完整清单见应用内 `开源许可` 页面。

## 免责声明

CarMode 与 Apple、Google 及任何汽车 / 两轮车厂商无隶属关系。CarPlay、Android Auto、各厂商车联名称与商标归各自权利人所有。

在驾驶过程中操作屏幕存在安全风险，请在停车状态下完成设置。使用本软件产生的任何后果由使用者自行承担。
