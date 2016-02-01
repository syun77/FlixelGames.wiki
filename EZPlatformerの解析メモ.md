EZPlatformer(http://haxeflixel.com/demos/EZPlatformer/) の個人的な解析メモ

# マップデータ
* assets/level.csv

## マップの表示

マップデータのCSVを `Assets.getText` で取得。そしてFlxTilemapで表示

```hx
// FlxTilemap生成
_level = new FlxTilemap();
// マップデータのテキストCSV取得
var map = Assets.getText("assets/level.csv");
// マップの生成 (タイル画像は自動)
_level.loadMap(map, GraphicAuto, 0, 0, FlxTilemap.AUTO);
add(_level);
```

# プレイヤー

## プレイヤーの生成

* maxVelocity に速度制限値を設定
  * x: 80
  * y: 200
* acceleration.y に落下時の加速度を設定
  * y: 200
* drag.x に速度の減衰値を設定
  * x: 80 * 4

```hx
// プレイヤー生成
_player = new FlxSprite(FlxG.width / 2 - 5);
// 赤い矩形の画像
_player.makeGraphic(8, 8, FlxColor.CRIMSON);
// 移動速度制限を設定
_player.maxVelocity.set(80, 200);
// 落下時の加速度の設定
_player.acceleration.y = 200;
// 移動量の減衰値を設定
_player.drag.x = _player.maxVelocity.x * 4;
add(_player);
```

## プレイヤー移動

```hx
// 左右移動の加速度を初期化
_player.acceleration.x = 0;
		
if (FlxG.keys.anyPressed(["LEFT", "A"]))
{
  // 左に移動 (80 * 4)
  _player.acceleration.x = -_player.maxVelocity.x * 4;
}
		
if (FlxG.keys.anyPressed(["RIGHT", "D"]))
{
  // 右に移動 (80 * 4)
  _player.acceleration.x = _player.maxVelocity.x * 4;
}
		
if (FlxG.keys.anyJustPressed(["SPACE", "UP", "W"]) && _player.isTouching(FlxObject.FLOOR))
{
  // ジャンプ (200 / 2)
  _player.velocity.y = -_player.maxVelocity.y / 2;
}
```

## プレイヤーまとめ
|行動|パラメータ|値|
|:--|:--|:--|
|移動量の制限(X)|maxVelocity.x|80|
|移動量の制限(Y)|maxVelocity.y|200|
|加速度(Y)|acceleration.y|200|
|移動量の減衰(X)|drag.x|80 * 4|
|左移動|acceleration.x|-80 * 4|
|右移動|acceleration.x|80 * 4|
|ジャンプ|velocity.y|200 / 2|

