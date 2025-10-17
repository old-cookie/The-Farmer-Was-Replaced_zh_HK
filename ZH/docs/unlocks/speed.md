# 速度升級

執行速度翻倍了。問題是，無人機現在收穫的速度比草生長的速度還快，導致根本沒有收成。為了解決這個問題，現在解鎖了 [if](docs/scripting/if.md) 分支和 [can_harvest](functions/can_harvest) 函數。

## 在收穫前檢查

到目前為止，我們只用 `True` 和 `False` 作為條件，這對於 `if` 來說當然不是很有用。

新函數 `can_harvest()` 提供了一個更好的條件。如果無人機下方的植物可以被收穫，`can_harvest()` 返回 `True`，否則返回 `False`。

`if can_harvest():
	#做點甚麼`

之所以可以像這樣將該函數作為條件，是因為它會返回一個布爾值。

返回值本質上意味着在功能執行後，函數調用表達式的求值結果就是返回的值。

當上面的代碼運行時會發生甚麼：
	-運行 if 語句
	-調用 `can_harvest()`
	-`can_harvest()` 執行其功能
	-`can_harvest()` 返回 `True` 或 `False`
	-語句現在變成了 `if True:` 或 `if False:`
	-只有在可以收穫時，才會執行代碼塊

現在我們可以使用 `if` 來防止無人機過早收穫。
