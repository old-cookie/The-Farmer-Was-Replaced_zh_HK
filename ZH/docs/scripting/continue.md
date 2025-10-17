# 繼續

`continue` 允許停止循環的當前疊代，並跳轉到最內層循環的下一次疊代。

`for i in range(10):
	continue
    print("這句永遠不會打印")`

這會運行循環的所有 `10` 次疊代，但 `continue` 之後的 `print` 語句始終被跳過。

該語句也適用於 `while` 循環。

`while True:
	if not can_harvest():
		continue
    
    harvest()`

這段代碼只在 `can_harvest()` 為 `True` 時調用 `harvest()`。
其效果與以下代碼相同：

`while True:
	if can_harvest():
		harvest()`

在嵌套循環中，`continue` 始終影響最內層的循環。

`for i in range(10):
	for j in range(10):
	    print("這句會打印 100 次")
		continue
		print("這句永遠不會打印")
	print("這句會打印 10 次")`