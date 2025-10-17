# 函數

使用 `def` 關鍵字來定義一個新函數：
`def f(arg1, arg2 = False):
	#函數代碼`

你可以使用調用運算符 `()` 來調用函數：
`f(42)`

另請參閱[作用域](docs/scripting/scopes.md)來了解函數中的局部變量和全局變量。

## 介紹

你已經見過像 `harvest()` 這樣的內置函數。
你也可以定義自己的函數，從而以模塊化的方式組織你的代碼。簡單來說，你可以給一個代碼塊命名，以便之後從任何地方調用該代碼塊。

## 函數定義

例如，你可以定義一個多次移動無人機的函數。

`def move_n_dir(n, dir):
	for i in range(n):
		move(dir)`

`def` 關鍵字表示這是一個函數定義。
`move_n_dir` 是函數綁定的名稱。這可以是任何有效的變量名，並將用於調用該函數。
`n` 和 `dir` 是形式參數（形參），即用於接收傳入函數的值的變量，這些值也稱為實際參數（實參）。你可以根據需要向函數定義中添加任意數量的形參。
`:` 之後是函數被調用時將運行的代碼塊。

根據上述定義，以下代碼將無人機向 `North` 移動 `10` 格，向 `West` 移動 `2` 格。

`move_n_dir(10, North)
move_n_dir(2, West)`

看到 `def function():` 時，應該把它想像成一個這樣的變量賦值：
`function = create_new_function_object()`
與所有賦值一樣，不能在變量被賦值之前使用變量！
`def` 語句必須在任何函數調用之前運行。
這段代碼會拋出一個錯誤：

`func()
def func():
	pass`

## 返回值

使用 `return` 關鍵字使函數返回一個值。
例如，以下函數定義了異或運算。如果一個值為 `True` 而另一個為 `False`，異或運算返回 `True`：

`def xor(a, b):
	return a != b

if xor(True, False):
	do_a_flip()`

[元組](docs/scripting/tuples.md)允許返回多個值。

## 默認參數

你還可以賦予默認值，即在沒有傳遞參數的情況下將使用的值。

`def f(a = False):
	if a:
		do_a_flip()

f()

f(True)`

有默認值的參數後面不能跟沒有默認值的參數。

## 高級函數用法

函數就像任何其他值一樣是值，而 `def` 語句就像一個賦值語句，將函數賦給你所起的任何名稱。
因此，你可以這麼做：

`def f():
	def d():
		do_a_flip()
	return d

f()()`

這裏 `f()` 調用函數 `f`，它會定義並返回一個新函數 `d`。第二個 `()` 則執行返回的函數並執行翻轉。
（寫這種代碼通常不是一個好主意，因為很難看清具體情況）

將其他函數作為參數的函數可以讓你寫出很有創意的代碼：

`def f(g, arg):
	for _ in range(10):
		g(arg)

f(move, North)
f(use_item, Items.Fertilizer)`

這段代碼將無人機向 `North` 移動 10 次，然後使用肥料 10 次。
