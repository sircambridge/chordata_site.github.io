---
title: 隱私權政策
description: 最後更新：2026 年 12 月 30 日
---
<style>.legal{max-width:720px;margin:0 auto;text-align:left}.legal h2{text-align:left;font-size:1.4em;margin-top:1.6em}.legal ul{padding-left:1.4em}.legal li{font-size:1rem;line-height:1.6;margin:.4em 0}</style>
<div class="legal" markdown="1">

這是[英文版隱私權政策](/privacy/)的翻譯，方便閱讀。如有出入，以英文版為準。

AlgoVue 是由 {{ site.owner }}（以下稱「我」）製作的免費 App。本頁說明 App 和這個網站會收集什麼、傳到哪裡，以及原因。AlgoVue 沒有廣告，也不販售任何資料。

## 留在你裝置上的資料

- 你的策略、回測結果和設定。
- 下載的價格資料。
- 你輸入的 API 金鑰和 Alpaca 登入資訊，存在裝置的安全儲存空間。
- 錯誤報告。只有在你複製並傳給我時，才會離開裝置。
- 每日持股通知，由 App 在裝置上計算。

## 會離開你裝置的資料

- **策略備份。** App 以匿名 ID 登入 Google Firebase（沒有姓名、電子郵件或帳號），並在那裡保存一份你的策略，因此只有該次安裝的 App 能讀取。
- **來自 Yahoo Finance 的價格資料。** 除非你使用 Alpaca，否則 App 會直接向 Yahoo Finance 索取策略所需的價格。Yahoo 會看到查詢了哪些代號，以及你的網路位址。App 不會傳送姓名、帳號或 ID，也不會傳送你的策略。
- **來自 Alpaca 的價格資料。** 如果你在設定中選擇 Alpaca，或已經在 App 中使用自己的 Alpaca 帳號，App 會改向 Alpaca Securities 索取價格，使用你的 Alpaca 登入或你自己的金鑰。Alpaca 會看到查詢了哪些代號，以及你的網路位址。如果你以 Alpaca 登入，登入過程由 Alpaca 自己的頁面處理。最後一步會經過 AlgoVue 在 Google Firebase 上的伺服器，伺服器不會保留任何內容。AlgoVue 只會收到可以讀取價格資料的權杖，不會收到你的密碼；權杖存在你的裝置上。AlgoVue 只要求讀取模擬（練習）帳戶的價格資料，從不下單交易。
- **詢問 AI。** 使用「詢問 AI」時，你輸入的內容和正在編輯的策略會傳送出去以產生回答：如果你以 OpenRouter 登入，會傳給 OpenRouter 和你選擇的模型；如果你使用自己的 OpenAI 金鑰，會傳給 OpenAI；如果使用 App 附贈的免費請求，則會經由 AlgoVue 的伺服器傳給 OpenAI。以 OpenRouter 登入後，AlgoVue 會取得你 OpenRouter 帳號的一把金鑰，並存在你的裝置上。部分免費模型的供應商可能會保留你傳送的內容或用來訓練，OpenRouter 列有各家的政策。
- **免費 AI 請求。** AlgoVue 的伺服器在 Google Firebase 上運作。伺服器會轉送你傳送的內容，但不會儲存。為了控管免費請求的額度，伺服器會以該次安裝的匿名 ID 計算次數，並以打亂後的網路位址計算每天的次數。Google 也會記錄每次請求的時間和網路位址，保留約 30 天。
- **使用統計。** App 會告訴 Google Analytics 你使用了哪些畫面和功能，以及是否成功，例如：執行了回測、開啟了哪個內建範例、請 AI 做了修改，或發生了某種錯誤。這些資料附有在你裝置上產生的隨機 ID、你的系統、App 版本，以及 Google 根據網路位址推算的大略位置。其中絕不包含你自己的策略或其名稱、策略中的代號、你輸入的內容或你的金鑰。你可以在設定的「隱私權」中關閉。
- **這個網站**使用 Google Analytics 計算造訪次數。

以上各項服務依各自的隱私權政策處理資料：[Google](https://policies.google.com/privacy)、[Yahoo](https://legal.yahoo.com/us/en/yahoo/privacy/index.html)、[Alpaca](https://alpaca.markets/disclosures)、[OpenAI](https://openai.com/policies/privacy-policy) 和 [OpenRouter](https://openrouter.ai/privacy)。

## 你的選擇

- 在設定的「市場資料」中，選擇使用 Yahoo Finance 或 Alpaca 的價格。
- 在設定中登出 Alpaca 或 OpenRouter，就會從裝置刪除該登入資訊。你也可以在 OpenRouter 帳號中刪除 AlgoVue 的金鑰。
- 你也可以在 Alpaca 管理頁面的 Alpaca Connect 中，中斷與 AlgoVue 的連結。
- 解除安裝 App 會刪除它存在裝置上的資料。
- 如果想刪除已備份的策略，請{% include contact-line.html %}。

## 兒童

AlgoVue 不適合未滿 18 歲的人使用。

## 變更

如果本政策有所變更，本頁最上方會顯示新的日期。

## 聯絡方式

有隱私權方面的問題，請{% include contact-line.html %}。

</div>
