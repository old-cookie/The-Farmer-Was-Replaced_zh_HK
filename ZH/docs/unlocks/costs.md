# 成本

任何成本都可以表示為一個將物品映射到數字的字典。

`get_cost()` 函數返回的就是這樣一個字典：某種植物或某個解鎖項的成本。

`get_cost(Entities.Pumpkin)`
返回 `{Items.Carrot:1}`

對於解鎖項，若傳遞可選的第二個參數，則可獲取你想要的解鎖等級對應的成本。默認情況下為當前的解鎖等級。

`get_cost(Unlocks.Loops, 0)`
返回 `{Items.Hay:5}`

對於已經達到最高等級的解鎖項，`get_cost()` 將返回 `None`。

使用示例如下：
`cost = get_cost(something)
for item in cost:
	amount_of_this_item_needed = cost[item]`
