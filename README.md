# LangChain RAG Local LLM

此專案使用 LangChain 自建本機 Retrieval-Augmented Generation（RAG）流程：讀取 PDF、切割文字、透過 Hugging Face Embedding 建立向量、以 Chroma 儲存索引，最後由 Llama.cpp 載入本機 GGUF 大型語言模型進行文件問答。所有推論都可在地端執行，不需要把文件內容傳送到雲端 API。

## 技術架構

```text
PDF
  ↓ PyMuPDFLoader
文字切割 RecursiveCharacterTextSplitter
  ↓
Embedding（BAAI/bge-base-en）
  ↓
Chroma Vector Database
  ↓ 相似度檢索
LangChain RAG Chain + 本機 GGUF LLM
  ↓
依文件內容回答
```

## 專案需求

- Windows 10/11
- Python 3.13（建議使用 64 位元版本）
- 至少建議 16 GB RAM
- 足夠存放 Embedding、GGUF LLM 與 Chroma 資料庫的磁碟空間
- 若 `llama-cpp-python` 沒有可用的預先編譯套件，系統需具備相容的 C/C++ 建置工具

> 原始 Notebook 是以 Python 3.11 開發。相依套件版本大致依原環境整理；`llama-cpp-python` 使用可在 Python 3.13 執行的 `0.3.38` CPU wheel。

## 從 GitHub 下載與安裝

```powershell
git clone <https://github.com/gwendolyntsao25-cyber/langchain-rag-local-llm>
Set-Location langchain-rag-local-llm
py -3.13 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

如果 PowerShell 阻擋啟用環境，可只執行一次：

```powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
```

## 準備檢索資料

專案附帶公開資料 `ghg-protocol.pdf`。若資料允許公開，才應提交到 GitHub；其他新增 PDF 預設會被 `.gitignore` 忽略。

可直接使用預設 PDF，也可以：

1. 將新 PDF 放在專案內。
2. 設定 `RAG_PDF_PATH` 指向新檔案。
3. 刪除舊的 `db\`，再執行 Notebook 重建向量資料庫。

```powershell
$env:RAG_PDF_PATH = "C:\data\new-document.pdf"
Remove-Item -Recurse -Force .\db -ErrorAction SilentlyContinue
```

## 安裝地端模型

模型檔案不提交至 GitHub。啟用 `.venv` 後，可執行以下 Python 指令將目前使用的模型下載到專案的 `models\`：

```powershell
python -c "from huggingface_hub import snapshot_download; from pathlib import Path; p=Path('models'); snapshot_download(repo_id='BAAI/bge-base-en', local_dir=p/'bge-base-en'); snapshot_download(repo_id='Qwen/Qwen2.5-7B-Instruct-GGUF', local_dir=p/'Qwen2.5-7B-Instruct-GGUF', allow_patterns=['*q3_k_m.gguf'])"
```

若 Hugging Face repository 需要授權，請先接受模型授權並登入：

```powershell
python -c "from huggingface_hub import login; login()"
```

預設路徑可在環境變數中修改：

```powershell
$env:RAG_EMBEDDING_MODEL = "C:\models\bge-base-en"
$env:RAG_LLM_MODEL = "C:\models\Qwen2.5-7B-Instruct-GGUF\qwen2.5-7b-instruct-q3_k_m.gguf"
```

也可以參考 [.env.example](.env.example)。Notebook 讀取的是作業系統環境變數；使用 `.env` 時，需先由終端機或其他工具載入內容。

## 如何選擇模型

### Embedding Model

目前的 `BAAI/bge-base-en` 是英文文件的均衡選擇，輸出向量維度為 768：

| 資料特性 | 建議 |
| --- | --- |
| 英文文件、一般語意搜尋 | `BAAI/bge-base-en` |
| 英文較小型裝置或想節省資源 | `sentence-transformers/all-MiniLM-L6-v2` |
| 中英文或其他多語文件 | `BAAI/bge-m3` |
| 專業領域且願意額外調整 | 使用該領域微調過的 Embedding model |

更換 Embedding model 後，向量維度通常會改變，因此必須刪除 `db\` 並重建；也建議更新 `collection_name`，避免新舊向量混用。

### LLM / GGUF

目前的 `Qwen2.5-7B-Instruct-Q3_K_M` 屬於小型、高壓縮模型，適合 16 GB RAM 電腦、快速測試與單純問答。量化等級越高，例如 `Q8`，品質通常較好，但需要更多記憶體；`Q3/Q4` 則較省資源。

| 模型規模 | 適合情境 | 約略記憶體需求 |
| --- | --- | --- |
| 3B 以下 Q4 | 測試、低階硬體、簡短問題 | 約 4–6 GB |
| 7B Q3/Q4 | 目前配置，適合一般文件問答 | 約 6–10 GB |
| 14B Q4 | 多頁文件綜合、較複雜推理 | 約 12–16 GB |
| 32B Q4 或以上 | 長篇綜合、專業推理、較高答案品質 | 約 24 GB 以上 |

建議在以下情況換成較大模型：

- 需要跨多個段落整合、比較或推理。
- 回答常遺漏細節、誤解中文／英文專業語句或無法遵循格式。
- 文件包含大量法律、會計、工程或其他專業術語。
- 可提供 32 GB 以上 RAM，且可接受較慢的回應速度。

若只是改善檢索內容，優先調整切片方式、`k` 值、重新排序與 Prompt；換大模型不一定能補救檢索不到正確段落的問題。

## 執行

1. 啟用 `.venv`。
2. 安裝或註冊 Notebook kernel：

   ```powershell
   python -m ipykernel install --user --name langchain-rag-local-llm --display-name "langchain-rag-local-llm"
   ```

3. 用 VS Code 開啟 `rag.ipynb`，選擇 `.venv` 或 `langchain-rag-local-llm` kernel。
4. 依序執行 Notebook cells。

第一次執行會讀取 PDF、建立 Embedding 並將向量資料寫入 `db\`；後續重建資料庫前，刪除該目錄以避免重複資料。

## 更換檢索資料或主題

切換到另一份文件或另一個專業主題時，依需求修改以下位置：

1. **文件來源**：設定 `RAG_PDF_PATH`，或修改 Notebook 的預設 PDF 路徑。
2. **文字切片**：在 `RecursiveCharacterTextSplitter` 調整 `chunk_size` 與 `chunk_overlap`。技術規格可從 500–1000 字元開始；短公告或條款可使用較小區塊。
3. **Embedding model**：依文件語言及領域更換 `RAG_EMBEDDING_MODEL`。
4. **向量資料庫**：每次更換文件或 Embedding 後刪除 `db\`；需要同時保留多個主題時，為各主題設定不同的 `collection_name`。
5. **Prompt 主題設定**：更新 Notebook 的 `llama_prompt` 與 `default_prompt`，把 GHG 專業角色、回答規則與限制改成新主題，例如法規、產品規格或內部知識庫。
6. **檢索數量**：可在 `vectordb.as_retriever()` 設定 `search_kwargs={"k": 4}`，結果不足時增加 `k`；上下文過雜時降低。
7. **測試問題**：更新最終 cell 的 `query`，準備幾個答案已知的問題確認檢索與回答品質。
8. **LLM 模型**：依問題複雜度更換 `RAG_LLM_MODEL`；更換模型時確認 Prompt 格式適合該模型家族。

建議每次調整後都先清除 `db\`，否則 Chroma 可能保留舊文件或混用舊向量。


