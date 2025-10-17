# 字典

字典是一種可將鍵映射到值的數據結構，就像現實世界中的字典將單詞映射到各自的定義一樣，便於我們進行快速查詢。

字典的創建方式如下：
`right_of = {North:East, East:South, South:West, West:North}`

冒號前的表達式是鍵，冒號後的表達式是鍵映射到的值。
上面的字典將每個方向映射到它右邊的方向。

以下是另一個將無人機位置映射到其下方實體的字典。
`x, y = get_pos_x(), get_pos_y()
entity_dict = {(x,y):get_entity_type()}`

訪問映射到鍵的值類似於訪問列表中的元素：
`value = dict[key]`

示例：
`orientation = right_of[South]`
這會將 `orientation` 設置為 `West`。

你可以這樣向字典添加一個新的鍵值對：
`dict[key] = value`

示例：
`entity_dict[(get_pos_x(), get_pos_y())] = get_entity_type()`
這會更新當前位置存儲的實體。

鍵是唯一的，所以添加一個字典中已存在的鍵會覆蓋之前的值。

使用 `dict.pop(key)` 從 `dict` 中移除一個鍵值對。

如果 `key` 是 `dict` 中的一個鍵，則對 `key in dict` 求值的結果為 `True`，否則為 `False`。
所以你可以使用 `if key in dict:` 來檢查 `dict` 是否包含該鍵。

將字典放入 for 循環中可以疊代所有的鍵：
`for key in dict:
	value = dict[key]`

但無法保證鍵的疊代順序。

另請參閱[集合](docs/scripting/sets.md)
