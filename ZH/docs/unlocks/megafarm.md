# 巨型農場

這個極其強大的解鎖項讓你能夠使用多架無人機。

和以前一樣，一開始只有一架無人機。額外的無人機必須先被生成，且程序終止後便會消失。
每架無人機運行的都是自己獨立的程序。新無人機可以使用 `spawn_drone(function)` 函數生成。

`def drone_function():
    move(North)
    do_a_flip()

spawn_drone(drone_function)`

以上代碼會在運行 `spawn_drone(function)` 命令的無人機所在位置生成一架新的無人機。新無人機隨後開始執行指定的函數，完成後便會自動消失。

無人機之間不會相互碰撞。

使用 `max_drones()` 獲取可生成的無人機數量上限。
使用 `num_drones()` 獲取農場上已有的無人機數量。

## 示例：

`def harvest_column():
    for _ in range(get_world_size()):
        harvest()
        move(North)

while True:
    if spawn_drone(harvest_column):
        move(East)`

這段代碼會讓你的第一架無人機水平移動，並生成更多的無人機。生成的無人機將垂直移動並收穫其路徑上的一切資源。

如果生成的無人機數量已達上限，`spawn_drone()` 將甚麼也不做並返回 `None`。

以下是另一個為每架無人機傳遞不同方向的示例。
`for dir in [North, East, South, West]:
    def task():
        move(dir)
        do_a_flip()
    spawn_drone(task)`

<spoiler=顯示提示>這個並行 `for_all` 函數超級實用，可接受任何函數並在每個農場地塊上運行。它會利用所有可用的無人機來做到這一點。

`def for_all(f):
	def row():
		for _ in range(get_world_size()-1):
			f()
			move(East)
		f()
	for _ in range(get_world_size()):
		if not spawn_drone(row):
			row()
		move(North)

for_all(harvest)`

一個特別有用的模式是，如果有可用的無人機就生成一架，沒有就自己執行。

`if not spawn_drone(task):
	task()`
</spoiler>

## 等待另一架無人機

使用 `wait_for(drone)` 函數來等待另一架無人機完成。你在生成無人機時會收到 `drone` 句柄。
`wait_for(drone)` 返回另一架無人機正在運行的函數的返回值。

`def get_entity_type_in_direction(dir):
    move(dir)
    return get_entity_type()

def zero_arg_wrapper():
    return get_entity_type_in_direction(North)
drone = spawn_drone(zero_arg_wrapper)
print(wait_for(drone))`

請注意，生成無人機需要時間，所以不建議為每件小事都生成一架新的無人機。

你可以用 `has_finished(drone)` 來看看無人機是不是已經完成了，不用等。

## 無共享內存

每架無人機都有自己的內存，不能直接讀取或寫入另一架無人機的全局變量。

`x = 0

def increment():
    global x
    x += 1

wait_for(spawn_drone(increment))
print(x)`

這段代碼將打印 `0`，因為新的無人機增加了它自己的全局 `x` 副本的值，但不影響第一架無人機的 `x`。

## 競態條件

多架無人機可以同時與同一個農場地塊交互。如果兩架無人機在同一個 tick 內與同一個地塊交互，兩個交互都會發生，但結果可能會因交互的順序而異。

例如，想像無人機 `0` 和 `1` 都在同一棵即將完全成熟的樹上方。
無人機 `0` 調用
`use_item(Items.Fertilizer)`
無人機 `1` 調用
`harvest()`

如果兩個操作同時發生，樹將先被施肥再被收穫。在這種情況下，你將從中獲得木材。但是，如果無人機 `1` 稍微快一點，就會在給樹施肥前執行收穫，也因此不會得到木材。
這就是所謂的“競態條件”，屬於並行編程中的一個常見問題，結果取決於操作執行的順序。

多架無人機同時在同一位置運行相同代碼時，還有可能發生以下問題。
`if get_water() < 0.5:
    use_item(Items.Water)`

如果多架無人機同時運行這段代碼，則會都運行第一行，從而進入 `if` 塊，接着又都會使用水，導致浪費大量的水。
當一架無人機執行到第二行時，`get_water()` 可能不再小於 `0.5`，因為另一架無人機在此期間已經給地塊澆了水。
