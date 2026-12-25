# 十米体感游戏 SDK

本仓库公开提供 iOS 和 Android SDK 二进制包、SHA-256 校验文件和接入说明。两端独立管理版本。GitHub 自动生成的 Source code 压缩包只包含本仓库的说明文件。

| 平台 | 版本说明 | 下载 | 校验 |
| --- | --- | --- | --- |
| iOS | [SMH5Game 2.0.9](https://github.com/10mplatform/MotionBrowserSDK-Releases/releases/tag/ios-2.0.9) | [XCFramework 与 Podspec](https://github.com/10mplatform/MotionBrowserSDK-Releases/releases/download/ios-2.0.9/SMH5Game-2.0.9.xcframework.zip) | [SHA-256](https://github.com/10mplatform/MotionBrowserSDK-Releases/releases/download/ios-2.0.9/ios-SHA256SUMS.txt) |
| Android | [tenmeter 2.0.11](https://github.com/10mplatform/MotionBrowserSDK-Releases/releases/tag/android-2.0.11) | [本地 Maven 包（推荐）](https://github.com/10mplatform/MotionBrowserSDK-Releases/releases/download/android-2.0.11/tenmeter-2.0.11-maven.zip) · [单独 AAR](https://github.com/10mplatform/MotionBrowserSDK-Releases/releases/download/android-2.0.11/tenmeter-2.0.11.aar) | [SHA-256](https://github.com/10mplatform/MotionBrowserSDK-Releases/releases/download/android-2.0.11/android-SHA256SUMS.txt) |

## 2026-12-25 更新

- 两端支持后台配置的网页请求头（`headKey` 配合 `headValue`，兼容旧字段 `headKeyValue`）。游戏内重定向时保留未重新指定的显示及体感设置。
- Android 按渠道和账号隔离收藏及历史记录，改进游戏包校验和加载失败处理。宿主可调用 `closeGameActivity()` 退出游戏。
- iOS 新增手表重力输入和用户资料刷新接口。下载式游戏可通过可选回调通知宿主切换虚拟按键、更新游戏状态或结算热量。

## iOS 2.0.9

最低支持 iOS 15。包含 arm64 真机和 arm64、x86_64 模拟器框架。下载式游戏在首次加载失败、超时或网页进程退出时可重试。切换账号后请使用新账号重新加载游戏。

先移除旧版依赖，解压 `SMH5Game-2.0.9.xcframework.zip`，以下方式任选一种。

- **Xcode** 将 `SMH5Game.xcframework` 加入 App Target，在 Frameworks, Libraries, and Embedded Content 中选择 Embed & Sign。框架内已包含资源包。
- **本地 CocoaPods** 将压缩包内容解压到与 Podfile 同级的 `Vendor/SMH5Game` 文件夹，确保 `SMH5Game.podspec` 和 `SMH5Game.xcframework` 并列。将原依赖改为 `pod 'SMH5Game', :path => 'Vendor/SMH5Game'`，执行 `pod install` 后从 workspace 构建。

### iOS 手表输入

已有接入可继续使用 `movePlayer`。需要重力方向控制时，在注册渠道后检查 `watchSteeringEnabled`，按需开启，并通过 `moveWatchPlayer:moveX:moveY:speed:gravityX:gravityY:gravityZ:` 传入每帧数据。同一帧只调用一个输入接口。更换渠道后请重新确认开关状态，手表断开时将 `isWatchConnected` 设为 `NO`。

## Android 2.0.11

升级后，SDK 会优先校验并复用旧版保留的游戏压缩包。若旧包缺失或损坏，首次进入该游戏需要联网重新下载。

SDK 清单声明 minSdk 19，宿主还需满足依赖库的最低系统要求。先移除旧版 SDK，以下方式任选一种。

- **本地 Maven（推荐）** 解压 `tenmeter-2.0.11-maven.zip` 到 Android 工程根目录。将 `maven { url = uri("$rootDir/tenmeter-maven") }` 加入项目的依赖仓库列表，保留 Google Maven 和 Maven Central。应用模块使用 `implementation("com.tenmeter.smlibrary:tenmeter:2.0.11")`。如仍配置旧私服，请将本地仓库排在它前面。
- **单独 AAR** 已有完整依赖的项目可使用 `tenmeter-2.0.11.aar` 替换旧文件，并更新本地文件引用。单独 AAR 不会自动解析 POM 依赖。

### Android 手表输入

沿用 `SMGameClient.getInstance().movePlayer(1, moveX, moveY, speed)` 传入在线游戏的体感数据。断开时调用 `setConnect(false)`。两端均由宿主负责设备连接与数据解析，接入包不含手表厂商的蓝牙库。

## 校验与回归

下载对应平台的校验文件，在下载目录执行 `shasum -a 256 文件名`，与清单中同名文件的结果比对。接入方需将新版依赖打进宿主 App 并重新分发，已安装的旧版 App 不会自动更新 SDK。

1. 从原生大厅直开游戏，进入游戏内商店或成就页，分别尝试关闭键和「… → 返回」。两种操作均应一次返回宿主页面。
2. 从网页体感中心进入游戏，切换页面后关闭，应回到大厅。再按返回键不应重新打开已退出的游戏。
3. 在体感游戏内跳转、切换横竖屏和前后台，检查体感是否正常恢复。连续进出游戏，检查退出后声音与传感器是否停止。
4. 在下载过程中退出游戏再进入，确认能够继续加载。模拟网络中断后恢复连接，点击重试，确认能进入游戏。
5. 首次进入和重新打开同一款游戏，检查开场广告是否遮挡游戏，以及游戏画面和操作是否正常。
6. 如使用自定义请求头，检查首次加载、刷新和跳转。接入手表的应用还需检查持续倾斜、换向、回正及断开重连。

## 历史版本

- [iOS 2.0.8](https://github.com/10mplatform/MotionBrowserSDK-Releases/releases/tag/ios-2.0.8) · [Android 2.0.10](https://github.com/10mplatform/MotionBrowserSDK-Releases/releases/tag/android-2.0.10)
- [iOS 2.0.7](https://github.com/10mplatform/MotionBrowserSDK-Releases/releases/tag/ios-2.0.7) · [Android 2.0.9](https://github.com/10mplatform/MotionBrowserSDK-Releases/releases/tag/android-2.0.9)
- [iOS 2.0.6](https://github.com/10mplatform/MotionBrowserSDK-Releases/releases/tag/ios-2.0.6) · [Android 2.0.8](https://github.com/10mplatform/MotionBrowserSDK-Releases/releases/tag/android-2.0.8)
