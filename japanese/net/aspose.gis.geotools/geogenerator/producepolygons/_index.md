---
title: "GeoGenerator.ProducePolygons"
second_title: "Aspose.GIS for .NET API リファレンス"
description: "GeoGenerator メソッド。指定された数のランダムなアイテムを持つ新しい IPolygon 列挙子を作成し、すべてが指定された範囲内にあります。"
type: docs
weight: 30
url: /ja/net/aspose.gis.geotools/geogenerator/producepolygons/
---
## GeoGenerator.ProducePolygons method

指定された数のランダム項目を持つ新しい IPolygon 列挙子を作成し、すべてが指定された範囲内に収まります。

```csharp
public static IEnumerable<IPolygon> ProducePolygons(Extent rect, PolygonGeneratorOptions options)
```

| パラメーター | 型 | 説明 |
| --- | --- | --- |
| rect | Extent | 指定領域（[`Extent`](../../../aspose.gis/extent/) を参照） |
| options | PolygonGeneratorOptions | ポリゴン作成オプション（[`PolygonGeneratorOptions`](../../polygongeneratoroptions/) を参照） |

### 戻り値

ポリゴンの配列（[`IPolygon`](../../../aspose.gis.geometries/ipolygon/) の列挙を参照）

### 例外

| 例外 | 条件 |
| --- | --- |
| ArgumentOutOfRangeException | ポリゴンの数は 1 より大きくなければなりません。 |
| NullReferenceException | Extent は値を持つ必要があります（NULL であってはいけません） |
| ArgumentException | 最小長さと最大長さは等しくなく、0 より大きくなければなりません。 |
| ArgumentException | 最大長さは最小長さより大きくなければなりません |

### 関連項目

* interface [IPolygon](../../../aspose.gis.geometries/ipolygon/)
* class [Extent](../../../aspose.gis/extent/)
* class [PolygonGeneratorOptions](../../polygongeneratoroptions/)
* class [GeoGenerator](../)
* namespace [Aspose.Gis.GeoTools](../../geogenerator/)
* assembly [Aspose.GIS](../../../)


