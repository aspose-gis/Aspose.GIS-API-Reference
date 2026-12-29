---
title: "GeoGenerator.ProduceLines"
second_title: "Aspose.GIS for .NET API リファレンス"
description: "GeoGenerator メソッド。指定された数のランダムなアイテムを持つ新しい ILineString 列挙子を作成し、すべてが指定された範囲内にあります。"
type: docs
weight: 10
url: /ja/net/aspose.gis.geotools/geogenerator/producelines/
---
## GeoGenerator.ProduceLines method

指定された数のランダム項目を持つ新しい ILineString 列挙子を作成し、すべてが指定された範囲内に収まります。

```csharp
public static IEnumerable<ILineString> ProduceLines(Extent rect, LineGeneratorOptions options)
```

| パラメーター | 型 | 説明 |
| --- | --- | --- |
| rect | Extent | 指定領域（[`Extent`](../../../aspose.gis/extent/) を参照） |
| options | LineGeneratorOptions | ライン作成オプション（[`LineGeneratorOptions`](../../linegeneratoroptions/) を参照） |

### 戻り値

ラインの配列（[`ILineString`](../../../aspose.gis.geometries/ilinestring/) の列挙を参照）

### 例外

| 例外 | 条件 |
| --- | --- |
| ArgumentOutOfRangeException | ラインの数は 1 より大きくなければなりません。 |
| NullReferenceException | Extent は値を持つ必要があります（NULL であってはいけません） |

### 関連項目

* interface [ILineString](../../../aspose.gis.geometries/ilinestring/)
* class [Extent](../../../aspose.gis/extent/)
* class [LineGeneratorOptions](../../linegeneratoroptions/)
* class [GeoGenerator](../)
* namespace [Aspose.Gis.GeoTools](../../geogenerator/)
* assembly [Aspose.GIS](../../../)


