# 擴張 2

你的農場又擴張了！現在地塊不再是整齊的一行，所以你需要想辦法遍歷一個方形網格。

在使用 `while` 循環的情況下，若尚未解鎖感官和運算符，則無法實現這一點。
那麼是時候介紹 `for` 循環了。

在 [For 循環](docs/scripting/for.md)頁面上可以閱讀所有關於 `for` 循環的內容，但目前你只需要用它來重複執行代碼固定的次數。

`#做 n 次翻轉
for i in range(5):
	do_a_flip()`

`range(n)` 創建了一個從 `0` 到 `n-1` 的數字範圍，其中包含 `n` 個元素。`for` 循環對序列中的每個元素執行一次循環體。在這個例子中，`do_a_flip()` 將被調用 `5` 次。

函數 `get_world_size()` 現在也可以使用了。它會返回你農場的邊長，以便你編寫的代碼在下次擴張升級後不會失效。

`for i in range(get_world_size()):
	harvest()
	move(North)`

在此示例中，不論農場多大，無人機都會收穫農場的一列。

如果想不出來該如何使無人機覆蓋整個農場移動，請看下面的提示。
<spoiler=顯示提示>當然，有多種方法都可以遍歷農場。
我們要找的是一種系統性的遍歷方法，確保代碼在農場再次擴大時也不會失效。
若要覆蓋到農場的每個地塊，其中一種系統性方法便是永遠重複以下兩個步驟：

1.向 `North` 移動，直到繞回原點。
2.向 `East` 移動。

`for i in range(get_world_size()):` 可能有助於將這個想法轉化為代碼。
</spoiler>
<spoiler=顯示可能的解決方案> 基本的遍歷可能如下所示：

`for i in range(get_world_size()):
	for j in range(get_world_size()):
		#在每個地塊上翻轉一次
		do_a_flip()
		move(North)
	move(East)`
</spoiler>
