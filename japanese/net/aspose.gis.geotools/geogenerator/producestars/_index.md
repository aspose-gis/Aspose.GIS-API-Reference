---
title: "GeoGenerator.ProduceStars"
second_title: "Aspose.GIS for .NET API リファレンス"
description: "GeoGenerator メソッド。 指定された範囲内にある星の配列を作成します"
type: docs
weight: 40
url: /ja/net/aspose.gis.geotools/geogenerator/producestars/
---
## GeoGenerator.ProduceStars method

指定された範囲内にある星の配列を作成します。

```csharp
public static IEnumerable<IPolygon> ProduceStars(Extent rect, StarGeneratorOptions options)
```

| パラメーター | 型 | 説明 |
| --- | --- | --- |
| rect | Extent | 指定領域（[`Extent`](../../../aspose.gis/extent/) を参照） |
| options | StarGeneratorOptions | ポリゴン作成オプション（[`StarGeneratorOptions`](../../stargeneratoroptions/) を参照） |

### 戻り値

星の配列（[`IPolygon`](../../../aspose.gis.geometries/ipolygon/) の列挙を参照）

### 例外

| 例外 | 条件 |
| --- | --- |
| ArgumentOutOfRangeException | 星の数は1より大きくなければなりません。 |
| NullReferenceException | Extent は値を持つ必要があります（NULL であってはいけません） |
| ArgumentException | 最小長さと最大長さは等しくなく、3 より大きくなければなりません |
| ArgumentException | 最大長さは最小長さより大きくなければなりません |

### 関連項目

* interface [IPolygon](../../../aspose.gis.geometries/ipolygon/)
* class [Extent](../../../aspose.gis/extent/)
* class [StarGeneratorOptions](../../stargeneratoroptions/)
* class [GeoGenerator](../)
* namespace [Aspose.Gis.GeoTools](../../geogenerator/)
* assembly [Aspose.GIS](../../../)


