# 佛光校園智慧服務系統

用校園情境學資料結構的互動網站，把佇列、二元搜尋樹、鏈結串列和堆疊變成看得見的動畫。

## 功能

- 討論室叫號（Queue）
- 圖書館索書號檢索（BST），含走訪動畫
- 個人行事曆（Linked List）
- 校園導覽返回鍵（Stack）
- JSON 指令終端機、時間複雜度對照表
- AI 老師，依目前畫面回答問題

## 開始使用

需要 Node.js 20 以上。

```bash
git clone https://github.com/cometjolin-cmyk/Foguang-Campus-Intelligent-Service-System.git ./Foguang-Campus-Intelligent-Service-System
cd ./Foguang-Campus-Intelligent-Service-System
npm install
cp .env.example .env    # 再把 .env 裡的 GEMINI_API_KEY 換成自己的金鑰
npm run dev
```

打開 http://localhost:3000 。

金鑰可以到 [Google AI Studio](https://aistudio.google.com/api-keys) 申請。沒有金鑰仍可操作四種資料結構，只有 AI 老師不能用。 不要把 `.env` 上傳到 GitHub。

只想看 Python 版的資料結構：

```bash
python3 campus.py
```

它會讀取 `test_input.json` 並印出結果。

建置正式版本：`npm run build`，結果在 `dist/`。

## 怎麼用

1. 從上方選一種資料結構。
2. 新增、刪除或搜尋資料，觀察動畫。
3. 看不懂就問右側的 AI 老師。

## 使用技術

React、TypeScript、Vite、Tailwind CSS、Express、Mermaid、Python、Gemini API

## 檔案說明

`campus.py`（四種資料結構的 Python 實作）、`server.ts`（AI 老師後端）、`src/components/`（各種視覺化）

## 已知限制

- 這是課程學習作品，沒有連到佛光大學的真實系統。
