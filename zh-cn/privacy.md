---
title: 隐私政策
description: 最后更新：2026 年 12 月 30 日
---
<style>.legal{max-width:720px;margin:0 auto;text-align:left}.legal h2{text-align:left;font-size:1.4em;margin-top:1.6em}.legal ul{padding-left:1.4em}.legal li{font-size:1rem;line-height:1.6;margin:.4em 0}</style>
<div class="legal" markdown="1">

这是[英文版隐私政策](/privacy/)的翻译，方便阅读。如有出入，以英文版为准。

AlgoVue 是由 {{ site.owner }}（以下称“我”）制作的免费 App。本页说明 App 和这个网站会收集什么、传到哪里，以及原因。AlgoVue 没有广告，也不贩售任何数据。

## 留在你设备上的数据

- 你的策略、回测结果和设置。
- 下载的价格数据。
- 你输入的 API 密钥和 Alpaca 登录信息，存在设备的安全存储空间。
- 错误报告。只有在你复制并传给我时，才会离开设备。
- 每日持仓通知，由 App 在设备上计算。

## 会离开你设备的数据

- **策略备份。** App 以匿名 ID 登录 Google Firebase（没有姓名、电子邮件或账号），并在那里保存一份你的策略，因此只有该次安装的 App 能读取。
- **来自 Yahoo Finance 的价格数据。** 除非你使用 Alpaca，否则 App 会直接向 Yahoo Finance 索取策略所需的价格。Yahoo 会看到查询了哪些代号，以及你的网络地址。App 不会传送姓名、账号或 ID，也不会传送你的策略。
- **来自 Alpaca 的价格数据。** 如果你在设置中选择 Alpaca，或已经在 App 中使用自己的 Alpaca 账号，App 会改向 Alpaca Securities 索取价格，使用你的 Alpaca 登录或你自己的密钥。Alpaca 会看到查询了哪些代号，以及你的网络地址。如果你以 Alpaca 登录，登录过程由 Alpaca 自己的页面处理。最后一步会经过 AlgoVue 在 Google Firebase 上的服务器，服务器不会保留任何内容。AlgoVue 只会收到可以读取价格数据的令牌，不会收到你的密码；令牌存在你的设备上。AlgoVue 只要求读取模拟（练习）账户的价格数据，从不下单交易。
- **询问 AI。** 使用“询问 AI”时，你输入的内容和正在编辑的策略会传发送去以生成回答：如果你以 OpenRouter 登录，会传给 OpenRouter 和你选择的模型；如果你使用自己的 OpenAI 密钥，会传给 OpenAI；如果使用 App 附赠的免费请求，则会经由 AlgoVue 的服务器传给 OpenAI。以 OpenRouter 登录后，AlgoVue 会取得你 OpenRouter 账号的一把密钥，并存在你的设备上。部分免费模型的供应商可能会保留你传送的内容或用来训练，OpenRouter 列有各家的政策。
- **免费 AI 请求。** AlgoVue 的服务器在 Google Firebase 上运作。服务器会转送你传送的内容，但不会保存。为了控管免费请求的额度，服务器会以该次安装的匿名 ID 计算次数，并以打乱后的网络地址计算每天的次数。Google 也会记录每次请求的时间和网络地址，保留约 30 天。
- **使用统计。** App 会告诉 Google Analytics 你使用了哪些界面和功能，以及是否成功，例如：运行了回测、打开了哪个内置示例、请 AI 做了修改，或发生了某种错误。这些数据附有在你设备上生成的随机 ID、你的系统、App 版本，以及 Google 根据网络地址推算的大略位置。其中绝不包含你自己的策略或其名称、策略中的代号、你输入的内容或你的密钥。你可以在设置的“隐私”中关闭。
- **这个网站**使用 Google Analytics 计算访问次数。

以上各项服务按各自的隐私政策处理数据：[Google](https://policies.google.com/privacy)、[Yahoo](https://legal.yahoo.com/us/en/yahoo/privacy/index.html)、[Alpaca](https://alpaca.markets/disclosures)、[OpenAI](https://openai.com/policies/privacy-policy) 和 [OpenRouter](https://openrouter.ai/privacy)。

## 你的选择

- 在设置的“市场数据”中，选择使用 Yahoo Finance 或 Alpaca 的价格。
- 在设置中退出登录 Alpaca 或 OpenRouter，就会从设备删除该登录信息。你也可以在 OpenRouter 账号中删除 AlgoVue 的密钥。
- 你也可以在 Alpaca 管理页面的 Alpaca Connect 中，中断与 AlgoVue 的连接。
- 卸载 App 会删除它存在设备上的数据。
- 如果想删除已备份的策略，请{% include contact-line.html %}。

## 儿童

AlgoVue 不适合未满 18 岁的人使用。

## 更改

如果本政策有所更改，本页最上方会显示新的日期。

## 联系方式

有隐私方面的问题，请{% include contact-line.html %}。

</div>
