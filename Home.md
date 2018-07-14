# Wiki 目錄

1. [基本使用](https://github.com/HTLife/ccu-thesis/wiki/home)
2. [中英文對照目錄](https://github.com/HTLife/ccu-thesis/wiki/%E4%B8%AD%E8%8B%B1%E6%96%87%E7%9B%AE%E9%8C%84)


## 必要軟體及工具

  * LaTeX 套件：請安裝包含 XeLaTeX 的套件，如 texlive、MikTeX 等。
  * 編輯器：由於我的樣版用 UTF-8 編碼，請使用支援 UTF-8 編碼的文字編輯器。
  * 本模版：請點選 `Code` 裡的 `releases`，從裡面下載最新的版本，或直接 clone/fork 這個 repository。
  * 生成中英對照表(makeglossaries)用工具：安裝[Active perl](https://www.activestate.com/activeperl/downloads)

## 檔案介紹

您下載模版並解壓縮後，應該會看到這些檔案：

  * `ntuthesis.cls`：這是最重要的檔案，未來如果改版，通常只要下載新版將這個檔案覆蓋即可。
  * `thesis_vars.tex`：設定您的個人資訊。
  * `thesis.tex`：論文的主檔案。
  * 其它的 tex 檔、png 檔：作為範例使用。
  * `Makefile`：供 `gnu make` 使用，如果您不知道 `make` 是什麼，您可以不管它。
  * `clean.bat`: Windows下清除暫存檔用，在windows桌面環境下對檔案雙擊右鍵即可執行，有時latex編譯錯誤刪除暫存檔可解決問題。
  * `glossary.tex`: 中英文對照列表

## 撰寫您的論文

在撰寫論文前，請您編輯 `thesis_vars.tex`，將裡面的資訊改成您的正確資訊。這裡的指令有兩種，一種是只有一個參數的指令，請您直接設定正確的值，例如

    \day{25}

而另一種指令有兩個參數，請您依序填入 *英文值* 和 *中文值* ，如

    \author{English Name}{中文姓名}

待 `thesis_vars.tex` 編輯完畢，請您再試著編譯 `thesis.tex`。如果能順利產生 `thesis.pdf`，您已經可以開始撰寫您的論文了，祝您順利畢業！

# 自動生成中英文對照表
## 開始之前的準備
1. 安裝makeglossaries用的[Active perl](https://www.activestate.com/activeperl/downloads)
2. 安裝完成後，如果原本TexStudio是開啟的，要重新關閉再打開，使TexStudio找到新安裝perl的路徑

## 樣版說明

`ntuthesis.cls` 提供 `ntuthesis` 這個 `class`。`ntuthesis` 繼承自 `book`，所以所有 `book` 的參數 `ntuthesis` 都可以接受。例如您想帶入 `oneside`，則您可以修改 `thesis.tex` 的第一行：

    \documentclass[oneside, ...]{ntuthesis}

`ntuthesis` 已經帶入 `a4paper` 和 `12pt` 這兩個參數了，您不需再額外指定。

除了 `book` 支援的參數之外，`ntuthesis` 還額外支援以下參數：

  * `phd`：如果您要撰寫博士論文，請使用本參數。如 `\documentclass[phd]{ntuthesis}`。
  * `proposal`：如果您要撰寫博士論文計畫提案書，請使用本參數。如 `\documentclass[proposal]{ntuthesis}`。另外別忘記將 `thesis.tex` 裡的 `\makecertification` 註解掉。
  * `singlespacing` 和 `onehalfspacing`：本論文格式預設使用 double space，若您想用 single space 或 one-half space，請加上 `singlespacing` 或 `onehalfspacing` 參數。

## 使用Glossary
1. 在glossary.tex中，以\gnew(有縮寫)或\gnewNA(沒有縮寫)語法加入條目
2. 引用時則使用\gRef{SLAM}。沒有縮寫用\gRefNA{monocular}
3. 編譯latex時的順序中，加入makeglossaries。因此會變成 (xelatex=>bibtex=>makeglossaries=>xelatex=>xelatex)。如果沒有新增條目就不用makeglossaries。如果使用的是TexStudio可以在Tools=>Commands=>Makeglossaries

>如果在makeglossaries時出現以下錯誤，可以安裝[Active perl](https://www.activestate.com/activeperl/downloads)解決
```
Process started: makeglossaries.exe "thesis"
makeglossaries.exe: The script engine could not be found. makeglossaries.exe: Data: scriptEngine="perl.exe"
Process exited with error(s)
```


## PDF 保護

使用 [PDFtk](http://www.pdflabs.com/tools/pdftk-the-pdf-toolkit/)，您可以用下列指令加上中正大學規定的 PDF 相關保護設定：

    pdftk <input.pdf> output <output.pdf> owner_pw <password> allow printing allow ScreenReaders

(感謝 [yttsao](https://github.com/yttsao) 分享)