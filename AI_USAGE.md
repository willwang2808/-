
## Week 09：期中資料前處理報告與 AI 協作紀錄

### 1. 使用的 AI 工具

ChatGPT（OpenAI）

### 2. 使用 AI 的目的

本週主要使用 ChatGPT 協助完成期中資料前處理報告，包括整理 PDF 批次處理成果、分析資料品質指標、檢查指定 Chunk，以及確認報告內容是否符合老師的要求。

### 3. AI 協助的具體過程

**（1）統計資料集**

使用 AI 協助撰寫 Python 程式，讀取 `data/processed/` 下的 JSON 檔案，統計三個類別的 Raw 與 Cleaned Chunk 數量。

實際執行結果：

| 類別 | Raw | Cleaned |
|---|---:|---:|
| Academic_Affairs | 96 | 91 |
| Library_Information | 248 | 233 |
| Student_Affairs | 66 | 61 |
| **總計** | **410** | **385** |

清洗後共減少 25 個 Chunk，約 6.10%。

**（2）解讀品質評估指標**

將 Notebook 產生的儀表板及 `metrics.json` 數值提供給 AI，協助解讀 Median Length、TAR、SDV 與 Shannon Information Entropy。

AI 指出 Chunk 長度中位數由 204 增加至 230，但不能只根據長度增加就判定清洗成功。

**（3）檢查指定 Chunk**

依學號 `U12627003` 與 SEED `1106`，執行 `09_midterm_chunks.ipynb`。

指定的很長 Chunk 長度為 8,506 字元，驗證碼為 `0e8b1501`；指定的低資訊熵 Chunk 內容為 `## 第一篇 總則`，驗證碼為 `818d8246`。

AI 協助我理解過長表格與只有標題的 Chunk 對後續問答檢索的影響。

**（4）發現清洗後仍存在的問題**

使用 AI 協助撰寫檢查短 Chunk 的 Python 程式，在《圖書館管理作業規範》中找到異常的 `## criticism.`。

接著檢查 Markdown 第 261～265 行，確認英文 `self-criticism` 被拆開，且後半段被錯誤標記成二級標題。

這顯示即使 TAR 達到 100%，資料仍可能存在錯誤切分。

### 4. 人工查證與修正

本次沒有直接接受 AI 的所有判斷，而是使用 PowerShell、Python、Markdown、JSON 與 VS Code 比對畫面檢查實際資料。

例如，AI 提供的第一版統計程式因 PowerShell 管線處理中文字元而出現檔名錯誤；後來改用英文文件編號及 `glob()` 尋找檔案，才成功取得正確結果。

另外，原先考慮使用重複標題作為殘留問題，但重新檢查後沒有找到相同內容，因此改以實際存在的 `## criticism.` 作為分析案例。

### 5. AI 協作心得

這次最大的收穫，是學會將 AI 當成程式除錯與資料分析的輔助工具，而不是直接相信 AI 的所有結論。

AI 可以快速提供統計程式、分析方向及正則表示式修改建議，但最後仍必須回到實際執行結果與原始文件核對。

尤其是資料品質指標，即使 TAR 達到 100%，也不能保證每個 Chunk 都保有完整語意。

未來我會持續結合 AI、程式測試及人工查證，提高 NLP 資料前處理的可靠性。
## Week 10：關鍵字檢索

- **我完成的內容**：使用 TF-IDF 和 BM25 搜尋校規資料，完成 TODO 1、2。
- **AI 協助部分**：協助檢查 BM25 程式錯誤、修正分數計算與排序，並整理自動驗收方式。
- **是否一次成功**：否。第一次執行出現 Ellipsis 相關錯誤，修改後才通過。
- **我如何驗證**：實際執行 Notebook，確認老師的 1-B 檢查顯示完成，並確認沒有執行錯誤。
- **下次改進**：先完成 TODO，再執行整份程式，避免因為未填寫的內容中斷。


## Week 11 語意檢索與比較

- 我完成的內容: Cosine, Dense retrieval, 30 Top-3 assessments, 2 custom questions, and reflections.
- AI assistance: code debugging, evidence review, and output validation.
- First attempt successful: No; placeholders and script errors required fixes.
- Verification: entire notebook executed without saved errors; comparison JSON validated.
- hit@3: TF-IDF 40%, BM25 50%, Dense 80%.


## Week 12: AI Usage Record

- Work: fixed-size chunking, vector indexing, hit@k evaluation and four-strategy comparison.
- AI help: TODO code completion guidance, error checks, notebook execution and documentation.
- First try successful? No. The download path initially failed; fixed with archive discovery.
- Verification: notebook executed with zero errors; JSON checked against actual results; reflections recorded in the teacher cell.
- Improvement: validate input paths, TODO cells and expected artifacts before running expensive embeddings.

### Week 14: RAG Pipeline
使用 AI 協助完成 retrieve、build_prompt、rag 的程式填寫、除錯，以及整理實際測試結果與反思文字。11題與3題自訂測試的模型回答均為本人環境實際執行所得；最終引用內容應以正式校規原文核對。
