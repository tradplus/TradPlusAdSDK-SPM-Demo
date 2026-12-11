# TradPlusAdSDK-SPM-Demo

TradPlus iOS 广告 SDK 的 **Swift Package Manager** 集成示例工程。

- SPM 集成示例：本仓库（无需 CocoaPods）
- 历史 CocoaPods 集成示例（15.19.0 及以前）：[tradplus-ios-demo](https://github.com/tradplus/tradplus-ios-demo)

命名与官方 SPM 包保持一致（[TradPlusAdSDK-SPM](https://github.com/tradplus/TradPlusAdSDK-SPM)、[TradPlusAdSDK-SPM-AdMob](https://github.com/tradplus/TradPlusAdSDK-SPM-AdMob) 等），SDK 包与 Demo 分离，参考 Google 的 [swift-package-manager-google-mobile-ads](https://github.com/googleads/swift-package-manager-google-mobile-ads) + [googleads-mobile-ios-examples](https://github.com/googleads/googleads-mobile-ios-examples) 模式。

## 要求

- Xcode 工具链需支持 Swift tools 6.1（本版本验证使用 Xcode 27.1）
- iOS 15.0+（Demo 同时集成了要求 iOS 15 的三方 SDK；主 SDK、Bigo、Magnite 和 zMaticoo 本身支持 iOS 12）
- 直接打开 `TradPlusDemo.xcodeproj`（无需 CocoaPods）

## 已集成的 SPM 包（15.20.0）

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
| [TPMediationHelper](https://github.com/tradplus/pod_TPMediationHelper_sdk) | 测试与排查工具 `1.4.2` |

> `TPCrossAdapter` 已默认包含在 [TradPlusAdSDK-SPM](https://github.com/tradplus/TradPlusAdSDK-SPM) 主包中，无需单独添加。
> Google Mobile Ads SDK 固定为 `13.13.0`，AppMetrica 固定为 `6.6.0`。

## 快速开始

```bash
cd TradPlusAdSDK-SPM-Demo
open TradPlusDemo.xcodeproj
```

命令行构建：

```bash
xcodebuild -project TradPlusDemo.xcodeproj -scheme TradPlusDemo \
  -destination 'generic/platform=iOS Simulator' \
  -resolvePackageDependencies build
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
