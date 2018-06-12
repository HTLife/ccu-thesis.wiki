# 自動生成中英文對照表


1. 在glossary.tex中，以\gnew(有縮寫)或\gnewNA(沒有縮寫)語法加入條目
2. 引用時則使用\gRef{SLAM}。沒有縮寫用\gRefNA{monocular}
3. 編譯latex時的順序中，加入makeglossaries。因此會變成 (xelatex=>bibtex=>makeglossaries=>xelatex=>xelatex)。如果沒有新增條目就不用makeglossaries。如果使用的是TexStudio可以在Tools=>Commands=>Makeglossaries

如果在makeglossaries時出現以下錯誤，可以安裝[Active perl](https://www.activestate.com/activeperl/downloads)解決
```
Process started: makeglossaries.exe "thesis"
makeglossaries.exe: The script engine could not be found. makeglossaries.exe: Data: scriptEngine="perl.exe"
Process exited with error(s)
```