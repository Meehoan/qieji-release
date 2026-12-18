# 且记 · Qieji

**记录是目的。记账、时长和待办，只是顺便得到的东西。**

且记是面向 Android 的本地生活档案。想到什么，就先记下来。

**[下载且记 1.0 APK](https://github.com/Meehoan/qieji-release/releases/download/v1.0/qieji-1.0.apk)** · **[打开交互式使用说明](https://meehoan.github.io/qieji-release/help.html)** · [SHA-256 与发行说明](https://github.com/Meehoan/qieji-release/releases/tag/v1.0)

[查看 1.1 使用帮助（预览）](https://meehoan.github.io/qieji-release/help-1.1.html) · 当前正式版请参考上方的 1.0 使用说明。

Android 8.0 及以上 · 免费 · 无广告 · 暂不接受捐赠

![且记产品头图，展示生活概览和深色时间线](docs/media/qieji-hero.webp)

## 智能整理，按需开启

用一句话记下一天。启用智能整理后，可以用自己配置的 DeepSeek 开放平台或阿里云百炼服务提取收支、活动时长和待办。原文始终保留，整理结果由你核对和修改。手动记录和日记支持离线使用。

![智能整理示意，原文下方显示生活事项、关联收支和活动时长](docs/media/qieji-organize.webp)

## 日子过去了，生活还在这里

沿着日历和时间线读回当时的原文，或用标签把相关记录串成专题。收支和时长报表也可以按日期或标签回顾。

![回顾生活示意，展示收支报表、活动时长报表和标签专题](docs/media/qieji-revisit.webp)

## 智能整理实测

**RC.3 离线回放 · 整理表现**。把 RC.2 此前联网获得的 160 份原始模型响应交给 RC.3 客户端回放，检查解析后实际生效的结果。模型为 DeepSeek Flash（`deepseek-flash`）与千问（`qwen-flash`），回放期间没有发起 API 请求。

<a href="docs/media/ai-rc3-replay.webp"><img src="docs/media/ai-rc3-replay.webp" width="620" alt="RC.3 离线回放结果。DeepSeek、千问依次为：版本生效 79/80、78/80，已知金额正确 24/24、24/24，数量完整 12/20、11/21，期限及来源正确 11/15、5/15，时长正确 16/18、12/18。"></a>

**RC.2 首轮联网 · API 费用估算**。两家各 80 次，共 160 次，按记录用量和公开单价估算合计 **¥0.471**。实际扣费由服务商计量。

<a href="docs/media/ai-rc2-cost.webp"><img src="docs/media/ai-rc2-cost.webp" width="620" alt="RC.2 的 160 次联网调用估算共 0.471 元，DeepSeek 80 次约 0.423 元，千问 80 次约 0.048 元，本轮授权上限 4 元。"></a>

**1.0 正式版 · 48 次独立联网实测**。DeepSeek Flash 与千问 `qwen3.8-flash` 各 24 次，48 份结果全部生效，费用合计估算 **¥0.188**。以上结果只覆盖相应虚构样本，费用随用量、模型和服务商计费规则变化。

[阅读完整实测报告及指标口径](AI_TEST_RESULTS.md)

## 使用与反馈

同签名旧版支持覆盖安装。升级前可在设置中导出档案。第三方 AI 调用按个人账户的实际用量计费。

[隐私政策](PRIVACY.md) · [用户协议](TERMS.md) · [第三方 AI 服务说明](AI_SERVICES.md) · [更新日志](CHANGELOG.md) · [第三方组件和许可证](THIRD_PARTY_NOTICES.md)

且记由 西顾 设计与维护，使用 OpenAI Codex 辅助完成软件开发。

[公开问题反馈](https://github.com/Meehoan/qieji-release/issues) · [电子邮件](mailto:meehoan@proton.me) · [关于且记](ABOUT.md)

[♡ 支持开发者](https://meehoan.github.io/qieji-release/support.html)

公开反馈请使用虚构或已脱敏的复现样例。
