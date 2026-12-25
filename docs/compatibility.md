# 兼容性说明

## 已验证范围

目前仅有以下环境的实测记录：

- Samsung Galaxy S25 Edge（SM-S9370 国行）
- One UI 8.5 / Android 16
- HMSPush 0.0.30（283）
- HMS Core 6.15.0.302
- DFRoot 临时 Root + KernelSU + Zygisk + LSPosed

## 已验证应用

详见 [推送测试结果](../records/test-results.md)。11 款应用均通过亮屏与黑屏实际推送测试。

## 不应据此推断的范围

- 不能推断 S25 Ultra（SM-S9380）或其他 Galaxy 型号同样可用。
- 不能推断其他国家 / 地区固件、其他 One UI 或 Android 版本同样可用。
- 未列出的应用不代表已测试。
- 模块成功注入或设备注册成功，不等于通知一定送达。
- 本项目没有对银行、支付、证券等金融级应用进行兼容性测试，且不建议在这些应用上使用此配置。

兼容性结论只针对已记录设备、版本和测试条件。
