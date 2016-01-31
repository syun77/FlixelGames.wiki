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
_level.loadMap(, GraphicAuto, 0, 0, FlxTilemap.AUTO);
add(_level);
```

# プレイヤー

```hx
```
