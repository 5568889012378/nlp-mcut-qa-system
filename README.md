
### Week 4 / 8: Data Ingestion & Topology-Aware Chunking
- [✅] **環境建置與版控防護**：更新 `.gitignore` 成功阻擋原始 PDF 與暫存 JSON，並保留 `.keep` 目錄結構。
- [ ] **資料擷取與合併**：任務 1-A 頁首頁尾清除、1-B 雙語標題合併、1-C 雙語條文合併 (完成者分別打勾)。
  - [✅] 1-A
  - [✅] 1-B
  - [✅] 1-C
- [ ] **結構健全度 (Mechanical Sanity)**：
  - [✅] 拓撲錨定率
  - [✅] 運用「中位數 (Median)」計算文本長度。
- [ ] **語意品質 (Semantic Quality)**：
  - [✅] (選修) 成功計算 Shannon Information Entropy (夏農資訊熵)，比較 Cleaned 與 Raw 資料的中位數資訊熵。
- [ ] **觀測儀表板與報告**：
  - [✅] 成功繪製 4 拼圖資料觀測儀表板 (4-Panel Dashboard)。
  - [✅] 成功將核心評估指標匯出為根目錄下的 `metrics.json`。

```

### 下課前檢查清單

- [✅] 所有 7 個 `TODO` 檢查都通過，notebook **保留輸出**並存檔
- [✅] 反思 3 題已作答
- [✅] `week10_retrieval_comparison.json` 已產生
- [✅] `requirements.txt` 和 `.gitignore` 已更新（由 `10_0_setup.ipynb` 自動完成）
- [✅] `AI_USAGE.md` 已新增 **Week 10** 段落：今天哪些地方問了 AI、AI 的回答哪裡正確或錯誤、你如何查證
- [✅] `README.md` 已更新：新增 **Week 10** 的說明（本週完成的內容、新增的檔案）
- [✅] commit & push，並**打開 GitHub 網頁確認**檔案已經上傳

```text
### Week 12: Chunking Strategies & Vector Index
- [✅] **依結構切塊**：執行 `src/rechunk_v2.py`，產生 `data/processed_v2/`（策略 C、D）
- [✅] **固定長度 + 重疊**：完成 `fixed_chunks`（策略 B）
- [✅] **向量索引**：儲存 `data/embeddings/week12_v2_emb.npy`（策略 D，第 14 週使用）
- [✅] **自動評估**：完成 `hit_at_k`、`topk_chars`，比較 4 種策略
  | 策略 | hit@3 | hit@5 |
  |---|---|---|
  | A 第8週 |  |  |
  | B 固定長度+重疊 |  |  |
  | C 依條文(無標題) |  |  |
  | D 依條文+標題 |  |  |
- [✅] **自己出題**：2 題，看 A、B、D 的排名
- [✅] (選做) 改一個設定再比較一次
```

### Week 14: RAG Pipeline
- [✅] **檢索 R**：使用第 12 週的策略 D 向量索引，取前 5 個相關條文片段。
- [✅] **組合提示 A**：將檢索結果組成提示，使用中文 `embed_text` 作為條文內容。
- [✅] **生成 G**：使用 Groq `openai/gpt-oss-120b` 生成回答，要求引用條號；找不到依據時回答找不到。
- [✅] **11 題測試**：有答案題答對 6 / 8；校規未涵蓋題回答找不到 3 / 3。另有 2 題校規有答案但檢索未命中（Q08、N11）。
- [✅] **自己出 3 題並親自查證**：公假時數、機車停車證交通安全講習、校慶演唱會歌手；兩題條文查證正確，第三題校規未提供答案且系統回答找不到。
- [✅] Streamlit 網頁介面：`app/app.py`，含 3 個直接查詢的範例問題及 Top K（1–10）滑桿（`streamlit run app/app.py`）；截圖 `app/screenshot.png` 尚待完成
