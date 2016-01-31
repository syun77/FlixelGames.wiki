EZPlatformer(http://haxeflixel.com/demos/EZPlatformer/) の個人的な解析メモ

# マップデータ
* assets/level.csv

## マップの表示

```haxe
_level = new FlxTilemap();
_level.loadMap(Assets.getText("assets/level.csv"), GraphicAuto, 0, 0, FlxTilemap.AUTO);
add(_level);
```