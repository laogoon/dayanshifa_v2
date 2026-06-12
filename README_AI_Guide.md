# 大衍筮法App - AI 解卦使用指南

本手冊將指引您如何設定並使用本 App 的 **AI 解卦**功能，以及如何向各大 AI 廠商申請免費或付費的 API 金鑰。

---

## 第一部分：如何使用 AI 解卦（使用步驟）

本 App 整合了多家主流大語言模型，可根據您的卜卦結果（本卦、變卦、變爻與卦辭），結合自訂的分析理論，為您提供專屬的個人化解答。

### 步驟一：設定 API 金鑰與預設 AI
1. 開啟 App，在首頁點選**「AI 設定」**。
2. 在各廠商分頁中，填入您申請的 API 金鑰。
3. 點擊下方的 **「動態線上獲取模型」**，同步該廠商當前可用的所有模型。
4. 在頁面頂端選擇您要使用的預設 AI 供應商與模型。
5. 點擊右上角 **「儲存」**（磁碟片）圖示儲存設定。
6. *（選用）您也可以在下方的「提示詞與理論設定」中切換爻變理論（朱熹 / 南懷瑾），或微調 Prompt 模板。*

### 步驟二：進行起卦
1. 回到 App 首頁，點擊 **「誠心起卦」**。
2. 選擇或輸入問事者姓名與占問的具體事情。
3. 點擊底部 **「心誠則靈，開始起卦」** 按鈕開始起卦程序。
4. 起卦完成後，系統會自動跳轉至「卜卦結果」畫面。

### 步驟三：呼叫 AI 進行解卦
1. 在「卜卦結果」畫面底部，點擊 **「AI解卦」**，系統將直接以您的預設配置生成結果並彈出解析視窗。
2. 若您想在送出給 AI 前**預覽或手動修改**即將丟給 AI 的 Prompt、或是想複製提示詞，可點選左側 **「提示詞修改」** 按鈕。
3. 解卦完成後，您可以在彈出的對話框中閱讀詳細的解卦報告。

### 步驟四：儲存與匯出結果
1. 在解卦結果對話框的左下方，點擊 **「儲存結果」** 按鈕。
2. 系統會彈出選單讓您選擇格式：
   * **純文字格式 (.txt)**：將會自動過濾移除所有的 Markdown 語法標記，匯出最純淨的文字。
   * **Markdown 格式 (.md)**：保留所有標題粗體與分段標記，方便直接匯入 Notion、Obsidian 等筆記軟體。
3. 匯出的檔案會自動帶上格式如：`[本卦名稱]之[變卦名稱]_[時間戳記].[副檔名]` 的檔名。

---

## 第二部分：各大 AI 廠商 API 金鑰申請指南

如果您需要使用 AI 功能，您必須至少擁有一家廠商的 API 金鑰。以下提供各大供應商的申請流程與官方連結：

### 1. OpenRouter (強烈推薦，含免費與免儲值大模型)
OpenRouter 是一個大模型聚合平台，您只需申請一個帳號，即可呼叫包括 Gemini, Llama 3, Qwen, DeepSeek 等數百種大模型，並提供大量優質的**免費模型**（標記為 `:free` 的型號）。
*   **申請網址**：[https://openrouter.ai/settings/keys](https://openrouter.ai/settings/keys)
*   **申請步驟**：
    1.  點擊網址並使用 Google 或 GitHub 帳號快速登入。
    2.  點選 **「Create Key」**，輸入金鑰名稱後生成金鑰。
    3.  複製生成的金鑰（格式通常為 `sk-or-v1-...`）。
    4.  *(選用)* 如果您要使用較貴的付費模型（如 Claude 3.5 Sonnet），可以在 [Credits 頁面](https://openrouter.ai/settings/credits) 透過信用卡儲值（最低 5 美元即可）。

### 2. Google Gemini
Google 提供的 Gemini 系列模型在中文解析與易經分析上表現極佳，且官方提供限量的免費呼叫額度。
*   **申請網址**：[https://aistudio.google.com/apikey](https://aistudio.google.com/apikey)
*   **申請步驟**：
    1.  登入您的 Google 帳戶。
    2.  同意服務條款進入 Google AI Studio 控制台。
    3.  點擊左上角或中央的 **「Create API Key」**。
    4.  選擇您的專案或建立新專案，隨即生成以 `AIzaSy...` 開頭的金鑰。

### 3. DeepSeek
DeepSeek 是近期極受歡迎的模型，其推理能力極強，且 API 價格非常低廉（通常儲值 1-2 美元即可使用很久）。
*   **申請網址**：[https://platform.deepseek.com/](https://platform.deepseek.com/)
*   **申請步驟**：
    1.  使用手機號碼或信箱註冊並登入。
    2.  在左側選單點擊 **「API Keys」**。
    3.  點選 **「Create API Key」** 並複製金鑰（格式為 `sk-...`）。
    4.  在 **「Top Up」** 儲值頁面儲值即可開始使用。

### 4. OpenAI (ChatGPT 官方)
如果您習慣使用 ChatGPT 官方的 gpt-4o 或 gpt-4o-mini，可以直接向 OpenAI 申請。
*   **申請網址**：[https://platform.openai.com/api-keys](https://platform.openai.com/api-keys)
*   **申請步驟**：
    1.  登入您的 OpenAI 帳戶。
    2.  在 API Keys 頁面點擊 **「Create new secret key」**。
    3.  *(注意：OpenAI API 與 ChatGPT Plus 網頁訂閱會員是分開的，使用 API 需要在 Billing 頁面綁定信用卡並預先儲值至少 5 美元。)*

### 5. Grok (X.AI)
*   **申請網址**：[https://console.x.ai/](https://console.x.ai/)
*   **申請步驟**：
    1.  登入並進入 X.AI 控制台申請金鑰（格式為 `xai-...`）。

### 6. Anthropic (Claude 官方)
寫作與文學分析最強模型
*   **申請網址**：[https://console.anthropic.com/settings/keys](https://console.anthropic.com/settings/keys)
*   **申請步驟**：
    1.  建立開發者帳號，在 API Keys 頁面生成 `sk-ant-...` 金鑰。需要綁定信用卡並儲值。

---

## 💡 小提示（安全防範）
*   **請妥善保管您的 API 金鑰**，不要在網路上公開（例如上傳到 GitHub 公開 Repo 中）。
*   在複製金鑰到 App 中時，請確保**沒有複製到前後的引號或空格**。本 App 已內建引號自動清洗功能，但仍建議手動確認以確保最穩定的連線。
