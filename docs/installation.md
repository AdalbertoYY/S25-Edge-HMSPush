# 安装与配置记录

本文记录已使用的配置组合，不代表通用安装教程。Root、模块安装和系统修改均有风险；操作前应确认设备型号、系统版本与文件来源。

## 目标环境

- 设备：Samsung Galaxy S25 Edge（SM-S9370 国行）
- One UI 8.5 / Android 16
- Root：DFRoot 临时 Root
- 管理：KernelSU
- 注入：Zygisk + LSPosed
- HMSPush：0.0.30（283）
- HMS Core：6.15.0.302

## 已记录工具顺序

1. DFRoot 4.7
2. KernelSU Samsung v2.2（32687）
3. HMSPush v0.0.30（283）
4. LSPosed v2.2.3（7982）
5. Zygisk-Next v1.5.3（880）
6. HMS Core 6.15.0.302

辅助工具：HMSPush Zygisk v0.6.41-1、Shizuku v13.7.0-thedjchi。

文件名、版本与目前已知下载入口见 [工具清单](tools.md)。除 DFRoot 外，部分精确下载 URL 尚未从项目记录中找回；请从对应官方项目页面核对资产名称与版本，勿使用相近版本或其他设备构建替代。

## 配置注意事项

- 不要混淆 S25 Edge（SM-S9370）与 S25 Ultra（SM-S9380）。
- 不要在未确认兼容性的情况下叠加多个同类模块。
- 不要为了排错随意清除 HMS Core、HMSPush 或目标应用数据。
- DFRoot 在本项目中属于临时 Root 方案；重启后的状态应以设备实际情况为准。
- 修改前建议保存当前可恢复方案，并确认重要数据已有备份。

本仓库没有提供可直接刷入的镜像、补丁或第三方安装包。
