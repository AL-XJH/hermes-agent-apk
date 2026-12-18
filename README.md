# Hermes Agent Android 汉化版

`ai.nousresearch.hermes.mobile` 1.0.0 的简体中文化重打包版本（非官方）。

## 下载

- [Releases 页面](https://github.com/poisonhs/hermes-agent-apk/releases/tag/v1.0.0-zh-CN)
- 直链：`https://github.com/poisonhs/hermes-agent-apk/releases/download/v1.0.0-zh-CN/Hermes-Agent_1.0.0_zh-CN.apk`
- [strings_zh-CN.json](./strings_zh-CN.json) — 4606 条界面文案的中英对照字典

APK 作为 Release 附件存放，不占用仓库体积。

## 做了什么

1. 补全 `res/values-zh-rCN` 中缺失的 71 条字符串、80 条 plurals（应用自有文案原本没有中文资源）。
2. 反编译 3 个 dex，把 Compose 界面中硬编码的约 4400 条英文文案替换为中文；逻辑判断、SQL、正则、请求路径等敏感字符串保持英文。
3. 移除 PairIP 的 `LicenseClient.checkLicense` 调用，避免重签名后被签名校验拦截。
4. `apktool b` 重打包 → `zipalign` → `apksigner` v3 自签名（证书 SHA-256：`d96674b06276723506fd6c11fc4802d06cb0a84981d3723dd1105a9b2d98901f`）。

## 已知问题

- 签名与原版不同，需先卸载原版再安装（本地数据会被清除）。
- 文案为机器翻译 + 人工术语表统一，部分长句较生硬；可对照字典自行修订。
- 因构建工具不支持 Android 17 属性，移除了 `voice_interaction_service.xml` 中的 `android:usesAssistStructureScreenContent`，助手读取屏幕内容的能力受影响。
- 仅在 Android 12（API 32）及以上可用（原应用最低版本即 32）。
- 未在真机上验证运行；如遇闪退请反馈。
