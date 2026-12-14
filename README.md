# 十米体感游戏 SDK

本仓库提供 iOS 和 Android 安装包、校验文件与接入说明。下载需有仓库读取权限。两端独立管理版本，请在对应 Release 的 Assets 中选择安装包。GitHub 自动生成的 Source code 压缩包只含本仓库的说明文件。

| 平台 | 发布版本 | 接入方式 |
| --- | --- | --- |
| iOS | [SMH5Game 2.0.6](https://github.com/10mplatform/MotionBrowserSDK-Releases/releases/tag/ios-2.0.6) | XCFramework 或本地 CocoaPods |
| Android | [tenmeter 2.0.8](https://github.com/10mplatform/MotionBrowserSDK-Releases/releases/tag/android-2.0.8) | 本地 Maven 仓库或 AAR |

## 2026-12-14 更新

右上角关闭按钮按游戏入口执行退出操作。直接打开的游戏关闭后回到宿主 App，从体感中心网页进入的游戏关闭后回到大厅。菜单里的“返回”仍可在网页历史中后退。

### iOS 2.0.6

**最低系统版本从 iOS 12 提升至 iOS 15。** 支持 arm64 真机与 arm64、x86_64 模拟器。先解除旧版依赖，以下方式任选一种。

- Xcode 集成。解压 `SMH5Game-2.0.6.xcframework.zip`，将 `SMH5Game.xcframework` 加入 App Target，在 Frameworks, Libraries, and Embedded Content 中选择 Embed & Sign。框架中已包含资源包。
- CocoaPods 本地集成。将压缩包内容解压到与 Podfile 同级的 `Vendor/SMH5Game` 文件夹，确保 `SMH5Game.podspec` 和 `SMH5Game.xcframework` 并列。将原依赖改为 `pod 'SMH5Game', :path => 'Vendor/SMH5Game'`，执行 `pod install` 后从 workspace 构建。

### Android 2.0.8

修复全屏返回可能重复触发的问题，扩大了右上角按钮的点击范围。SDK 清单为 minSdk 19，宿主还需满足依赖库的最低系统要求。移除旧版 SDK 后任选一种接入方式。

- **推荐本地 Maven**。解压 `tenmeter-2.0.8-maven.zip` 到 Android 工程根目录。将 `maven { url = uri("$rootDir/tenmeter-maven") }` 加入项目的依赖仓库列表，保留 Google Maven 和 Maven Central。应用模块使用 `implementation("com.tenmeter.smlibrary:tenmeter:2.0.8")`。如仍配置旧私服，请将本地仓库排在它前面。
- 手动 AAR。已有完整依赖的项目可使用 `tenmeter-2.0.8.aar` 替换旧文件，更新本地文件引用。单独 AAR 不会自动解析 POM 依赖。

### 校验与回归

在下载目录用 `shasum -a 256 文件名` 核对对应平台的 SHA-256 清单。安装包已通过 Release 构建和包内容检查，宿主 App 真机回归待完成。

1. 从宿主直接打开游戏，进入游戏内商店或成就页，点一次右上角关闭键，应回到宿主。
2. 从体感中心进入游戏，切换页面后关闭，应回到大厅。再按返回键不应重新打开已退出的游戏。
3. 重新进入游戏，检查横竖屏切换、连续点击关闭，以及游戏声音和传感器是否正确停止。菜单“返回”应继续支持普通网页后退。
