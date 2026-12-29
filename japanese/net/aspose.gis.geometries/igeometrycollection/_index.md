---
title: "インターフェイス IGeometryCollection"
second_title: "Aspose.GIS for .NET API リファレンス"
description: "Aspose.Gis.Geometries.IGeometryCollection インターフェイス。IGeometryCollection は、1 つ以上のジオメトリのコレクションである IGeometry です。"
type: docs
weight: 2790
url: /ja/net/aspose.gis.geometries/igeometrycollection/
---
## IGeometryCollection interface

`IGeometryCollection` は、1 つ以上のジオメトリのコレクションである [`IGeometry`](../igeometry/) です。

```csharp
public interface IGeometryCollection : IEnumerable<IGeometry>, IEquatable<IGeometryCollection>, 
    IGeometry
```

## プロパティ

| 名前 | 説明 |
| --- | --- |
| [Count](../../aspose.gis.geometries/igeometrycollection/count/) { get; } | このコレクション内のジオメトリ数を取得します。 |
| [Item](../../aspose.gis.geometries/igeometrycollection/item/) { get; } | 指定されたインデックスの [`IGeometry`](../igeometry/) を取得します。 |

## メソッド

| 名前 | 説明 |
| --- | --- |
| [GetPointOnSurface](../../aspose.gis.geometries/igeometrycollection/getpointonsurface/)() | このコレクション内のいずれかのサーフェス上に必ず存在する点を見つけます。 |
| [ReplacePolygonsByLines](../../aspose.gis.geometries/igeometrycollection/replacepolygonsbylines/)() | このジオメトリの線として表現されたポリゴンを取得します。 |
| [ToEditable](../../aspose.gis.geometries/igeometrycollection/toeditable/)() | このジオメトリの編集可能なコピーを取得します。 |
| [ToLinearGeometry](../../aspose.gis.geometries/igeometrycollection/tolineargeometry/#tolineargeometry)() | デフォルトの `tolerance` を使用して、このジオメトリの近似または等価な非曲線バージョンを取得します。 |
| [ToLinearGeometry](../../aspose.gis.geometries/igeometrycollection/tolineargeometry/#tolineargeometry_1)(double) | 指定された `tolerance` を使用して、このジオメトリの近似または等価な非曲線バージョンを取得します。 |

### 関連項目

* interface [IGeometry](../igeometry/)
* namespace [Aspose.Gis.Geometries](../../aspose.gis.geometries/)
* assembly [Aspose.GIS](../../)


