# 自動解鎖

要完全自動化遊戲，可以使用 `unlock()` 函數來自動解鎖功能。
例如，你可以使用 `unlock(Unlocks.Speed)` 和 `unlock(Unlocks.Expand)` 來解鎖速度和擴張升級。

要確定解鎖的成本，只需像對植物或物品一樣使用 `get_cost()` 函數。
示例：
`get_cost(Unlocks.Loops)`
返回 `{Items.Hay:5}`
