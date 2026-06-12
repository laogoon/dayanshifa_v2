# 大衍筮法 — 易經卜卦與 AI 解卦 App

本專案是一款基於易經「大衍筮法」（五十根算籌起卦原理）設計的卜卦與解卦應用程式。專案中收錄了兩種不同開發框架的版本：全新重構的 **Flutter 行動端版本**，以及早期開發的 **Python Kivy 版本**。

---

## 📂 專案目錄結構

```text
iching_apk/
├── README.md                 # 本說明文件（專案總覽）
├── README_AI_Guide.md         # AI 解卦功能與 API 金鑰申請指南
├── iching_app/               # 【新版】Flutter 專案目錄（主要開發與維護版本）
│   ├── lib/                  # Flutter 程式碼（Dart）
│   └── assets/               # 卦象資料、圖片等靜態資源
├── iching_kivy/              # 【舊版】Python Kivy 專案目錄（歷史備份存檔）
│   ├── main.py               # Kivy 入口程式碼
│   └── ui/                   # Kivy 介面設計檔案
└── apk/                      # 編譯產出的安裝包備份目錄
```

---

## 📱 版本說明

### 1. 🌟 新版：Flutter 實作 (`iching_app/`) — 推薦使用
採用 Flutter 跨平台框架進行全新重構，擁有更現代、流暢的視覺體驗，並整合了強大的 AI 智慧解卦系統。

* **核心功能**：
  * **大衍筮法起卦**：模擬傳統揲蓍法，分二、掛一、揲四、歸奇，十八變而成卦。
  * **智慧 AI 解卦**：支援多個主流 AI 供應商（Google Gemini、OpenRouter、DeepSeek、OpenAI、Anthropic Claude、Grok 等）。
  * **模型智慧排序**：根據中文解析能力、模型發布時間、免費可用性與上下文長度自動加權排序。
  * **狀態標籤顯示**：模型選單中直觀顯示 `[FREE 免費]`、`[NEW 最新]`、`[多模態]` 等標籤。
  * **歷史紀錄與儲存**：可保存每次的卜卦結果，並支援將 AI 解卦報告匯出為 **純文字 (.txt)** 或 **Markdown (.md)** 格式。
* **快速開始**：
  ```bash
  cd iching_app
  flutter pub get
  flutter run
  ```
* **打包指令**：
  * Android APK (分包瘦身)：`flutter build apk --release --split-per-abi`
  * Android App Bundle (上架)：`flutter build appbundle --release`
  * iOS IPA (需在 Mac 執行)：`flutter build ipa --release`

### 2. 🍂 舊版：Python Kivy 實作 (`iching_kivy/`)
專案早期使用 Python + Kivy 框架開發的跨平台版本。已移入專屬資料夾作為歷史存檔。

* **核心功能**：使用 Kivy 進行基礎起卦與解卦模擬。
* **快速開始**：
  ```bash
  cd iching_kivy
  pip install -r requirements.txt
  python main.py
  ```

---

## 🔑 AI 設定與金鑰申請
如需使用新版 Flutter App 中的 AI 解卦功能，請參閱根目錄下的說明手冊：
👉 **[README_AI_Guide.md](./README_AI_Guide.md)** 

手冊中詳細說明了：
1. 如何在 App 內設定您的預設 AI 供應商與偏好模型。
2. 如何申請免費的 OpenRouter API 金鑰、Google Gemini 金鑰以及 DeepSeek、OpenAI 等金鑰。
