---
title: "GeoConvert.TryParsePointText"
second_title: "Aspose.GIS for .NET API リファレンス"
description: "GeoConvert メソッド。座標を含む文字列を IPoint オブジェクトに変換します。戻り値は変換が成功したか失敗したかを示します。"
type: docs
weight: 30
url: /ja/net/aspose.gis/geoconvert/tryparsepointtext/
---
## GeoConvert.TryParsePointText method

座標を含む文字列を IPoint オブジェクトに変換します。戻り値は変換が成功したか失敗したかを示します。

```csharp
public static bool TryParsePointText(string text, out IPoint point)
```

| パラメーター | 型 | 説明 |
| --- | --- | --- |
| テキスト | String | 変換する座標を含む文字列です。文字列は緯度と経度の両方の座標を含んでいる必要があります。座標は空白、カンマ、またはセミコロンで区切られるべきです。 |
| ポイント | IPoint& | このメソッドが戻ると、変換が成功した場合は解析された座標を持つ IPoint オブジェクトが含まれ、失敗した場合は null が返されます。 |

### 戻り値

テキストが正常に解析された場合は True、そうでない場合は False です。

## 備考

例: "80° 151°", "74°50.82', 172°08.21'", "80°;151°", "2CMB", "2CMB6682893142", "2C MB 66828 93142", "WMAQ12405535".

### 関連項目

* interface [IPoint](../../../aspose.gis.geometries/ipoint/)
* class [GeoConvert](../)
* namespace [Aspose.Gis](../../geoconvert/)
* assembly [Aspose.GIS](../../../)


