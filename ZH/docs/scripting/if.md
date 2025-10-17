# If 語句

你可以使用 if、elif 和 else 來有條件地運行代碼。

`if condition1:
	do_a_flip()
elif condition2:
	harvest()
else:
	do_a_flip()
	harvest()`

## 語法

`if` 語句可讓代碼僅在某個條件為 `True` 時運行，如同一個不循環的 `while` 循環。
`if` 語句就像 `while` 循環一樣會接受條件，如果條件求值為 `True`，則執行 if 代碼塊：

`#如果條件為 True，則翻轉
if condition:
	do_a_flip()`

你還可以在 if 之後添加一個 `else`，後者定義的是當條件求值為 `False` 時要執行的代碼。

如果 `condition` 為 True，則翻轉，否則收穫。
`if condition:
	do_a_flip()
else:
	harvest()`

`elif` 是 else if 的縮寫。

`if condition1:
	#a
else:
	if condition2:
		#b
	else:
		#c`

可以縮短為：

`if condition1:
	#a
elif condition2:
	#b
else:
	#c`
