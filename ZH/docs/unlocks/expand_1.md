# 擴張 1

<unlock=for>另請參閱[擴張_2](docs/unlocks/expand_2.md)

</unlock>你的農場變大了！但如果不能移動無人機，多出來的空間也就沒甚麼用了，所以有了新的函數 `move()` 來移動無人機。`move()` 要求指定無人機要移動的方向，為此還引入了四個新的常量：`North, East, South, West`

例如，`move(North)` 會將無人機向北移動一格。

如果超過農場邊緣，無人機將被移動到農場的另一邊。
以下示例代碼將使無人機一直向北移動，並在到達農場邊緣時繞回到起點：

`while True:
	move(North)`
