---
title: "GeoGenerator.ProducePoints"
second_title: "Aspose.GIS for .NET API リファレンス"
description: "GeoGenerator メソッド。 指定された領域に属するポイントの配列を作成します"
type: docs
weight: 20
url: /ja/net/aspose.gis.geotools/geogenerator/producepoints/
---
## GeoGenerator.ProducePoints method

指定された領域に属する点の配列を作成します。

```csharp
public static IEnumerable<IGeometry> ProducePoints(Extent rect, PointGeneratorOptions options)
```

| パラメーター | 型 | 説明 |
| --- | --- | --- |
| rect | Extent | 指定領域（[`Extent`](../../../aspose.gis/extent/) を参照）。 |
| options | PointGeneratorOptions | ポイント作成オプション（[`PointGeneratorOptions`](../../pointgeneratoroptions/) を参照）。 |

### 戻り値

ポイントの配列（[`IGeometry`](../../../aspose.gis.geometries/igeometry/) の列挙を参照）。

### 例外

| 例外 | 条件 |
| --- | --- |
| ArgumentOutOfRangeException | ポイントの数は1より大きくなければなりません。 |
| NullReferenceException | Extent は値を持つ必要があります（NULL であってはなりません）。 |

### 関連項目

* interface [IGeometry](../../../aspose.gis.geometries/igeometry/)
* class [Extent](../../../aspose.gis/extent/)
* class [PointGeneratorOptions](../../pointgeneratoroptions/)
* class [GeoGenerator](../)
* namespace [Aspose.Gis.GeoTools](../../geogenerator/)
* assembly [Aspose.GIS](../../../)


