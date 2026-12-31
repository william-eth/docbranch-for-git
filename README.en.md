# DocBranch for Git

> 中文版：[README.md](README.md)

**See exactly which sentence and which number changed in each version of your Word and Excel files.**

A contract is on its third revision; a budget sheet has been adjusted once more.
"What is different from the last version?" usually means opening two files side by side and looking.

DocBranch keeps every version of a document and marks the differences between any two of them for you.

![The DocBranch window, shown in Traditional Chinese: history and changed files on the left, the differences of an Excel file on the right](docs/images/overview.png)

The pictures on this page show the Traditional Chinese interface. The same screens are available in English.

## What it does for you

### See what changed at a glance

- **Excel**: shown as a table. Added rows and columns are green, removed ones are red, and a changed cell shows both the old and the new value.
  Inserting a row or a column does not mark everything after it as different.
- **Word**: before and after, side by side, with the changed words marked. Changes of formatting such as bold or font size are shown too.

![Differences in a Word document: before and after side by side, with changed words and formatting marked](docs/images/word.png)

### Every version is kept

Edit and save as usual, write a line about what you did (for example "Updated the Q3 quantities") and press "Save this version".
Any two versions can be compared later, so file names like "final" and "final 2" are no longer needed.

### Exchange versions with colleagues without overwriting each other

Press "Sync" to get other people's updates and then upload your versions.
When you and a colleague changed the same file, both versions are kept and you decide how to tidy up.

### No need to know Git

DocBranch is built on Git, but the screen says "version", "sync" and "branch", not commit, pull and push.
The interface is available in English and Traditional Chinese.

## Your documents stay on your computer unless you press Sync

- DocBranch itself does not connect to anything, upload anything or report usage. No account is needed.
- Only when you press "Sync" does your own Git send versions to the repo this folder is set up with.
- Microsoft Word and Excel do not need to be installed. Your files stay ordinary Office files.

See the [privacy policy](PRIVACY.md#english). How this is done is on the [security page](SECURITY.md), and what it does not cover is on the page of [known limits](docs/security-limits.md) (both in Traditional Chinese).

## Supported files

| Kind | Extensions |
| --- | --- |
| Word | `.docx` `.docm` `.dotx` `.dotm` |
| Excel | `.xlsx` `.xlsm` `.xltx` `.xltm` |

Plain text files are compared line by line. Old-format `.doc` and `.xls` files are only listed as changed; the differences in their content cannot be shown.
Password-protected documents are not supported.

## Getting started

You need Windows 10 or 11, and [Git](https://git-scm.com/) installed on your computer. When Git is not found, DocBranch offers buttons to the official download pages.

DocBranch is being prepared for the Microsoft Store and will be installed from there once it is listed.
The [usage guide](docs/usage.md) explains how to work with it (in Traditional Chinese).

## Reporting a security issue

Please do not describe a vulnerability in a public issue.

Use GitHub's [private vulnerability reporting](https://docs.github.com/code-security/security-advisories/guidance-on-reporting-and-writing-information-about-vulnerabilities/privately-reporting-a-security-vulnerability) instead.

On this repository it is the "Report a vulnerability" button under the Security tab.

Please include the affected version, the steps to reproduce and the possible impact. Only the latest version is maintained.

## Licence and trademarks

DocBranch is provided under the [MIT licence](LICENSE). Third-party components shipped in the package keep their own licences, listed in the [third-party notices](THIRD-PARTY-NOTICES.md) (in Traditional Chinese).

DocBranch is an independently developed tool. It is not affiliated with, partnered with or endorsed by the owners of the trademarks below.

- Git and the Git logo are either registered trademarks or trademarks of Software Freedom Conservancy, Inc.
- Microsoft, Windows, Word and Excel are trademarks of the Microsoft group of companies.
