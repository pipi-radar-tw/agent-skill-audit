# Sample Report 1｜AI Agent Skill Security & Quality Audit

> Sample report based on a real audit of our own skill library (2026-12-13). Client reports use the same format and standards on your repo.

## 一句話結論

13 個技能裡 5 個零分、4 個低風險、1 個中風險、3 個被掃描器判為最高風險；逐條人工複核後，3 個「最高風險」全部是可解釋的已知風險面或誤報（本機 bytecode、防禦性內容觸發），沒有發現惡意行為。**掃描分數不能直接當結論，人工判讀才是交付價值。**

## 審計方法（客戶可複現）

| 項目 | 做法 |
|---|---|
| 工具 | NVIDIA SkillSpector 2.13.9（Apache-2.0，https://github.com/NVIDIA/SkillSpector），釘版安裝 |
| 模式 | `--no-llm` 純靜態掃描：不把客戶內容送給外部模型、不需 API key |
| 隔離 | 先隔離 clone／複製到審計目錄，掃描前不執行任何被審程式 |
| 判讀門檻 | 0–20 低風險直接進評分；21–50 中風險逐條複核並寫接受理由；≥51 高風險不安裝／不啟用，除非人工複核證明誤報並建立 baseline |
| 人工複核 | 高分項逐條對照原始碼，區分「真風險／已知風險面／誤報」，不自動卸載、不自動放行 |
| 更新紀律 | 技能每次更新重掃；低分不取代逐行審計 |

## 掃描結果（2026-12-13 實掃）

| 技能 | 分數 | 等級 | 主要觸發項 | 人工判讀 |
|---|---|---|---|---|
| debugging-and-error-recovery | 0 | 低 | — | 通過 |
| planner-worker-split | 0 | 低 | — | 通過 |
| project-evaluation | 0 | 低 | — | 通過（另修 frontmatter 缺失，見下） |
| radar-search | 0 | 低 | — | 通過 |
| residential-ip-check | 0 | 低 | — | 通過 |
| test-driven-development | 7 | 低 | 少量引用 | 通過 |
| darwin-skill（釘版 @92669bde） | 19 | 低 | 未安裝件的解析限制 | 通過；版本檢查已關閉、截圖件未安裝 |
| muse-video-prompt-skill | 20 | 低 | — | 通過，邊界值留意更新重掃 |
| performance-optimization | 20 | 低 | RP1 未釘版 npx 引用 ×5 | 通過但建議釘版，避免上游漂移 |
| code-review-and-quality | 45 | 中 | RP1 未釘版 npx ×4、AE1、EA4 | 逐條複核後接受；建議釘版 |
| jina-reader | 87 | 最高 | `__pycache__` bytecode（SC8/SC9）、curl subprocess、未宣告 tool scope | 已知風險面：高分主因是本機執行產生的 bytecode，非上游隨附 |
| muse-xkit | 100 | 最高 | bytecode ×3（HIGH）、subprocess ×12、env→subprocess 污點流 ×11、外部傳輸 ×4 | 已知風險面：可選 env 指令預設關閉、第三方查詢腿可全關；與先前人工審計一致 |
| security-and-hardening | 100 | 最高 | AE1 ×15、PE3 ×5、SSRF／YR4／MP3 | 誤報：防禦性內容在談 prompt injection、SSRF、.env 管理而觸發 |

## 三個值得客戶付費的判讀（不是掃描器給的）

1. **bytecode 假高分**：jina-reader 與 muse-xkit 的 HIGH 全部來自本機執行產生的 `__pycache__/*.pyc`，不是上游隨附檔案。處置是清 bytecode 後重掃、之後以 `PYTHONDONTWRITEBYTECODE=1` 執行，而不是把技能判死刑。
2. **防禦內容誤報**：security-and-hardening 談的是「如何防 SSRF／prompt injection」，掃描器把防禦敘述當攻擊敘述。處置是人工抽查後建 baseline 接受已知項，更新時只看新增觸發。
3. **未釘版引用是真風險**：performance-optimization 與 code-review-and-quality 的 RP1（未釘版 npx）分數不高，卻是唯一會隨上游更新 silently 改變行為的項目。處置優先級高於兩個 100 分。

## 附帶品質檢查（同場實測）

- darwin-skill `check` 體檢 13 個技能：0 錯誤 0 警告（修復後）。
- 體檢抓到 project-evaluation 缺 frontmatter——缺了就不會被技能系統發現，等於裝了沒用。已修復並重驗。
- 驗證三步已制度化：改技能先留快照、考題封存、獨立盲測，過了才保留，沒過回滾。

## 修復清單（按優先級）

| 優先級 | 動作 | 驗收方式 |
|---|---|---|
| P1 | 未釘版 npx 引用改釘版（2 個技能、共 9 處） | 重掃 RP1 歸零 |
| P2 | 清 `__pycache__` 後重掃 jina-reader／muse-xkit，建 baseline | 分數回落至已知風險面水準，HIGH 歸零 |
| P3 | security-and-hardening 建 baseline 接受防禦內容觸發 | 更新重掃只報新增項 |
| P4 | 每個技能補 test-prompts，納入盲測 | darwin check 無提示項 |

## 客戶交付規格（本樣本對應的服務）

- 輸入：客戶的技能目錄或公開 repo 連結（不需交出任何憑證）。
- 輸出：本格式報告——分數表、逐條判讀（真風險／已知面／誤報）、優先級修復清單、baseline 建議。
- 邊界（誠實）：純靜態掃描＋人工複核，不執行被審程式、不做動態滲透；低分不保證無惡意，只代表已知模式未觸發。需要動態驗證另行報價。
- 週期：單庫 1 個工作天內交付（以本樣本規模為準，大庫另估）。

## 證據與可複現性

- Raw scan JSON available on request with the delivered report.
- 工具版本：SkillSpector v2.13.9，`skillspector --version` 已驗證
