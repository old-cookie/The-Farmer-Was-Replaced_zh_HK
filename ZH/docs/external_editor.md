# 外部編輯器

遊戲內置的文本編輯器通常足以用來玩這款遊戲，但它當然比不上像 Visual Studio Code 這樣更複雜的文本編輯器。

遊戲將所有代碼文件保存為 .py 文件，以便用 Python 編輯器來進行編輯。
請注意，這只是為了方便。遊戲內的語言實際上並非 Python，只是足夠相近，因而可正常使用 Python 的智能提示（IntelliSense）。
你可以在[存檔文件夾](persistent_data_path/Saves)中找到這些文件。

每個存檔中還有一個 `__builtins__.py` 文件，其中包含與遊戲的內置函數匹配的 Python 內置定義，以啟用 IntelliSense。
VS Code 能夠自動檢測 `__builtins__.py`，但有些編輯器可能需要先執行 `from __builtins__ import *` 才能工作。

若要在無需重新加載存檔的情況下，於遊戲內看到外部更改，則必須啟用“文件監視器”選項。如果在外部創建或刪除文件，則仍需重新加載存檔才能查看。

## 使用 VS Code

Visual Studio Code 是《編程農場》推薦使用的代碼編輯器。

你可以[點擊此處](https://code.visualstudio.com/download)下載。

下載後，在 VS Code 中安裝 Python 擴展。

完成後，在 VS Code 中打開存放你的 `.py` 文件的[文件夾](persistent_data_path/Saves)。請務必打開整個文件夾，而不僅僅是單個文件，否則 `__builtins__.py` 文件將不起作用。

在遊戲中，確保你已經啟用了“文件監視器”選項。現在，每次你在 VS Code 中保存時，更改都會自動顯示在遊戲中。

就是這樣！現在你可以在專業的代碼編輯器中編寫你的代碼了！