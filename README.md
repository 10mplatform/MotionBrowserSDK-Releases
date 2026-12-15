# 十米体感游戏 SDK

本仓库公开提供 iOS 和 Android SDK 二进制包、SHA-256 校验文件和接入说明。两端独立管理版本。GitHub 自动生成的 Source code 压缩包只包含本仓库的说明文件。

| 平台 | 版本说明 | 下载 | 校验 |
| --- | --- | --- | --- |
| iOS | [SMH5Game 2.0.7](https://github.com/10mplatform/MotionBrowserSDK-Releases/releases/tag/ios-2.0.7) | [XCFramework 与 Podspec](https://github.com/10mplatform/MotionBrowserSDK-Releases/releases/download/ios-2.0.7/SMH5Game-2.0.7.xcframework.zip) | [SHA-256](https://github.com/10mplatform/MotionBrowserSDK-Releases/releases/download/ios-2.0.7/ios-SHA256SUMS.txt) |
| Android | [tenmeter 2.0.9](https://github.com/10mplatform/MotionBrowserSDK-Releases/releases/tag/android-2.0.9) | [本地 Maven 包（推荐）](https://github.com/10mplatform/MotionBrowserSDK-Releases/releases/download/android-2.0.9/tenmeter-2.0.9-maven.zip) · [单独 AAR](https://github.com/10mplatform/MotionBrowserSDK-Releases/releases/download/android-2.0.9/tenmeter-2.0.9.aar) | [SHA-256](https://github.com/10mplatform/MotionBrowserSDK-Releases/releases/download/android-2.0.9/android-SHA256SUMS.txt) |

## 2026-12-15 更新

- 从原生大厅直开游戏，点右上角关闭键或「… → 返回」均可退出到宿主页面。游戏内跳转不再影响这两个退出入口。
- 从网页体感中心进入游戏，关闭键返回体感中心，菜单「返回」保留网页后退功能。
- 游戏内跳转丢失 `mode` 参数时保留本局体感模式。显式传入 `mode=0` 可关闭体感。
- 加强不同渠道和用户的缓存隔离，防止切换账号后旧请求覆盖当前用户。升级后，无法确认归属的旧登录缓存会重新同步。

## iOS 2.0.7

最低系统版本为 iOS 15。支持 arm64 真机与 arm64、x86_64 模拟器。修复活动入口选错游戏、收藏状态异常和下载失败后无法重试的问题。下载式游戏使用独立临时网页存储，退出后该会话的网页数据不会持久保存。

先移除旧版依赖，解压 `SMH5Game-2.0.7.xcframework.zip`，以下方式任选一种。

- **Xcode** 将 `SMH5Game.xcframework` 加入 App Target，在 Frameworks, Libraries, and Embedded Content 中选择 Embed & Sign。框架内已包含资源包。
- **本地 CocoaPods** 将压缩包内容解压到与 Podfile 同级的 `Vendor/SMH5Game` 文件夹，确保 `SMH5Game.podspec` 和 `SMH5Game.xcframework` 并列。将原依赖改为 `pod 'SMH5Game', :path => 'Vendor/SMH5Game'`，执行 `pod install` 后从 workspace 构建。

## Android 2.0.9

修复大厅重建时推荐列表可能不显示、异步回调访问已销毁视图的问题。游戏进入后台时停止体感保活，恢复前台后按游戏配置重新启用。

SDK 清单声明 minSdk 19，宿主还需满足依赖库的最低系统要求。先移除旧版 SDK，以下方式任选一种。

- **本地 Maven（推荐）** 解压 `tenmeter-2.0.9-maven.zip` 到 Android 工程根目录。将 `maven { url = uri("$rootDir/tenmeter-maven") }` 加入项目的依赖仓库列表，保留 Google Maven 和 Maven Central。应用模块使用 `implementation("com.tenmeter.smlibrary:tenmeter:2.0.9")`。如仍配置旧私服，请将本地仓库排在它前面。
- **单独 AAR** 已有完整依赖的项目可使用 `tenmeter-2.0.9.aar` 替换旧文件，并更新本地文件引用。单独 AAR 不会自动解析 POM 依赖。

## 校验与回归

下载对应平台的校验文件，在下载目录执行 `shasum -a 256 文件名`，与清单中同名文件的结果比对。接入方需将新版依赖打进宿主 App 并重新分发，已安装的旧版 App 不会自动更新 SDK。

1. 从原生大厅直开游戏，进入游戏内商店或成就页，分别尝试关闭键和「… → 返回」。两种操作均应一次返回宿主页面。
2. 从网页体感中心进入游戏，切换页面后关闭，应回到大厅。再按返回键不应重新打开已退出的游戏。
3. 在体感游戏内跳转、切换横竖屏和前后台，检查体感是否正常恢复。连续进出游戏，检查退出后声音与传感器是否停止。

## 历史版本

- [iOS 2.0.6](https://github.com/10mplatform/MotionBrowserSDK-Releases/releases/tag/ios-2.0.6) · [Android 2.0.8](https://github.com/10mplatform/MotionBrowserSDK-Releases/releases/tag/android-2.0.8)
