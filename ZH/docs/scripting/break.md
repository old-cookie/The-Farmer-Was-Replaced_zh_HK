# 中斷

`break` 允許提前停止循環。當執行到 `break` 語句時，會立即退出最內層的循環，並開始運行該循環之後的代碼。

`for i in range(10):
	break
print(i)`
這段代碼會打印 `0`，因為在循環的第一次疊代中 `i` 是 `0`，然後 `break` 語句結束了循環。

該語句也適用於 `while` 循環。

`while True:
	if can_harvest():
		break`

這段代碼會一直運行 `while` 循環，直到 `can_harvest()` 為 `True`。
其效果與以下代碼相同：

`while not can_harvest():
	pass`

在嵌套循環中，`break` 始終退出最內層的循環。

`for i in range(10):
	for j in range(10):
		break
		print("這句永遠不會打印")
	print("這句會打印 10 次")`