# DocBranch for Git

[English](README.en.md)

**看見 Word 與 Excel 檔案的每一版，到底改了哪一句話、哪一格數字。**

合約改到第三版、預算表又被調過一輪。「這一版和上一版差在哪？」通常只能把兩個檔案並排打開，用眼睛找。
DocBranch 把文件的每一個版本記下來，並把兩個版本之間的差異直接標給您看。

![DocBranch 的視窗：左邊是版本紀錄與變更的檔案，右邊是 Excel 檔在兩個版本之間的差異](docs/images/overview.png)

## 它能幫您做什麼

### 一眼看出改了什麼

- **Excel**：以表格呈現。新增的列與欄是綠色，刪除的是紅色，改過的儲存格同時顯示舊值與新值。
  插入一列或一欄，後面的內容不會因此全部被標成不同。
- **Word**：修改前後左右並排，改過的字直接標出來。粗體、字型大小這類格式的改變也看得到。

![Word 文件的差異：修改前後並排，改過的字與格式都標出來](docs/images/word.png)

### 每一版都留著

改完存檔，寫一句說明（例如「更新第三季的數量」），按「儲存這個版本」。
之後任何兩個版本都可以拿來比，不必再用檔名記「最終版」「最終版 2」。

### 和同事交換版本，不會互相蓋掉

按一下「同步」，先取得別人的更新，再上傳您的版本。
您和同事改了同一個檔案時，兩個人的版本都會留下來，由您決定怎麼整理。

### 不必懂 Git

DocBranch 底層用的是 Git，但畫面上說的是「版本」「同步」「分支」，不是 commit、pull、push。
介面有繁體中文與英文。

## 文件留在您的電腦上，除非您按下同步

- DocBranch 自己不連線、不上傳，也不回報使用資料。使用它不需要註冊帳號。
- 只有您按下「同步」時，才由您自己的 Git 把版本送到這個資料夾設定的 repo。
- 不需要安裝 Microsoft Word 或 Excel。檔案仍是原本的 Office 檔。

做法寫在[安全性說明](SECURITY.md)，管不到的情況列在[安全性的已知限制](docs/security-limits.md)。

## 支援的檔案

| 種類 | 副檔名 |
| --- | --- |
| Word | `.docx` `.docm` `.dotx` `.dotm` |
| Excel | `.xlsx` `.xlsm` `.xltx` `.xltm` |

一般的文字檔可以逐行比較。舊格式的 `.doc`、`.xls` 只會列出檔案有變動，不能顯示內容的差異。不支援有密碼的文件。

## 開始使用

需要 Windows 10 或 11，以及電腦上已安裝的 [Git](https://git-scm.com/)。找不到 Git 時，DocBranch 會提供官方下載頁的按鈕。

DocBranch 正在準備上架 Microsoft Store，上架後從商店安裝。怎麼操作，見[使用說明](docs/usage.md)。

## 想知道更多

| 我想… | 看這裡 |
| --- | --- |
| 學會怎麼用、了解限制 | [使用說明](docs/usage.md) |
| 確認資料怎麼被保護 | [安全性說明](SECURITY.md)、[隱私權政策](PRIVACY.md) |
| 確認授權 | [MIT 授權](LICENSE)、[第三方套件](THIRD-PARTY-NOTICES.md) |

## 授權與商標

DocBranch 以 [MIT 授權](LICENSE)提供；隨套件出貨的第三方元件各自適用自己的授權。

DocBranch 是獨立開發的工具，與下列商標的權利人沒有隸屬或合作關係，也未獲其背書：
Git 與 Git 標誌是 Software Freedom Conservancy, Inc. 的註冊商標或商標；Microsoft、Windows、Word、Excel 是 Microsoft 公司集團的商標。
