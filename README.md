# Samsung Galaxy S25 Edge（SM-S9370）HMSPush 项目记录

本仓库记录国行 Samsung Galaxy S25 Edge（SM-S9370）在 One UI 8.5 / Android 16 环境下的 HMSPush 配置、工具版本、兼容性实测与排错线索。

> **重要提醒**
> - 本项目记录的是特定设备与软件版本组合，不保证适用于其他机型、地区版本或系统版本。
> - 当前 Root 方式为 DFRoot 临时 Root，不应误认为永久 Root。
> - 不建议将此配置用于银行、支付、证券等金融级应用。
> - 本仓库只记录工具名称、版本和官方项目入口；不重新分发第三方 APK / ZIP。
> - 下载地址未能确认的项目会明确留空，不猜测具体 Release 资产链接。

## 当前测试环境

| 项目 | 记录 |
|---|---|
| 设备 | Samsung Galaxy S25 Edge（SM-S9370 国行） |
| 系统 | One UI 8.5 |
| Android | Android 16 |
| 基带 | S9370ZCSCCZK2 |
| 内核 | 6.6.98-android15-8-pd0762ad-abogkiS9370ZCSCCZK2-4k |
| Android 安全补丁 | 2026-10-05 |
| Root | DFRoot 临时 Root |
| Root 管理 | KernelSU |
| 注入框架 | Zygisk + LSPosed |
| HMSPush | 0.0.30（283） |
| HMS Core | 6.15.0.302 |

## 已验证应用

以下 11 款应用均已由项目设备完成亮屏与黑屏实际推送测试：

淘宝、BOSS 直聘、QQ 邮箱、网易邮箱大师、抖音极速版、小天才、B站、美团、闲鱼、企业微信、小红书。

详细记录见 [推送测试结果](records/test-results.md)。

## 文档导航

- [安装与配置记录](docs/installation.md)
- [兼容性说明](docs/compatibility.md)
- [工具清单与下载入口](docs/tools.md)
- [故障排查与日志判读](docs/troubleshooting.md)
- [推送测试结果](records/test-results.md)

## 记录原则

区分模块注入、推送注册、服务端下发、实际通知送达，以及亮屏 / 黑屏场景实测。单条 Hook 日志不能单独作为推送成功或失败的结论。

项目记录整理日期：2026-12-25。
