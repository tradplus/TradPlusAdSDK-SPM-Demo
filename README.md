# TradPlusAdSDK-SPM-Demo

TradPlus iOS 广告 SDK 的 **Swift Package Manager** 集成示例工程。

- SPM 集成示例：本仓库（无需 CocoaPods）
- 历史 CocoaPods 集成示例（15.19.0 及以前）：[tradplus-ios-demo](https://github.com/tradplus/tradplus-ios-demo)

命名与官方 SPM 包保持一致（[TradPlusAdSDK-SPM](https://github.com/tradplus/TradPlusAdSDK-SPM)、[TradPlusAdSDK-SPM-AdMob](https://github.com/tradplus/TradPlusAdSDK-SPM-AdMob) 等），SDK 包与 Demo 分离，参考 Google 的 [swift-package-manager-google-mobile-ads](https://github.com/googleads/swift-package-manager-google-mobile-ads) + [googleads-mobile-ios-examples](https://github.com/googleads/googleads-mobile-ios-examples) 模式。

## 要求

- Xcode 工具链需支持 Swift tools 6.1（本版本验证使用 Xcode 27.1）
- iOS 15.0+（Demo 同时集成了要求 iOS 15 的三方 SDK；主 SDK、Bigo、Magnite 和 zMaticoo 本身支持 iOS 12）
- 直接打开 `TradPlusDemo.xcodeproj`（无需 CocoaPods）

## 已集成的 SPM 包（15.21.0）

Demo 集成主 SDK 和已发布的全部 26 个独立 Adapter。接入自己的项目时，按需选择广告平台即可。

| 包 | 说明 |
|---|---|
| [TradPlusAdSDK-SPM](https://github.com/tradplus/TradPlusAdSDK-SPM) | 主 SDK |
| [TradPlusAdSDK-SPM-AdMob](https://github.com/tradplus/TradPlusAdSDK-SPM-AdMob) | AdMob |
| [TradPlusAdSDK-SPM-Meta](https://github.com/tradplus/TradPlusAdSDK-SPM-Meta) | Meta Audience Network |
| [TradPlusAdSDK-SPM-AppLovin](https://github.com/tradplus/TradPlusAdSDK-SPM-AppLovin) | AppLovin MAX |
| [TradPlusAdSDK-SPM-Unity](https://github.com/tradplus/TradPlusAdSDK-SPM-Unity) | Unity Ads |
| [TradPlusAdSDK-SPM-HyBid](https://github.com/tradplus/TradPlusAdSDK-SPM-HyBid) | Verve / HyBid |
| [TradPlusAdSDK-SPM-Mintegral](https://github.com/tradplus/TradPlusAdSDK-SPM-Mintegral) | Mintegral |
| [TradPlusAdSDK-SPM-GoogleIMA](https://github.com/tradplus/TradPlusAdSDK-SPM-GoogleIMA) | Google IMA |
| [TradPlusAdSDK-SPM-Pangle](https://github.com/tradplus/TradPlusAdSDK-SPM-Pangle) | Pangle Global |
| [TradPlusAdSDK-SPM-Vungle](https://github.com/tradplus/TradPlusAdSDK-SPM-Vungle) | Liftoff Monetize (Vungle) |
| [TradPlusAdSDK-SPM-Yandex](https://github.com/tradplus/TradPlusAdSDK-SPM-Yandex) | Yandex |
| [TradPlusAdSDK-SPM-TaurusX](https://github.com/tradplus/TradPlusAdSDK-SPM-TaurusX) | TaurusX |
| [TradPlusAdSDK-SPM-Moloco](https://github.com/tradplus/TradPlusAdSDK-SPM-Moloco) | Moloco |
| [TradPlusAdSDK-SPM-Chartboost](https://github.com/tradplus/TradPlusAdSDK-SPM-Chartboost) | Chartboost |
| [TradPlusAdSDK-SPM-Ogury](https://github.com/tradplus/TradPlusAdSDK-SPM-Ogury) | Ogury |
| [TradPlusAdSDK-SPM-Bigo](https://github.com/tradplus/TradPlusAdSDK-SPM-Bigo) | Bigo `6.2.0` |
| [TradPlusAdSDK-SPM-Magnite](https://github.com/tradplus/TradPlusAdSDK-SPM-Magnite) | Magnite `1.0.6` |
| [TradPlusAdSDK-SPM-ZMaticoo](https://github.com/tradplus/TradPlusAdSDK-SPM-ZMaticoo) | zMaticoo `2.3.3` |
| [TradPlusAdSDK-SPM-Fyber](https://github.com/tradplus/TradPlusAdSDK-SPM-Fyber) | DT Exchange / Fyber |
| [TradPlusAdSDK-SPM-InMobi](https://github.com/tradplus/TradPlusAdSDK-SPM-InMobi) | InMobi |
| [TradPlusAdSDK-SPM-IronSource](https://github.com/tradplus/TradPlusAdSDK-SPM-IronSource) | ironSource / LevelPlay |
| [TradPlusAdSDK-SPM-Maio](https://github.com/tradplus/TradPlusAdSDK-SPM-Maio) | maio |
| [TradPlusAdSDK-SPM-MyTarget](https://github.com/tradplus/TradPlusAdSDK-SPM-MyTarget) | myTarget |
| [TradPlusAdSDK-SPM-Sigmob](https://github.com/tradplus/TradPlusAdSDK-SPM-Sigmob) | Sigmob |
| [TradPlusAdSDK-SPM-Smaato](https://github.com/tradplus/TradPlusAdSDK-SPM-Smaato) | Smaato |
| [TradPlusAdSDK-SPM-StartApp](https://github.com/tradplus/TradPlusAdSDK-SPM-StartApp) | Start.io / StartApp |
| [TradPlusAdSDK-SPM-Tapjoy](https://github.com/tradplus/TradPlusAdSDK-SPM-Tapjoy) | Tapjoy |
| [TPMediationHelper](https://github.com/tradplus/pod_TPMediationHelper_sdk) | 测试与排查工具 `1.4.2` |

> `TPCrossAdapter` 已默认包含在 [TradPlusAdSDK-SPM](https://github.com/tradplus/TradPlusAdSDK-SPM) 主包中，无需单独添加。
> 主包自动引入 TPExchange `13.8.90`。Demo 将 Google Mobile Ads SDK 固定为 `13.13.0`，AppMetrica 固定为 `6.6.0`。

## 从 15.20.x 升级到 15.21.0

1. 在 Xcode 项目设置的 **Package Dependencies** 中，将直接添加的 `TradPlusAdSDK-SPM` 和所有已接入的 `TradPlusAdSDK-SPM-*` 包一起设为 **Exact Version** `15.21.0`。如果主包由 Adapter 间接引入，无需另加主包。
2. 等待 Xcode 完成解析。修改过程中可能会暂时提示版本冲突，请确认所有 TradPlus 包都已切换到同一版本。三方 SDK 和测试工具沿用各自的版本。
3. 检查 `Package.resolved`，确认 TradPlus 主包及 Adapter 均为 `15.21.0`，TPExchange 为 `13.8.90`。在 Debug 和 Release 的 **Other Linker Flags** 中保留 `-ObjC`，然后编译运行。

## 快速开始

```bash
cd TradPlusAdSDK-SPM-Demo
open TradPlusDemo.xcodeproj
```

命令行构建：

```bash
xcodebuild -project TradPlusDemo.xcodeproj -scheme TradPlusDemo \
  -destination 'generic/platform=iOS Simulator' \
  build
```

## 测试工具

右上角「测试工具」按钮：

```objc
#import <TPMediationHelper/TPMediationHelper.h>
[TPMediationHelper open];
```

## 工程配置

- **Other Linker Flags**: `-ObjC`
- **Deployment Target**: iOS 15.0
- App ID / 广告位 ID 见 `TradPlusDemo/AppDelegate.m`
