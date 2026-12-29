---
title: "インターフェイス IPolygon"
second_title: "Aspose.GIS for .NET API リファレンス"
description: "Aspose.Gis.Geometries.IPolygon インターフェイス。境界が線形リングで定義される IPolygon。"
type: docs
weight: 2880
url: /ja/net/aspose.gis.geometries/ipolygon/
---
## IPolygon interface

`IPolygon` は境界が線形リングで定義されています。

```csharp
public interface IPolygon : ICurvePolygon, IEquatable<IPolygon>
```

## プロパティ

| 名前 | 説明 |
| --- | --- |
| [ExteriorRing](../../aspose.gis.geometries/ipolygon/exteriorring/) { get; } | 外部リングを取得します。 |

## メソッド

| 名前 | 説明 |
| --- | --- |
| [GetInteriorRing](../../aspose.gis.geometries/ipolygon/getinteriorring/)(int) | インデックスで内部リングを取得します。 |
| [ToEditable](../../aspose.gis.geometries/ipolygon/toeditable/)() | このジオメトリの編集可能なコピーを取得します。 |

### 関連項目

* interface [ICurvePolygon](../icurvepolygon/)
* namespace [Aspose.Gis.Geometries](../../aspose.gis.geometries/)
* assembly [Aspose.GIS](../../)


