# 第三方套件與授權盤點

這份文件記錄 DocBranch 用到的每一個第三方元件：版本、授權條款、用途，以及是否隨產品出貨。

- **最近一次查核**：2026-12-09（.NET SDK 升到 10.0.405，套件內含的 .NET 執行階段隨之升到 10.0.16，這三項已重新查核；
  其餘項目沒有變動，沿用 2026-11-25 與 2026-12-01 的查核結果）
- **查核範圍**：`main` 上的全部相依項目
- **維護規則**：相依項目有任何新增、移除或版本變更，都必須在同一個 PR 重新查核並更新本文件（見文末「維護方式」）。
  CI 會比對本文件與實際的相依清單，不一致就失敗。

> 這份文件是工程上的盤點，不是法律意見。對外發佈（例如上架 Microsoft Store）前，請依實際出貨內容再確認一次。

## 總覽

| 類別 | 數量 | 是否隨產品出貨 |
| --- | --- | --- |
| 產品程式引用的第三方套件 | 1 | 是（尚未發佈） |
| 套件內含的其他第三方元件 | 2 | 是（.NET 執行階段的 2 個套件） |
| 執行時需要、但不隨附的軟體 | 3 | 否 |
| 測試專用的 NuGet 套件 | 17（1 個直接引用、16 個間接相依） | 否 |
| 建置與 CI 工具 | 5 | 否 |

## 1. 產品程式引用的第三方套件

只有一個，而且只用在視窗（`src/DocBranch.App`）：

| 套件 | 版本 | 授權 | 用途 | 出貨內容 |
| --- | --- | --- | --- | --- |
| `Microsoft.Web.WebView2` | 1.0.4314.35 | BSD 3-Clause 條款（著作權人 Microsoft Corporation） | 在視窗裡顯示介面的控制項 | `Microsoft.Web.WebView2.Core.dll`、`Microsoft.Web.WebView2.Wpf.dll`、`Microsoft.Web.WebView2.WinForms.dll`、`WebView2Loader.dll`（x86 / x64 / arm64） |

- **授權的查核方式**：這個套件沒有 SPDX 代碼，中繼資料是 `<license type="file">LICENSE.txt</license>`。
  查核時讀的是套件內的 `LICENSE.txt` 全文，內容為三條款 BSD 授權的條文（保留著作權聲明、二進位散布須附上聲明、不得以 Microsoft 名義背書）。
  套件另附 `NOTICE.txt`，列出它內含的第三方元件 Antlr3.Runtime 3.5.2-rc1（BSD 3-Clause）。
- **授權義務的處理**：建置時會把套件內的 `LICENSE.txt` 與 `NOTICE.txt` 原封不動複製到程式旁的
  `licenses\Microsoft.Web.WebView2\`，因此每一份建置產物都帶有授權條文。
- 這個套件只是「控制項」，真正的瀏覽器引擎（WebView2 Runtime）不在套件裡，也不隨 DocBranch 散布，見第 3 節。
- MSIX 套件裡實際帶出的檔案與上表相同（針對單一處理器架構發佈時，`WebView2Loader.dll` 只帶該架構的版本）。
  套件尚未對外發佈；正式發佈前須依實際出貨內容再查核一次。

其餘的產品程式沒有第三方套件：

- `src/DocBranch.Core`（轉換器、git 服務、API）只使用 .NET 內建的類別庫，`packages.lock.json` 是空的。
- 介面 `app/viewer/index.html` 沒有引用任何外部的腳本、樣式或字型。

產品程式要加入任何第三方套件，都須先取得擁有者同意，並在這一節列出。

## 2. 套件內含的其他第三方元件

早期的 PowerShell 版以 Windows 內建的 IExpress 製作安裝程式（安裝檔內含 Microsoft 的解壓縮模組）。
那個版本與它的安裝程式已經移除，`v1.5.0` 是最後一個這樣發佈的版本；現在的產品不使用 IExpress。

### MSIX 套件：.NET 執行階段

MSIX 套件**內含 .NET 執行階段**，使用者不必另外安裝 .NET。
來源是 NuGet 上的執行階段套件，由 `packaging\Build-Msix.ps1` 發佈時放進套件。

<!-- runtime:begin -->
| 元件 | 版本 | 授權 | 內容 |
| --- | --- | --- | --- |
| `Microsoft.NETCore.App` | 10.0.16 | MIT | .NET 基礎類別庫與執行引擎 |
| `Microsoft.WindowsDesktop.App` | 10.0.16 | MIT | WPF 與 Windows Forms 的類別庫 |
<!-- runtime:end -->

- **版本怎麼決定**：這兩個套件不在 `packages.lock.json` 裡，版本是 `global.json` 鎖定的 .NET SDK 所內建的對應版本，
  所以升級 SDK 就會改變它。`global.json` 只接受寫明的那一版 SDK（`rollForward` 為 `disable`），Microsoft 釋出新版時不會自動改用
  。`packaging\Build-Msix.ps1` 會比對「實際放進套件的版本」與上表，不一致就停止，CI 每次都會執行這項比對。
- **授權的查核方式**：兩個套件的中繼資料都是 `<license type="expression">MIT</license>`；套件內附的授權檔也是 MIT 條文
  （著作權人 .NET Foundation and Contributors）。`Microsoft.NETCore.App` 另附 `THIRD-PARTY-NOTICES.TXT`，列出它內含的第三方程式碼。
  10.0.16 的這份檔案比 10.0.15 多了一節 ICU：ICU 授權條款、公有領域的時區資料庫，以及 BSD 3-Clause 的 double-conversion，都是寬鬆授權。
- **授權義務的處理**：打包時把套件內的 `LICENSE*` 與 `THIRD-PARTY-NOTICES*` 原封不動複製到
  `licenses\Microsoft.NETCore.App\` 與 `licenses\Microsoft.WindowsDesktop.App\`。
- 這與「安裝在 Windows 上的 .NET」是不同的散布形式：後者隨附的是 Microsoft .NET Library 授權條款（見第 5、6 節），
  DocBranch 用的是 NuGet 套件，適用 MIT。

## 3. 執行時需要、但不隨附的軟體

這些軟體由使用者自行安裝，DocBranch **不散布**它們，只在執行時以獨立程式的方式呼叫。

| 軟體 | 授權 | 用途 | 備註 |
| --- | --- | --- | --- |
| Git | GPL-2.0-only | 讀取版本歷史、切換分支、提交 | 以命令列呼叫，未連結也未內含其程式碼。**若日後要把 Git 一併打包散布，須遵守 GPL 的義務**，屆時必須重新評估。 |
| Microsoft Edge WebView2 Runtime | Microsoft 軟體授權條款 | 顯示介面所用的瀏覽器引擎 | Windows 11 內建；Windows 10 多半已隨 Edge 或其他程式安裝。DocBranch 不散布它，沒有時會顯示說明後結束。 |
| .NET 10 桌面執行階段（.NET Desktop Runtime） | Microsoft .NET Library 授權條款（Microsoft 提供的 Windows 版二進位檔；原始碼為 MIT） | 開發時直接執行 `dotnet build` 的產物 | **只有開發者需要**。MSIX 套件已內含執行階段（見第 2 節），使用者不需要安裝。 |

使用 DocBranch **不需要**安裝 Microsoft Word 或 Excel；它直接讀取檔案格式。

## 4. NuGet 套件清單

所有專案的 NuGet 套件都列在下表（CI 會逐項比對）。版本鎖定在 `Directory.Packages.props`，
完整的解析結果與內容雜湊在各專案的 `packages.lock.json`。

- `Microsoft.Web.WebView2`：`src/DocBranch.App` 使用，**隨產品出貨**，說明見第 1 節。
- `Microsoft.Windows.SDK.BuildTools`：`packaging/` 使用的打包工具，**不會隨產品出貨**，說明見第 5 節。
- 其餘 17 個只用於 `tests/DocBranch.Core.Tests`，**不會隨產品出貨**。直接引用的只有 `xunit.v3`，其餘都是它帶入的間接相依。

授權欄位取自各套件本身的中繼資料（`.nuspec` 的 license 欄位）；以檔案聲明授權的套件，讀的是套件內的授權檔。

<!-- nuget:begin -->
| 套件 | 版本 | 授權 | 類型 | 作者 |
| --- | --- | --- | --- | --- |
| `Microsoft.Web.WebView2` | 1.0.4314.35 | BSD 3-Clause 條款（套件內的 LICENSE.txt） | Direct | Microsoft |
| `Microsoft.Windows.SDK.BuildTools` | 10.0.28000.2957 | Windows SDK 授權條款（Microsoft 專屬授權，套件以 licenseUrl 聲明，須接受條款） | Direct | Microsoft |
| `xunit.v3` | 4.0.3 | Apache-2.0 | Direct | jnewkirk,bradwilson |
| `Microsoft.ApplicationInsights` | 2.23.0 | MIT | Transitive | Microsoft |
| `Microsoft.Bcl.AsyncInterfaces` | 6.0.0 | MIT | Transitive | Microsoft |
| `Microsoft.Testing.Extensions.Telemetry` | 2.5.2 | MIT | Transitive | Microsoft |
| `Microsoft.Testing.Extensions.TrxReport.Abstractions` | 2.5.2 | MIT | Transitive | Microsoft |
| `Microsoft.Testing.Platform` | 2.5.2 | MIT | Transitive | Microsoft |
| `Microsoft.Testing.Platform.MSBuild` | 2.5.2 | MIT | Transitive | Microsoft |
| `Microsoft.Win32.Registry` | 5.0.0 | MIT | Transitive | Microsoft |
| `System.Security.AccessControl` | 6.0.1 | MIT | Transitive | Microsoft |
| `xunit.analyzers` | 2.3.0 | Apache-2.0 | Transitive | jnewkirk,bradwilson,marcind |
| `xunit.v3.assert` | 4.0.3 | Apache-2.0 | Transitive | jnewkirk,bradwilson |
| `xunit.v3.common` | 4.0.3 | Apache-2.0 | Transitive | jnewkirk,bradwilson |
| `xunit.v3.core.mtp-v2` | 4.0.3 | Apache-2.0 | Transitive | jnewkirk,bradwilson |
| `xunit.v3.extensibility.core` | 4.0.3 | Apache-2.0 | Transitive | jnewkirk,bradwilson |
| `xunit.v3.mtp-v2` | 4.0.3 | Apache-2.0 | Transitive | jnewkirk,bradwilson |
| `xunit.v3.runner.common` | 4.0.3 | Apache-2.0 | Transitive | jnewkirk,bradwilson |
| `xunit.v3.runner.inproc.console` | 4.0.3 | Apache-2.0 | Transitive | jnewkirk,bradwilson |
<!-- nuget:end -->

**需要留意的套件**

- `Microsoft.Testing.Extensions.Telemetry`、`Microsoft.ApplicationInsights`：測試平台的遙測元件，預設會在執行測試時向 Microsoft 回報使用資料。
  本專案已在測試專案中**移除它的註冊**，CI 也設定了停用開關，因此執行測試不會送出資料。這兩個套件仍會被還原到本機，但不會被載入執行。

## 5. 建置與 CI 工具

只在開發與 CI 時使用，**不會隨產品出貨**。

<!-- sdk:begin -->
| 工具 | 版本 | 授權 | 鎖定位置 |
| --- | --- | --- | --- |
| .NET SDK | 10.0.405 | MIT（原始碼）；Microsoft 提供的 Windows 版二進位檔適用 Microsoft .NET Library 授權條款 | `global.json` |
<!-- sdk:end -->

> 2026-11-25 更正：先前這一列只寫 MIT。MIT 是 .NET 原始碼的授權；實際安裝在 Windows 上的 Microsoft 版二進位檔，
> 隨附的 `LICENSE.txt` 是「Microsoft .NET Library」授權條款。只拿來建置與測試時兩者都允許，沒有影響；
> 差別在於**把 .NET 執行階段一併散布**的時候（見第 3、6 節）。

**打包工具**：`Microsoft.Windows.SDK.BuildTools` 10.0.28000.2957（列在第 4 節的清單），提供 `makeappx`（製作 MSIX）、
`makepri`（建立資源索引）與 `signtool`（本機測試時簽章）。

- 授權是 **Windows SDK 授權條款**，屬於 Microsoft 的專屬授權，不是寬鬆的開放原始碼授權；套件標示「須接受授權條款」。
  套件裡沒有授權檔，中繼資料只有授權網址 `https://aka.ms/WinSDKLicenseURL`。擁有者已同意使用。
- 只在建置時執行這些工具，**工具本身不放進套件、不散布**。用它們製作出來的套件屬於 DocBranch 自己的產出。
- 透過 `packaging/DocBranch.Packaging.csproj` 還原，所以和其他套件一樣鎖定版本與內容雜湊；本機不需要安裝 Windows SDK。

GitHub Actions 一律鎖定完整的 commit SHA：

<!-- actions:begin -->
| Action | 版本 | 鎖定的 commit | 授權 |
| --- | --- | --- | --- |
| `actions/checkout` | v7.0.1 | `3d3c42e5aac5ba805825da76410c181273ba90b1` | MIT |
| `actions/setup-dotnet` | v6.1.0 | `0f4a354dd5547a28c70b7853dbd95d5b67886e73` | MIT |
| `actions/upload-artifact` | v7.0.2 | `cf430e030ddbb5b0abf93d22962f4752f3646cd9` | MIT |
<!-- actions:end -->

`actions/upload-artifact` 有四個用途。CI 目前只在合併進 `main` 之後與手動觸發時執行，PR 上不執行：

- 每次執行 CI 時，把測試產生的 Word／Excel 成對樣本存成 artifact（保留 7 天）；內容只有自行編寫的虛構樣本。
  repo 公開之前要改成只對本 repo 的分支上傳。
- 在 `main` 與手動觸發時，把未簽章的 `.msix` 存成 artifact（保留 7 天）。
- 手動執行「乾淨環境測試」時，把測試報告與截圖存成 artifact（保留 7 天）；內容只有自行編寫的虛構測試資料。
- 手動執行「商店認證檢查」時，把認證報告存成 artifact（保留 7 天）。

商店認證檢查使用的 Windows App Certification Kit 是雲端機器上 Windows SDK 的一部分（由 GitHub 維護，見下方說明），
本專案沒有下載、安裝或散布它。

CI 在 GitHub 代管的 `windows-latest` 執行器上執行；執行器上的軟體由 GitHub 維護，不屬於本專案的相依項目。

開發用的腳本（`packaging/`、`tools/`、`tests/Run-Tests.ps1` 與它載入的 `tests/checks/`）以 Windows 內建的 Windows PowerShell 5.1 執行；
JavaScript 測試以電腦上已有的 Microsoft Edge（沒有的話用 Google Chrome）的無畫面模式執行。
兩者都是開發電腦與執行器上原有的軟體，本專案不下載、不安裝、也不散布它們，產品執行時也不需要。

## 6. 授權義務摘要

| 授權 | 出現在 | 目前的義務 |
| --- | --- | --- |
| BSD 3-Clause | `Microsoft.Web.WebView2`（及其內含的 Antlr3.Runtime） | **隨產品出貨**。以二進位形式散布時須附上著作權聲明、授權條件與免責聲明：建置時已把套件的 `LICENSE.txt` 與 `NOTICE.txt` 複製到 `licenses\Microsoft.Web.WebView2\`。不得以 Microsoft 的名義為產品背書或宣傳。 |
| MIT | **.NET 執行階段（MSIX 套件內含）**、測試套件、GitHub Actions | 散布時須保留著作權與授權聲明。.NET 執行階段**隨產品出貨**：打包時已把它的授權檔與第三方聲明複製到 `licenses\` 下。測試套件與 GitHub Actions 沒有隨產品散布。 |
| Microsoft .NET Library 授權條款 | 安裝在開發電腦與 CI 上的 .NET SDK 與執行階段（Windows 版二進位檔） | 用來設計、開發、測試程式不受限制。DocBranch **不散布這份安裝版**：放進 MSIX 的執行階段來自 NuGet 套件，適用 MIT（見第 2 節）。 |
| Windows SDK 授權條款 | `Microsoft.Windows.SDK.BuildTools`（makeappx、makepri、signtool） | 只在建置時使用，工具本身**不散布**。 |
| Apache-2.0 | xUnit 系列測試套件 | 散布時須附上授權條款與 NOTICE。同樣**沒有隨產品散布**。 |
| GPL-2.0-only | Git | DocBranch 沒有散布、連結或修改 Git，僅以命令列呼叫，不受 GPL 散布義務約束。 |
| Microsoft 軟體授權條款 | WebView2 Runtime | 由使用者的系統提供，DocBranch 不散布。 |

日後若有其他第三方元件**開始隨產品出貨**，必須：

1. 在第 1 節或第 2 節列出該元件；
2. 把它的授權條款全文放進產品（例如「關於」頁面或隨附的授權檔）；
3. 確認授權與發佈方式相容後才能發佈。

## 維護方式

**什麼時候要更新**

- 新增、移除任何 NuGet 套件，或變更版本（包含間接相依因此改變的情況）
- 新增、移除 GitHub Actions，或變更鎖定的版本
- 變更 `global.json` 的 .NET SDK 版本（MSIX 套件內含的 .NET 執行階段版本會跟著改變，第 2 節要一起更新）
- 產品開始需要新的外部軟體，或開始內含新的第三方元件

**怎麼更新**

1. 還原套件後，用輔助腳本列出目前的清單：

   ```powershell
   dotnet restore DocBranch.slnx
   powershell -ExecutionPolicy Bypass -File tools\Get-DependencyInventory.ps1
   ```

2. **逐項查核授權**：NuGet 套件以腳本讀出的套件中繼資料為準；GitHub Actions 與其他工具到官方 repo 確認。
   不得憑印象填寫，也不得沿用舊版本的授權（套件改版時授權可能改變）。
3. 更新本文件對應的表格、總覽的數量與「最近一次查核」日期。
4. 授權若不是 MIT、Apache-2.0、BSD 這類寬鬆授權，或套件會隨產品出貨，先在 issue 中提出並取得擁有者同意。
5. 執行 `tests\Run-Tests.ps1`，確認「相依套件盤點」的檢查通過。

**自動檢查的範圍**

`tests\Run-Tests.ps1` 會比對：

- 第 4 節的表格 ↔ 所有 `packages.lock.json`（套件與版本必須完全一致，不能多也不能少）
- 第 5 節的 Actions 表格 ↔ `.github/workflows` 中的 action、版本與 commit
- 第 5 節的 .NET SDK 版本 ↔ `global.json`，而且 `global.json` 不得允許自動改用較新的 SDK
- 每一列都必須填寫授權

- `src/DocBranch.Core` 沒有引用任何套件；`src/DocBranch.App` 只引用第 1 節列出的那一個
- 第 2 節的 .NET 執行階段表格 ↔ 實際放進 MSIX 套件的執行階段（由 `packaging\Build-Msix.ps1` 在打包時比對，CI 每次都會執行）

自動檢查**無法**驗證授權內容是否正確，也無法得知第 1 節的出貨內容與第 2、3 節的變動，這些要靠人工查核。
