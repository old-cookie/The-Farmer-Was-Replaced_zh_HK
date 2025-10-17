# 感官

無人機現在能看見了！

函數 `get_pos_x()` 和 `get_pos_y()` 返回無人機當前的 x 和 y 坐標。在起始位置時，返回的都是 `0`。x 坐標向 `East` 方向每格增加 `1`，y 坐標向 `North` 方向每格增加 `1`。

`num_items(item)` 返回你擁有某種物品的數量。
例如，`num_items(Items.Hay)` 就會返回你擁有的乾草數量。

`get_entity_type()` 和 `get_ground_type()` 返回無人機下方的實體或地塊類型。

如果在灌木上方，就翻轉一次：
`if get_entity_type() == Entities.Bush:
	do_a_flip()`

`None` 關鍵字現在也解鎖了！`None` 是一個表示沒有值的值。
例如，一個沒有 `return` 語句的函數實際上就會返回 `None`。

如果無人機下方沒有實體，`get_entity_type()` 會返回 `None`。

如果想知道你擁有的某個特定解鎖項的數量，請使用 `num_unlocked(unlock)` 函數。

例如，`num_unlocked(Unlocks.Speed)` 會返回你擁有的速度升級的數量。

如果感官已解鎖，`num_unlocked(Unlocks.Senses)` 會返回 `1`，否則返回 `0`。

你也可以對物品、實體或地塊使用 `num_unlocked()`，已解鎖會返回 `1`，否則返回 `0`。

注意，`num_unlocked(Unlocks.Carrots)` 會返回紅蘿蔔被解鎖/升級的次數。
`num_unlocked(Items.Carrot)` 則只會返回 `0` 或 `1`。（其他植物也一樣）
