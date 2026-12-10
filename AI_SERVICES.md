# 且记第三方 AI 服务说明

文档版本 1.0 · 自且记 1.0 正式发行之日起生效。

且记的 AI 整理直接连接你选择的服务商。请求由你的设备发出，使用你填写的 API Key。应用没有开发者中转服务。可编辑模型 ID，接入地址固定。

且记的智能整理功能由用户自行配置的第三方 AI 服务提供支持。AI 整理结果可能存在偏差，用户可以自行修改。原始生活记录始终保留。记录详情会标出整理结果的来源，并说明其中是否有人工修改。

## 一、什么时候发送

- **保存生活记录。** 启用并保存联网设置后，待整理的记录进入后台队列，联网时发送。此前尚待整理的旧记录也可发送。选择重新整理或补整理可发起新请求。
- **测试连接。** 点击并确认后，发送一条极简指令、空内容对象、模型参数和 API Key。测试不会保存本次临时输入的密钥，也不启用后台整理。测试可能计费。
- **本地操作。** 写日记、修改备注、手动录入、查阅统计、导入导出和离线复核历史响应均不调用模型。修改原文时选择「暂不整理」，这次修改不会发起新整理请求。

发送前遇到可判断的连接失败时，应用可能有限重试。无法确定服务商是否收到请求时，应用暂停该条自动重发。关闭「启用智能整理」并保存，可停止新的后台整理请求。已在途或已送达的请求无法从设备撤回。

## 二、请求包含什么

- 当前待整理的完整文字，包含你在原文中写下的金额、时间或其他细节。
- 实际录入时刻、时区、补记时使用的日期基准，以及记账、时长、待办和易腐食物估算开关。
- 全部有效标签的标识、名称、别名、说明和偏好标记。标签颜色及固定状态保存在本机。
- 待办功能与「核对可能关联的旧待办」均开启时，会从与原文有文本匹配线索的未完成待办中提供最多 5 条，字段为临时引用、标题和到期日期。这个选项可在 AI 服务配置关闭。
- 本地附带的整理指令、模型 ID、JSON 输出和输出长度等参数。API Key 只通过 HTTPS 的鉴权头交给服务商，应用不会把它作为消息内容拼入提示词。应用不提供模型工具、文件上传或自定义接入地址。

服务商还可按其政策处理连接信息、请求和响应。应用收到候选后会在本地校验，不能仅凭模型回复修改不相关的历史记录。

## 三、可用服务和政策

### DeepSeek 开放平台

接入域名为 api.deepseek.com，使用 Chat Completions 接口，默认模型 ID 为 deepseek-flash。开放平台运营者为杭州深度求索人工智能基础技术研究有限公司。服务咨询与数据请求可从[DeepSeek 开放平台](https://platform.deepseek.com/)和其政策中的联系渠道发起。 [开放平台隐私政策](https://cdn.deepseek.com/policies/zh-CN/deepseek-open-platform-privacy-policy.html) · [开放平台服务协议](https://cdn.deepseek.com/policies/zh-CN/deepseek-open-platform-terms-of-service.html)

### 阿里云百炼 / 通义千问

使用阿里云百炼的 OpenAI 兼容 Chat Completions 接口，默认模型 ID 为 qwen3.8-flash。「中国内地」连接 dashscope.aliyuncs.com，「国际站」连接 dashscope-intl.aliyuncs.com。国际站使用新加坡接入地域，实际模型推理范围取决于服务商的工作空间、模型及部署设置。签约及处理主体以你账户所属站点接受的正式协议为准。可从[百炼控制台](https://bailian.console.aliyun.com/)使用官方客服或工单。 [中国内地相关协议](https://help.aliyun.com/zh/model-studio/related-agreements) · [中国内地隐私说明](https://help.aliyun.com/zh/model-studio/privacy-notice) · [国际站相关协议](https://www.alibabacloud.com/help/en/model-studio/related-agreements) · [国际站地域说明](https://www.alibabacloud.com/help/en/model-studio/singapore-regional-access-information)

服务商各有账号、地区、保留、退出和计费规则。模型可用性取决于你所在地区和账号权限。请按照所选站点的实际政策查询存储地点、保留或删除方式及数据使用安排，再决定是否提交个人信息。发送他人的个人信息，或向境外服务发送内容前，请先确认你有权发送，并了解适用要求。

## 四、用量、密钥与反馈

API 费用由服务商按你的账户结算。且记的月度预算用于管理生活收支，不控制 AI 账单。可在服务商侧设置额度和查看账单。密钥疑似泄露时，请到服务商平台撤销或更换。

公开反馈请用脱敏复现样例。个人信息处理可查阅[隐私政策](docs/privacy.html)。

作者及维护者：Meehoan  
联系邮箱：[meehoan@proton.me](mailto:meehoan@proton.me)  
官方项目：[Meehoan/qieji-release](https://github.com/Meehoan/qieji-release)
