# 紅蘿蔔

在用 `plant(Entities.Carrot)` 種植紅蘿蔔之前，必須先耕地，將地塊變為 `Grounds.Soil`。只需調用 `till()` 即可耕地。再次調用 `till()` 則會將其變回 `Grounds.Grassland`。

種植紅蘿蔔需要消耗木材和乾草。調用 `plant(Entities.Carrot)` 時，這些物品會自動被移除。

你可以在任何植物的[專屬頁面](objects/carrot)上查看其成本。
