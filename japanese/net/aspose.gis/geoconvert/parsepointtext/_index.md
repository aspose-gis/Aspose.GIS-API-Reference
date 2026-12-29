---
title: "GeoConvert.ParsePointText"
second_title: "Aspose.GIS for .NET API リファレンス"
description: "GeoConvert メソッド。座標を含む文字列を IPoint オブジェクトに変換します。"
type: docs
weight: 20
url: /ja/net/aspose.gis/geoconvert/parsepointtext/
---
## GeoConvert.ParsePointText method

座標を含む文字列を IPoint オブジェクトに変換します。

```csharp
public static IPoint ParsePointText(string text)
```

| パラメーター | 型 | 説明 |
| --- | --- | --- |
| テキスト | String | 変換する座標を含む文字列です。文字列は緯度と経度の両方の座標を含んでいる必要があります。座標は空白、カンマ、またはセミコロンで区切られるべきです。 |

### 戻り値

入力文字列に相当する座標を持つ IPoint オブジェクト。

### 例外

| 例外 | 条件 |
| --- | --- |
| [GisException](../../gisexception/) |  |

## 備考

例: "80° 151°", "74°50.82', 172°08.21'", "80°;151°", "2CMB", "2CMB6682893142", "2C MB 66828 93142", "WMAQ12405535".

### 関連項目

* interface [IPoint](../../../aspose.gis.geometries/ipoint/)
* class [GeoConvert](../)
* namespace [Aspose.Gis](../../geoconvert/)
* assembly [Aspose.GIS](../../../)


