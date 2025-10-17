# 列表

列表是在單個變量中存儲多個值的簡單方法。
新列表的創建方式如下：

`list = [2, True, Items.Hay]`

這個列表現在包含了 `2`、`True` 和 `Items.Hay` 這些值。
列表也可以是空的：

`empty_list = []`

你可以通過索引訪問列表中的元素。第一個元素的索引是 `0`，第二個是 `1`，第三個是 `2`……

種植紅蘿蔔
`list = [Entities.Tree, Entities.Carrot, Entities.Pumpkin]
plant(list[1])`

你可以使用 for 循環疊代列表。下面的例子計算了列表中所有元素的和。

`list = [4, 7, 2, 5]
sum = 0
for number in list:
	sum += number`
`sum` 現在是 `18`

使用以下列表方法可添加和刪除元素：

`list.append(elem)` 在列表末尾添加一個元素：

`list = [2, 6, 12]
list.append(7)`
`list` 現在是 `[2, 6, 12, 7]`

`list.remove(elem)` 從列表中移除某個元素第一次出現的項：

`list = [1, 2, 4, 2]
list.remove(2)`
`list` 現在是 `[1, 4, 2]`

`list.insert(index, elem)` 在給定索引處插入一個元素：

`list = [Entities.Tree, Items.Hay]
list.insert(1, Items.Wood)`
`list` 現在是 `[Entities.Tree, Items.Wood, Items.Hay]`

`list.pop(index)` 移除指定索引處的元素。
如果未指定索引，則移除最後一項。

`list = [3, 5, 8, 25]
list.pop()`
`list` 現在是 `[3, 5, 8]`
`list.pop(1)`
`list` 現在是 `[3, 8]`

`len()` 函數返回列表的長度。
`list = [3, 2, 1]
x = len(list)`
`x` 現在是 `3`

列表具有引用語義。也就是說，將一個列表賦給一個變量，會將相應的列表對象賦給該變量，而不是創建列表的複製副本。
如果兩個變量引用同一個列表，更改列表會同時影響這兩個變量。

`a = [1,2]
b = a
b.pop()`
`a` 和 `b` 現在都是 `[1]`
