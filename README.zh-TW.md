<p align="center">
  <img src="docs/assets/readme-banner.svg" alt="Local GitHub Library — 本機優先的 GitHub 專案工作台" width="100%">
</p>

<h1 align="center">Local GitHub Library</h1>

<p align="center">
  <strong>發現值得關注的專案，觀察 Star 成長，並整理成自己的本機資料庫。</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/version-0.4.3-ff7a45?style=flat-square" alt="版本 0.4.3">
  <img src="https://img.shields.io/badge/platform-Windows%2010%2F11%20x64-111816?style=flat-square&logo=windows&logoColor=white" alt="Windows 10/11 x64">
  <img src="https://img.shields.io/badge/runtime-.NET%2010-512bd4?style=flat-square&logo=dotnet&logoColor=white" alt=".NET 10">
  <img src="https://img.shields.io/badge/data-local--first-c5f36b?style=flat-square" alt="本機優先">
</p>

<p align="center">
  <a href="README.en.md">English</a>
  ·
  <a href="README.md">简体中文</a>
  ·
  <strong>繁體中文</strong>
</p>

<p align="center">
  <a href="https://github.com/huaaorain/local-github-library/releases/latest"><strong>下載最新版本</strong></a>
  ·
  <a href="#user-content-features">核心能力</a>
  ·
  <a href="#user-content-screenshots">介面預覽</a>
  ·
  <a href="#user-content-quick-start">快速開始</a>
  ·
  <a href="#user-content-github-login">GitHub 登入</a>
  ·
  <a href="#user-content-releases">所有版本</a>
  ·
  <a href="https://github.com/huaaorain/local-github-library/issues">回報問題</a>
</p>

---

> [!TIP]
> **適合**需要跨主題探索專案、追蹤 Star 變化，並長期整理倉庫的人。
> **不取代** Git 用戶端、程式碼編輯器或 GitHub 網站本身。

<a id="problems"></a>

## 💡 解決的問題

GitHub 適合找到一個倉庫，卻不擅長回答跨主題、跨時間的問題：

- 某個技術領域目前 Star 最高的專案有哪些？
- 持續關注的專案，一週或更久之後成長了多少？
- 全站最近一天、一週或一年，哪些專案正在快速上升？
- 如何把搜尋結果、收藏和 Star 快照長期保存在自己的電腦上？

**Local GitHub Library** 把這些任務放進一個不需要資料庫、不需要強制雲端帳戶的 Windows 桌面工具。GitHub 登入是選用功能；業務資料繼續使用 TXT、JSON、JSONL 和 ZIP 等一般檔案，便於查看、備份和移轉。

## ✅ 已驗證的優點

- ✅ GitHub Token 失效後會自動切換為匿名請求，仍可繼續搜尋公開倉庫。
- ✅ 搜尋記錄、收藏、Star 快照、報告和筆記保存在本機檔案中。
- ✅ 未登入 GitHub 或未安裝本機 LLM 時，核心搜尋、收藏和榜單仍可使用。

<a id="features"></a>

## ✨ 核心能力

<table>
  <colgroup>
    <col width="160">
    <col>
  </colgroup>
  <thead>
    <tr>
      <th>模組</th>
      <th>功能說明</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><strong>主&#8239;題&#8239;搜&#8239;尋</strong></td>
      <td>優先透過 GitHub Topics 找出領域，再用名稱與描述補充候選並過濾無關匹配；精確結果不足時可修正 1–2 個字元的英文拼寫錯誤。點擊「倉庫」依匹配度排序，點擊「Star」嚴格依數值排序，並可產生 TXT 報告。</td>
    </tr>
    <tr>
      <td><strong>*GitHub&#8239;登入</strong></td>
      <td>使用 Fine-grained Personal Access Token 驗證 GitHub 帳號；登入後可搜尋有權限存取的私有倉庫，並顯示帳號狀態和登出入口。Token 使用 Windows DPAPI 加密，不會進入報告或設定匯出包。</td>
    </tr>
    <tr>
      <td><strong>Star&#8239;趨&#8239;勢</strong></td>
      <td>為同一主題保存歷史快照；間隔至少 7 天後，可在本機計算 Star 成長排行。</td>
    </tr>
    <tr>
      <td><strong>全&#8239;站&#8239;排&#8239;行</strong></td>
      <td>查看日、週、月、雙月、半年和一年的 Star 增量榜，也可單獨查看目前 Star 總榜。</td>
    </tr>
    <tr>
      <td><strong>本&#8239;機&#8239;收&#8239;藏</strong></td>
      <td>建立、重新命名或刪除自訂目錄，搜尋、批次收藏並跳過重複倉庫；可長按目錄名稱調整目錄順序，也可長按倉庫名稱調整專案順序，清單以緩動動畫平滑重排。支援專案備註、備註圖示和帶時間戳的 TXT 備註匯出。</td>
    </tr>
    <tr>
      <td><strong>本&#8239;機&#8239;筆&#8239;記</strong></td>
      <td>使用目錄樹整理筆記，在 Markdown 正文中插入圖片、加粗文字和設定顏色；支援 Ctrl+S、定時自動儲存、圖片複製、縮放、右鍵操作和拖動排序。每則筆記儲存為同名 Markdown 檔案與獨立 images 目錄；加密筆記的正文和圖片都以密文保存，必須輸入密碼才能查看。</td>
    </tr>
    <tr>
      <td><strong>專&#8239;案&#8239;概&#8239;述</strong></td>
      <td>從 README 擷取專案概述，在倉庫詳情中了解專案功能。</td>
    </tr>
    <tr>
      <td><strong>*本機 LLM</strong></td>
      <td>匯入選用模型後，在本機產生中文摘要與翻譯。</td>
    </tr>
    <tr>
      <td><strong>資&#8239;料&#8239;移&#8239;轉</strong></td>
      <td>將報告、查詢記錄、收藏及備註、Star 快照和榜單快取打包為 `.ghconfig`，匯入前自動備份。</td>
    </tr>
    <tr>
      <td><strong>設&#8239;定&#8239;與&#8239;托&#8239;盤</strong></td>
      <td>頂部齒輪集中管理 LLM、設定匯入匯出、文件庫和開機自啟；自動記住三個工作區的面板寬度、視窗尺寸、最大化狀態和各表格欄寬。可自訂全域呼出快速鍵（預設 Ctrl+Shift+D），從工作列或托盤還原視窗，並設定關閉視窗時最小化到托盤或完全結束。淺色與深色主題可隨時切換。</td>
    </tr>
  </tbody>
</table>

<sub>\* 選用功能，未登入 GitHub 或未安裝本機 LLM 不影響核心搜尋、收藏、榜單和報告。</sub>

<a id="workflow"></a>

## 🧩 功能流程

![Local GitHub Library 功能流程示意](docs/assets/workflow.svg)

_上圖是依據目前原始碼與公開功能說明繪製的流程示意，不是軟體介面截圖。_

從 GitHub API 與公開日榜取得資料，在工作台中形成搜尋、趨勢、收藏和摘要，再把研究記錄整理為依目錄層級保存的本機 Markdown 筆記。網路資料用於發現，本機筆記、快照與報告負責持續追蹤。

<a id="preview"></a>
<a id="screenshots"></a>

## 🖼️ 介面預覽

| 淺色模式 | 深色模式 |
| --- | --- |
| ![Local GitHub Library 淺色主工作區](docs/assets/main-workflow.png) | ![Local GitHub Library 深色主工作區](docs/assets/main-workflow-dark.png) |

![Local GitHub Library 筆記工作區](docs/assets/notes-workbench.png)

_截圖使用非敏感示範資料。筆記頁展示目錄樹、富文字工具列、本機 Markdown 編輯和加密筆記入口。_

<a id="quick-start"></a>

## 🚀 快速開始

### 1. 下載

| 發佈包 | 大小 | 適用情境 |
| --- | ---: | --- |
| [LocalGithubLibrary-0.4.3-win-x64.zip](https://github.com/huaaorain/local-github-library/releases/download/v0.4.3/LocalGithubLibrary-0.4.3-win-x64.zip) | 約 83.3 MB | 首次安裝或完整更新；包含程式、執行環境和授權條款，需完整解壓縮 |
| [GitHubTopicReports.exe](https://github.com/huaaorain/local-github-library/releases/download/v0.4.3/GitHubTopicReports.exe) | 約 81.3 MB | 已有同層 `runtimes` 目錄時，只替換主程式 |
| [Qwen2.5-1.5B-Instruct-Q4_K_M.ghllm（選用）](docs/models/README.md) | 1.04 GB | 選用的本機翻譯與摘要功能；獨立下載，程式升級時無需重下 |

### 2. 解壓縮並執行

完整解壓縮到具有寫入權限的一般目錄，執行 `GitHubTopicReports.exe`。

> [!IMPORTANT]
> 請保留 EXE 同層的 `runtimes` 目錄。不要只移動或複製 EXE 檔案。

### 3. 查找第一個專案

進入「查找」頁，在「搜索主题」輸入 `unity`，選擇傳回數量並點擊「开始查找」。查詢完成後，結果表會顯示倉庫名稱和 Star 數量，點擊一列即可查看倉庫詳情。

左側「查询记录」會保留這次查詢，TXT 報告儲存在程式旁的 `GitHubReports/Reports/`。

<a id="github-login"></a>

## 🔑 \* 登入 GitHub 並搜尋私有倉庫

匿名 GitHub API 仍可搜尋公開倉庫。需要提高請求額度或搜尋私有倉庫時，開啟右上角齒輪 `⚙`，進入 **GitHub 帳號 → 登入**，貼上 Personal Access Token 後點擊「驗證並登入」。

<details>
<summary><strong>建立 Fine-grained Personal Access Token</strong></summary>

1. 開啟 [GitHub Fine-grained Token 建立頁面](https://github.com/settings/personal-access-tokens/new)。
2. 在 `Token name` 填入例如 `Local GitHub Library`，並選擇 `Expiration` 有效期。
3. `Resource owner` 選擇個人帳號或需要存取的組織。
4. `Repository access` 選擇 `Only select repositories` 並選擇需要查詢的私有倉庫；確需存取全部倉庫時才選擇 `All repositories`。
5. 在 `Repository permissions` 中把 `Metadata` 設為 `Read-only`，把 `Contents` 設為 `Read-only`。
6. 點擊建立，複製以 `github_pat_...` 開頭的完整 Token。Token 通常只顯示一次。
7. 回到軟體設定，把 Token 貼到密碼框並完成驗證。

`Metadata` 用於讀取倉庫基本資訊，`Contents` 用於讀取 README 和專案詳解。組織可能要求管理員核准 Fine-grained Token。GitHub 官方說明見 [管理 Personal Access Token](https://docs.github.com/authentication/keeping-your-account-and-data-secure/managing-your-personal-access-tokens)。

如果 Fine-grained Token 無法涵蓋所需組織，可使用 [Classic Token](https://github.com/settings/tokens/new) 並勾選 `repo`；該權限範圍較大，請只在確有需要時使用。

</details>

Token 只透過 GitHub API 使用，並使用 Windows DPAPI 依目前 Windows 使用者加密保存。請勿把 Token 寫入報告、Issue 或截圖。

<a id="local-llm"></a>

## 🧠 \* 本機 LLM

`v0.2.0` 加入可選 `.ghllm` 擴充包。安裝後，倉庫詳情可以串流產生中文翻譯和摘要；未安裝時，搜尋、排行、收藏與 README 摘要仍可正常使用。

模型已作為獨立的 GitHub Pre-release 發佈。請從 [LLM 模型庫](docs/models/README.md) 下載，程式升級時可繼續使用已匯入的模型。

<details>
<summary><strong>模型需求與提示詞機制</strong></summary>

- 建議模型：Qwen2.5 1.5B Instruct，Q4_K_M 量化
- 模型大小：約 1.12 GB
- 建議可用記憶體：6–8 GB
- 首次載入：約 2–10 秒
- 摘要與翻譯：約 8–10 秒
- 推理執行環境隨主程式發佈，不需要 OpenAI API Key

模型包與提示詞分開管理。提示詞可匯入、編輯、保存和匯出，並支援：

```text
{{FullName}}      # 必填
{{Description}}
{{Topics}}
{{ReadmeSummary}}
```

模型下載入口見 [LLM 模型庫](docs/models/README.md)，完整打包與驗證規則見 [docs/LLM_PACKAGE.md](docs/LLM_PACKAGE.md)。匯入模型和提示詞時，請開啟頂部齒輪中的「匯入 LLM」。

</details>

<a id="privacy"></a>

## 🛡️ 資料與隱私

程式在 EXE 旁維護 `GitHubReports/`：

```text
GitHubReports/
  Reports/               # 主題、收藏與總榜報告
  Data/
    搜索记录.txt
    star-snapshots.jsonl
    favorites.json
    app-settings.json
    github-auth.bin       # DPAPI 加密的 GitHub 登入憑證
    global-daily-ranks.zip
    error.log
  Backups/               # 匯入設定前自動產生
  LLM/
    Packages/            # 可選本機模型
    prompt.txt
  Notes/                 # 目錄化本機筆記
    專案資料/
      需求拆解/
        需求拆解.md
        images/
    加密空間/
      私密筆記/
        私密筆記.md.enc
        images/
          *.png.enc
```

- GitHub Token 透過軟體設定登入，並加密保存在 `github-auth.bin`；進階使用者仍可使用 `GITHUB_TOKEN` 或 `github-token.txt`。
- `.ghconfig` 不匯出 Token、GitHub 登入憑證和錯誤記錄。
- 匯入前自動備份，並驗證格式、大小與路徑安全。
- 報告、收藏和 Star 快照不會上傳到第三方分析或推理服務。

<a id="all-releases"></a>
<a id="releases"></a>

## 📦 所有版本

<!-- release-catalog:start -->
最新版本: [Local GitHub Library v0.4.3](https://github.com/huaaorain/local-github-library/releases/tag/v0.4.3)

| 版本 | 發佈時間 | 發佈說明 |
| --- | --- | --- |
| `v0.4.3` | 2026-12-18 | [開啟](https://github.com/huaaorain/local-github-library/releases/tag/v0.4.3) |
| `v0.4.2` | 2026-12-14 | [開啟](https://github.com/huaaorain/local-github-library/releases/tag/v0.4.2) |
| `v0.4.1` | 2026-11-27 | [開啟](https://github.com/huaaorain/local-github-library/releases/tag/v0.4.1) |
| `v0.4.0` | 2026-11-24 | [開啟](https://github.com/huaaorain/local-github-library/releases/tag/v0.4.0) |
| `v0.3.1` | 2026-11-23 | [開啟](https://github.com/huaaorain/local-github-library/releases/tag/v0.3.1) |
| `v0.3.0` | 2026-11-20 | [開啟](https://github.com/huaaorain/local-github-library/releases/tag/v0.3.0) |
| `v0.2.7` | 2026-11-19 | [開啟](https://github.com/huaaorain/local-github-library/releases/tag/v0.2.7) |
| `v0.2.6` | 2026-11-06 | [開啟](https://github.com/huaaorain/local-github-library/releases/tag/v0.2.6) |
| `v0.2.5` | 2026-11-06 | [開啟](https://github.com/huaaorain/local-github-library/releases/tag/v0.2.5) |
| `v0.2.4` | 2026-11-05 | [開啟](https://github.com/huaaorain/local-github-library/releases/tag/v0.2.4) |
| `models-qwen2.5-1.5b-v1` | 2026-11-05 | [開啟](https://github.com/huaaorain/local-github-library/releases/tag/models-qwen2.5-1.5b-v1) |
| `v0.2.3` | 2026-11-04 | [開啟](https://github.com/huaaorain/local-github-library/releases/tag/v0.2.3) |
| `v0.2.2` | 2026-11-02 | [開啟](https://github.com/huaaorain/local-github-library/releases/tag/v0.2.2) |
| `v0.2.1` | 2026-10-27 | [開啟](https://github.com/huaaorain/local-github-library/releases/tag/v0.2.1) |
| `v0.2.0` | 2026-10-26 | [開啟](https://github.com/huaaorain/local-github-library/releases/tag/v0.2.0) |
| `v0.1.0` | 2026-10-26 | [開啟](https://github.com/huaaorain/local-github-library/releases/tag/v0.1.0) |

<details>
<summary><strong>全部版本下載</strong></summary>

### Local GitHub Library v0.4.3

發佈說明: [開啟](https://github.com/huaaorain/local-github-library/releases/tag/v0.4.3)

- [FILE_MANIFEST.md](https://github.com/huaaorain/local-github-library/releases/download/v0.4.3/FILE_MANIFEST.md) — 3.2 KB
- [GitHubTopicReports.exe](https://github.com/huaaorain/local-github-library/releases/download/v0.4.3/GitHubTopicReports.exe) — 81.3 MB
- [LICENSE](https://github.com/huaaorain/local-github-library/releases/download/v0.4.3/LICENSE) — 4.5 KB
- [LocalGithubLibrary-0.4.3-win-x64.zip](https://github.com/huaaorain/local-github-library/releases/download/v0.4.3/LocalGithubLibrary-0.4.3-win-x64.zip) — 83.3 MB
- [release-manifest.json](https://github.com/huaaorain/local-github-library/releases/download/v0.4.3/release-manifest.json) — 12.9 KB
- [SHA256SUMS.txt](https://github.com/huaaorain/local-github-library/releases/download/v0.4.3/SHA256SUMS.txt) — 266 B
- [原始碼（zip）](https://github.com/huaaorain/local-github-library/archive/refs/tags/v0.4.3.zip)
- [原始碼（tar.gz）](https://github.com/huaaorain/local-github-library/archive/refs/tags/v0.4.3.tar.gz)

### Local GitHub Library v0.4.2

發佈說明: [開啟](https://github.com/huaaorain/local-github-library/releases/tag/v0.4.2)

- [FILE_MANIFEST.md](https://github.com/huaaorain/local-github-library/releases/download/v0.4.2/FILE_MANIFEST.md) — 3.2 KB
- [GitHubTopicReports.exe](https://github.com/huaaorain/local-github-library/releases/download/v0.4.2/GitHubTopicReports.exe) — 81.3 MB
- [LICENSE](https://github.com/huaaorain/local-github-library/releases/download/v0.4.2/LICENSE) — 4.5 KB
- [LocalGithubLibrary-0.4.2-win-x64.zip](https://github.com/huaaorain/local-github-library/releases/download/v0.4.2/LocalGithubLibrary-0.4.2-win-x64.zip) — 83.3 MB
- [release-manifest.json](https://github.com/huaaorain/local-github-library/releases/download/v0.4.2/release-manifest.json) — 12.9 KB
- [SHA256SUMS.txt](https://github.com/huaaorain/local-github-library/releases/download/v0.4.2/SHA256SUMS.txt) — 266 B
- [原始碼（zip）](https://github.com/huaaorain/local-github-library/archive/refs/tags/v0.4.2.zip)
- [原始碼（tar.gz）](https://github.com/huaaorain/local-github-library/archive/refs/tags/v0.4.2.tar.gz)

### Local GitHub Library v0.4.1

發佈說明: [開啟](https://github.com/huaaorain/local-github-library/releases/tag/v0.4.1)

- [FILE_MANIFEST.md](https://github.com/huaaorain/local-github-library/releases/download/v0.4.1/FILE_MANIFEST.md) — 859 B
- [GitHubTopicReports.exe](https://github.com/huaaorain/local-github-library/releases/download/v0.4.1/GitHubTopicReports.exe) — 81.3 MB
- [LICENSE](https://github.com/huaaorain/local-github-library/releases/download/v0.4.1/LICENSE) — 4.5 KB
- [LocalGithubLibrary-0.4.1-win-x64.zip](https://github.com/huaaorain/local-github-library/releases/download/v0.4.1/LocalGithubLibrary-0.4.1-win-x64.zip) — 83.3 MB
- [release-manifest.json](https://github.com/huaaorain/local-github-library/releases/download/v0.4.1/release-manifest.json) — 2.4 KB
- [SHA256SUMS.txt](https://github.com/huaaorain/local-github-library/releases/download/v0.4.1/SHA256SUMS.txt) — 266 B
- [原始碼（zip）](https://github.com/huaaorain/local-github-library/archive/refs/tags/v0.4.1.zip)
- [原始碼（tar.gz）](https://github.com/huaaorain/local-github-library/archive/refs/tags/v0.4.1.tar.gz)

### Local GitHub Library v0.4.0

發佈說明: [開啟](https://github.com/huaaorain/local-github-library/releases/tag/v0.4.0)

- [FILE_MANIFEST.md](https://github.com/huaaorain/local-github-library/releases/download/v0.4.0/FILE_MANIFEST.md) — 696 B
- [GitHubTopicReports.exe](https://github.com/huaaorain/local-github-library/releases/download/v0.4.0/GitHubTopicReports.exe) — 81.3 MB
- [LocalGithubLibrary-0.4.0-win-x64.zip](https://github.com/huaaorain/local-github-library/releases/download/v0.4.0/LocalGithubLibrary-0.4.0-win-x64.zip) — 83.3 MB
- [release-manifest.json](https://github.com/huaaorain/local-github-library/releases/download/v0.4.0/release-manifest.json) — 1.8 KB
- [SHA256SUMS.txt](https://github.com/huaaorain/local-github-library/releases/download/v0.4.0/SHA256SUMS.txt) — 192 B
- [原始碼（zip）](https://github.com/huaaorain/local-github-library/archive/refs/tags/v0.4.0.zip)
- [原始碼（tar.gz）](https://github.com/huaaorain/local-github-library/archive/refs/tags/v0.4.0.tar.gz)

### Local GitHub Library v0.3.1

發佈說明: [開啟](https://github.com/huaaorain/local-github-library/releases/tag/v0.3.1)

- [FILE_MANIFEST.md](https://github.com/huaaorain/local-github-library/releases/download/v0.3.1/FILE_MANIFEST.md) — 683 B
- [GitHubTopicReports.exe](https://github.com/huaaorain/local-github-library/releases/download/v0.3.1/GitHubTopicReports.exe) — 81.3 MB
- [LocalGithubLibrary-0.3.1-win-x64.zip](https://github.com/huaaorain/local-github-library/releases/download/v0.3.1/LocalGithubLibrary-0.3.1-win-x64.zip) — 83.6 MB
- [release-manifest.json](https://github.com/huaaorain/local-github-library/releases/download/v0.3.1/release-manifest.json) — 1.8 KB
- [SHA256SUMS.txt](https://github.com/huaaorain/local-github-library/releases/download/v0.3.1/SHA256SUMS.txt) — 192 B
- [原始碼（zip）](https://github.com/huaaorain/local-github-library/archive/refs/tags/v0.3.1.zip)
- [原始碼（tar.gz）](https://github.com/huaaorain/local-github-library/archive/refs/tags/v0.3.1.tar.gz)

### Local GitHub Library v0.3.0

發佈說明: [開啟](https://github.com/huaaorain/local-github-library/releases/tag/v0.3.0)

- [FILE_MANIFEST.md](https://github.com/huaaorain/local-github-library/releases/download/v0.3.0/FILE_MANIFEST.md) — 683 B
- [GitHubTopicReports.exe](https://github.com/huaaorain/local-github-library/releases/download/v0.3.0/GitHubTopicReports.exe) — 81.3 MB
- [LocalGithubLibrary-0.3.0-win-x64.zip](https://github.com/huaaorain/local-github-library/releases/download/v0.3.0/LocalGithubLibrary-0.3.0-win-x64.zip) — 83.6 MB
- [release-manifest.json](https://github.com/huaaorain/local-github-library/releases/download/v0.3.0/release-manifest.json) — 1.8 KB
- [SHA256SUMS.txt](https://github.com/huaaorain/local-github-library/releases/download/v0.3.0/SHA256SUMS.txt) — 192 B
- [原始碼（zip）](https://github.com/huaaorain/local-github-library/archive/refs/tags/v0.3.0.zip)
- [原始碼（tar.gz）](https://github.com/huaaorain/local-github-library/archive/refs/tags/v0.3.0.tar.gz)

### Local GitHub Library 0.2.7

發佈說明: [開啟](https://github.com/huaaorain/local-github-library/releases/tag/v0.2.7)

- [FILE_MANIFEST.md](https://github.com/huaaorain/local-github-library/releases/download/v0.2.7/FILE_MANIFEST.md) — 695 B
- [GitHubTopicReports.exe](https://github.com/huaaorain/local-github-library/releases/download/v0.2.7/GitHubTopicReports.exe) — 81.3 MB
- [LocalGithubLibrary-0.2.7-win-x64.zip](https://github.com/huaaorain/local-github-library/releases/download/v0.2.7/LocalGithubLibrary-0.2.7-win-x64.zip) — 83.6 MB
- [release-manifest.json](https://github.com/huaaorain/local-github-library/releases/download/v0.2.7/release-manifest.json) — 1.8 KB
- [SHA256SUMS.txt](https://github.com/huaaorain/local-github-library/releases/download/v0.2.7/SHA256SUMS.txt) — 192 B
- [原始碼（zip）](https://github.com/huaaorain/local-github-library/archive/refs/tags/v0.2.7.zip)
- [原始碼（tar.gz）](https://github.com/huaaorain/local-github-library/archive/refs/tags/v0.2.7.tar.gz)

### Local GitHub Library 0.2.6

發佈說明: [開啟](https://github.com/huaaorain/local-github-library/releases/tag/v0.2.6)

- [FILE_MANIFEST.md](https://github.com/huaaorain/local-github-library/releases/download/v0.2.6/FILE_MANIFEST.md) — 695 B
- [GitHubTopicReports.exe](https://github.com/huaaorain/local-github-library/releases/download/v0.2.6/GitHubTopicReports.exe) — 81.2 MB
- [LocalGithubLibrary-0.2.6-win-x64.zip](https://github.com/huaaorain/local-github-library/releases/download/v0.2.6/LocalGithubLibrary-0.2.6-win-x64.zip) — 83.6 MB
- [release-manifest.json](https://github.com/huaaorain/local-github-library/releases/download/v0.2.6/release-manifest.json) — 1.8 KB
- [SHA256SUMS.txt](https://github.com/huaaorain/local-github-library/releases/download/v0.2.6/SHA256SUMS.txt) — 192 B
- [原始碼（zip）](https://github.com/huaaorain/local-github-library/archive/refs/tags/v0.2.6.zip)
- [原始碼（tar.gz）](https://github.com/huaaorain/local-github-library/archive/refs/tags/v0.2.6.tar.gz)

### Local GitHub Library 0.2.5

發佈說明: [開啟](https://github.com/huaaorain/local-github-library/releases/tag/v0.2.5)

- [FILE_MANIFEST.md](https://github.com/huaaorain/local-github-library/releases/download/v0.2.5/FILE_MANIFEST.md) — 695 B
- [GitHubTopicReports.exe](https://github.com/huaaorain/local-github-library/releases/download/v0.2.5/GitHubTopicReports.exe) — 80.7 MB
- [LocalGithubLibrary-0.2.5-win-x64.zip](https://github.com/huaaorain/local-github-library/releases/download/v0.2.5/LocalGithubLibrary-0.2.5-win-x64.zip) — 83.0 MB
- [release-manifest.json](https://github.com/huaaorain/local-github-library/releases/download/v0.2.5/release-manifest.json) — 1.8 KB
- [SHA256SUMS.txt](https://github.com/huaaorain/local-github-library/releases/download/v0.2.5/SHA256SUMS.txt) — 192 B
- [原始碼（zip）](https://github.com/huaaorain/local-github-library/archive/refs/tags/v0.2.5.zip)
- [原始碼（tar.gz）](https://github.com/huaaorain/local-github-library/archive/refs/tags/v0.2.5.tar.gz)

### Local GitHub Library 0.2.4

發佈說明: [開啟](https://github.com/huaaorain/local-github-library/releases/tag/v0.2.4)

- [FILE_MANIFEST.md](https://github.com/huaaorain/local-github-library/releases/download/v0.2.4/FILE_MANIFEST.md) — 695 B
- [GitHubTopicReports.exe](https://github.com/huaaorain/local-github-library/releases/download/v0.2.4/GitHubTopicReports.exe) — 70.6 MB
- [LocalGithubLibrary-0.2.4-win-x64.zip](https://github.com/huaaorain/local-github-library/releases/download/v0.2.4/LocalGithubLibrary-0.2.4-win-x64.zip) — 73.1 MB
- [release-manifest.json](https://github.com/huaaorain/local-github-library/releases/download/v0.2.4/release-manifest.json) — 1.8 KB
- [SHA256SUMS.txt](https://github.com/huaaorain/local-github-library/releases/download/v0.2.4/SHA256SUMS.txt) — 192 B
- [原始碼（zip）](https://github.com/huaaorain/local-github-library/archive/refs/tags/v0.2.4.zip)
- [原始碼（tar.gz）](https://github.com/huaaorain/local-github-library/archive/refs/tags/v0.2.4.tar.gz)

### LLM 模型库 - Qwen2.5 1.5B Q4_K_M v1

發佈說明: [開啟](https://github.com/huaaorain/local-github-library/releases/tag/models-qwen2.5-1.5b-v1)

- [FILE_MANIFEST.md](https://github.com/huaaorain/local-github-library/releases/download/models-qwen2.5-1.5b-v1/FILE_MANIFEST.md) — 516 B
- [Qwen2.5-1.5B-Instruct-Q4_K_M.ghllm](https://github.com/huaaorain/local-github-library/releases/download/models-qwen2.5-1.5b-v1/Qwen2.5-1.5B-Instruct-Q4_K_M.ghllm) — 1.0 GB
- [release-manifest.json](https://github.com/huaaorain/local-github-library/releases/download/models-qwen2.5-1.5b-v1/release-manifest.json) — 1.1 KB
- [SHA256SUMS.txt](https://github.com/huaaorain/local-github-library/releases/download/models-qwen2.5-1.5b-v1/SHA256SUMS.txt) — 101 B
- [原始碼（zip）](https://github.com/huaaorain/local-github-library/archive/refs/tags/models-qwen2.5-1.5b-v1.zip)
- [原始碼（tar.gz）](https://github.com/huaaorain/local-github-library/archive/refs/tags/models-qwen2.5-1.5b-v1.tar.gz)

### Local GitHub Library 0.2.3

發佈說明: [開啟](https://github.com/huaaorain/local-github-library/releases/tag/v0.2.3)

- [FILE_MANIFEST.md](https://github.com/huaaorain/local-github-library/releases/download/v0.2.3/FILE_MANIFEST.md) — 1.0 KB
- [GitHubTopicReports.exe](https://github.com/huaaorain/local-github-library/releases/download/v0.2.3/GitHubTopicReports.exe) — 70.6 MB
- [LocalGithubLibrary-0.2.3-full-win-x64.zip](https://github.com/huaaorain/local-github-library/releases/download/v0.2.3/LocalGithubLibrary-0.2.3-full-win-x64.zip) — 1.1 GB
- [LocalGithubLibrary-0.2.3-win-x64.zip](https://github.com/huaaorain/local-github-library/releases/download/v0.2.3/LocalGithubLibrary-0.2.3-win-x64.zip) — 73.0 MB
- [Qwen2.5-1.5B-Instruct-Q4_K_M.ghllm](https://github.com/huaaorain/local-github-library/releases/download/v0.2.3/Qwen2.5-1.5B-Instruct-Q4_K_M.ghllm) — 1.0 GB
- [release-manifest.json](https://github.com/huaaorain/local-github-library/releases/download/v0.2.3/release-manifest.json) — 3.1 KB
- [SHA256SUMS.txt](https://github.com/huaaorain/local-github-library/releases/download/v0.2.3/SHA256SUMS.txt) — 401 B
- [原始碼（zip）](https://github.com/huaaorain/local-github-library/archive/refs/tags/v0.2.3.zip)
- [原始碼（tar.gz）](https://github.com/huaaorain/local-github-library/archive/refs/tags/v0.2.3.tar.gz)

### Local GitHub Library 0.2.2

發佈說明: [開啟](https://github.com/huaaorain/local-github-library/releases/tag/v0.2.2)

- [FILE_MANIFEST.md](https://github.com/huaaorain/local-github-library/releases/download/v0.2.2/FILE_MANIFEST.md) — 1.0 KB
- [GitHubTopicReports.exe](https://github.com/huaaorain/local-github-library/releases/download/v0.2.2/GitHubTopicReports.exe) — 70.6 MB
- [LocalGithubLibrary-0.2.2-full-win-x64.zip](https://github.com/huaaorain/local-github-library/releases/download/v0.2.2/LocalGithubLibrary-0.2.2-full-win-x64.zip) — 1.1 GB
- [LocalGithubLibrary-0.2.2-win-x64.zip](https://github.com/huaaorain/local-github-library/releases/download/v0.2.2/LocalGithubLibrary-0.2.2-win-x64.zip) — 72.8 MB
- [Qwen2.5-1.5B-Instruct-Q4_K_M.ghllm](https://github.com/huaaorain/local-github-library/releases/download/v0.2.2/Qwen2.5-1.5B-Instruct-Q4_K_M.ghllm) — 1.0 GB
- [release-manifest.json](https://github.com/huaaorain/local-github-library/releases/download/v0.2.2/release-manifest.json) — 2.0 KB
- [SHA256SUMS.txt](https://github.com/huaaorain/local-github-library/releases/download/v0.2.2/SHA256SUMS.txt) — 401 B
- [原始碼（zip）](https://github.com/huaaorain/local-github-library/archive/refs/tags/v0.2.2.zip)
- [原始碼（tar.gz）](https://github.com/huaaorain/local-github-library/archive/refs/tags/v0.2.2.tar.gz)

### Local GitHub Library 0.2.1

發佈說明: [開啟](https://github.com/huaaorain/local-github-library/releases/tag/v0.2.1)

- [FILE_MANIFEST.md](https://github.com/huaaorain/local-github-library/releases/download/v0.2.1/FILE_MANIFEST.md) — 1.0 KB
- [GitHubTopicReports.exe](https://github.com/huaaorain/local-github-library/releases/download/v0.2.1/GitHubTopicReports.exe) — 70.6 MB
- [LocalGithubLibrary-0.2.1-full-win-x64.zip](https://github.com/huaaorain/local-github-library/releases/download/v0.2.1/LocalGithubLibrary-0.2.1-full-win-x64.zip) — 1.1 GB
- [LocalGithubLibrary-0.2.1-win-x64.zip](https://github.com/huaaorain/local-github-library/releases/download/v0.2.1/LocalGithubLibrary-0.2.1-win-x64.zip) — 72.8 MB
- [Qwen2.5-1.5B-Instruct-Q4_K_M.ghllm](https://github.com/huaaorain/local-github-library/releases/download/v0.2.1/Qwen2.5-1.5B-Instruct-Q4_K_M.ghllm) — 1.0 GB
- [release-manifest.json](https://github.com/huaaorain/local-github-library/releases/download/v0.2.1/release-manifest.json) — 2.0 KB
- [SHA256SUMS.txt](https://github.com/huaaorain/local-github-library/releases/download/v0.2.1/SHA256SUMS.txt) — 401 B
- [原始碼（zip）](https://github.com/huaaorain/local-github-library/archive/refs/tags/v0.2.1.zip)
- [原始碼（tar.gz）](https://github.com/huaaorain/local-github-library/archive/refs/tags/v0.2.1.tar.gz)

### Local GitHub Library 0.2.0

發佈說明: [開啟](https://github.com/huaaorain/local-github-library/releases/tag/v0.2.0)

- [GitHubTopicReports.exe](https://github.com/huaaorain/local-github-library/releases/download/v0.2.0/GitHubTopicReports.exe) — 70.6 MB
- [LocalGithubLibrary-0.2.0-full-win-x64.zip](https://github.com/huaaorain/local-github-library/releases/download/v0.2.0/LocalGithubLibrary-0.2.0-full-win-x64.zip) — 1.1 GB
- [LocalGithubLibrary-0.2.0-source.zip](https://github.com/huaaorain/local-github-library/releases/download/v0.2.0/LocalGithubLibrary-0.2.0-source.zip) — 75.3 KB
- [LocalGithubLibrary-0.2.0-win-x64.zip](https://github.com/huaaorain/local-github-library/releases/download/v0.2.0/LocalGithubLibrary-0.2.0-win-x64.zip) — 73.2 MB
- [Qwen2.5-1.5B-Instruct-Q4_K_M.ghllm](https://github.com/huaaorain/local-github-library/releases/download/v0.2.0/Qwen2.5-1.5B-Instruct-Q4_K_M.ghllm) — 1.0 GB
- [RELEASE_NOTES_0.2.0.md](https://github.com/huaaorain/local-github-library/releases/download/v0.2.0/RELEASE_NOTES_0.2.0.md) — 3.1 KB
- [SHA256SUMS.txt](https://github.com/huaaorain/local-github-library/releases/download/v0.2.0/SHA256SUMS.txt) — 598 B
- [原始碼（zip）](https://github.com/huaaorain/local-github-library/archive/refs/tags/v0.2.0.zip)
- [原始碼（tar.gz）](https://github.com/huaaorain/local-github-library/archive/refs/tags/v0.2.0.tar.gz)

### Local GitHub Library 0.1.0

發佈說明: [開啟](https://github.com/huaaorain/local-github-library/releases/tag/v0.1.0)

- [GitHubTopicReports-v0.1.0-win-x64.exe](https://github.com/huaaorain/local-github-library/releases/download/v0.1.0/GitHubTopicReports-v0.1.0-win-x64.exe) — 61.9 MB
- [原始碼（zip）](https://github.com/huaaorain/local-github-library/archive/refs/tags/v0.1.0.zip)
- [原始碼（tar.gz）](https://github.com/huaaorain/local-github-library/archive/refs/tags/v0.1.0.tar.gz)

</details>
<!-- release-catalog:end -->

<a id="requirements"></a>

## 🖥️ 系統需求

- Windows 10 或 Windows 11，64 位元
- Intel 或 AMD 處理器
- 可存取 `github.com` 與 `api.github.com`
- 搜尋、README 讀取與目前榜單需要網路
- 收藏瀏覽和已下載的榜單快取可離線使用
- 筆記編輯、圖片管理、加密筆記和已保存筆記瀏覽可離線使用

<a id="limitations"></a>

## ⚠️ 已知限制

- GitHub Search API 最多回傳 1000 筆結果，匿名請求額度較低。
- 登入後的私有倉庫補充匹配涵蓋最近更新的最多 1,000 個可存取倉庫。
- 全站增量榜依賴 [OpenGithubs 公開日榜](https://github.com/OpenGithubs/github-daily-rank) 的涵蓋範圍。
- 目前只提供 Windows x64 版本。
- 未簽署的 EXE 可能觸發 Windows SmartScreen 警告。
- 加密筆記會加密正文和圖片內容；標題、目錄名稱和檔案數量仍可能從本機路徑看出。忘記密碼後無法恢復正文。
- 從 0.3.x 升級時舊筆記會自動遷移；舊加密筆記需要先解鎖並保存，才能把佔位目錄改成真實筆記名稱。
- 本專案採用 PolyForm Noncommercial 1.0.0，僅允許非商業用途；它不是 OSI 開源授權。商業用途需要另行取得授權。

<a id="build"></a>

## 🔧 從原始碼建置

<details>
<summary><strong>建置、執行與發佈</strong></summary>

```powershell
dotnet restore
dotnet build .\GitHubTopicReports.csproj -c Release
dotnet run --project .\GitHubTopicReports.csproj
```

發佈 Windows x64 自包含版本：

```powershell
.\publish.ps1
```

發佈指令碼會產生單一檔案主程式，並將 LLamaSharp 的 CPU 原生執行環境複製到 `dist\runtimes\win-x64\native`。發佈時必須包含該目錄。

</details>

<a id="contributing"></a>

## 🤝 參與貢獻

歡迎提交 Issue 和 Pull Request。提交前請確認：

- 不包含 Token、個人報告、收藏或本機記錄。
- 已完成 Release 建置。
- 修改設定格式時同步提升 `formatVersion`。

<a id="changelog"></a>

## 📝 更新記錄

- [0.4.3：筆記輸入體驗與封存倉庫搜尋改進](docs/releases/v0.4.3.zh-TW.md)
- [0.4.2：Token 失效後自動恢復公開倉庫搜尋](docs/releases/v0.4.2.zh-TW.md)
- [0.4.1：自訂全域呼出快速鍵、保存表格欄寬與啟動隔離](docs/releases/v0.4.1.zh-TW.md)
- [0.4.0：目錄化本機筆記、豐富編輯、加密圖片與安全寫入](docs/releases/v0.4.0.zh-TW.md)
- [0.3.1：收藏目錄拖動排序與重新啟動版面還原](docs/releases/v0.3.1.zh-TW.md)
- [0.3.0：GitHub 登入、私有倉庫搜尋與安全憑證保存](docs/releases/v0.3.0.zh-TW.md)
- [0.2.7：收藏拖動排序、備註標示、開機自啟與目錄預設頁](docs/releases/v0.2.7.zh-TW.md)
- [0.2.6：拼寫容錯搜尋與多解析度應用程式圖示](docs/releases/v0.2.6.zh-TW.md)
- [0.2.5：軟體設定、系統托盤與可設定關閉行為](docs/releases/v0.2.5.zh-TW.md)
- [0.2.4：收藏備註、目錄管理圖示與獨立模型發佈](docs/releases/v0.2.4.zh-TW.md)
- [0.2.3：應用程式級設計系統、深淺色主題與互動狀態重做](docs/releases/v0.2.3.zh-TW.md)
- [0.2.2：跨領域搜尋相關性、數值排序與結果穩定性修正](docs/releases/v0.2.2.md)
- [0.2.1：可調面板佈局、恢復佈局按鈕與介面細節最佳化](docs/releases/v0.2.1.md)
- [0.2.0：本機 LLM、提示詞管理與收藏體驗修正](docs/releases/v0.2.0.md)
- [0.1.0：首個公開版本](docs/releases/v0.1.0.md)
- 完整歷史見 [CHANGELOG.md](CHANGELOG.md)

<a id="credits"></a>

## 🙏 致謝

- [GitHub REST API](https://docs.github.com/rest)
- [OpenGithubs GitHub Daily Rank](https://github.com/OpenGithubs/github-daily-rank)
- [.NET](https://dotnet.microsoft.com/) 與 WPF
- [LLamaSharp](https://github.com/SciSharp/LLamaSharp) 與 [llama.cpp](https://github.com/ggml-org/llama.cpp)
- Qwen2.5 模型（Apache-2.0）

<a id="license"></a>

## 📄 License

本專案採用 PolyForm Noncommercial 1.0.0，僅允許非商業用途；它不是 OSI 開源授權。商業用途需要另行取得授權。完整條款見 [LICENSE](LICENSE)。

<a id="star-history"></a>

## 📈 Star 歷史

<a href="https://www.star-history.com/#huaaorain/local-github-library">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/chart?repos=huaaorain/local-github-library&type=Date&theme=dark">
    <source media="(prefers-color-scheme: light)" srcset="https://api.star-history.com/chart?repos=huaaorain/local-github-library&type=Date">
    <img alt="Local GitHub Library Star 歷史圖表" src="https://api.star-history.com/chart?repos=huaaorain/local-github-library&type=Date">
  </picture>
</a>
