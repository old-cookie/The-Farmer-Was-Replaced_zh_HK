# For 循環

`for` 循環的運行方式與 Python 中類似。（在某些語言中稱為 foreach 循環，但不要與 C 風格的 for 循環混淆，那是不同的概念）。

`for i in sequence:
	#用 i 做點甚麼`

與 `while` 循環類似，`for` 循環也會重複調用一個代碼塊。但它不是基於條件循環，而是為序列中的每個元素執行一次循環體。

## 語法

for 循環的形式如下：

`for variable_name in sequence:
	#代碼塊`

`variable_name` 可以是你選擇的任何名稱。它是一個存儲序列中當前元素的變量。`sequence` 需要是某個可以疊代的值，比如一個數字範圍。代碼塊會為循環變量被賦值到的每個元素執行一次。

## 序列

[範圍](functions/range)      <unlock=lists>[列表](docs/scripting/lists.md)      </unlock><unlock=functions>[元組](docs/scripting/tuples.md)      </unlock><unlock=dicts>[字典](docs/scripting/dicts.md)      </unlock><unlock=sets>[集合](docs/scripting/sets.md)</unlock>

## 示例

`for i in range(5):
    harvest()`

這個循環會固定次數地執行循環體，基本上等同於如下代碼：

`i = 0
harvest()
i = 1
harvest()
i = 2
harvest()
i = 3
harvest()
i = 4
harvest()`

所以它會調用 `harvest()` 5 次。

另請參閱[Break](docs/scripting/break.md)和[Continue](docs/scripting/continue.md)。
