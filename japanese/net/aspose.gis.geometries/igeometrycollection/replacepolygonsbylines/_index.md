---
title: "IGeometryCollection.ReplacePolygonsByLines"
second_title: "Aspose.GIS for .NET API リファレンス"
description: "IGeometryCollection メソッド。このジオメトリのポリゴンを線として取得します。"
type: docs
weight: 40
url: /ja/net/aspose.gis.geometries/igeometrycollection/replacepolygonsbylines/
---
## IGeometryCollection.ReplacePolygonsByLines method

このジオメトリの線として表現されたポリゴンを取得します。

```csharp
public IGeometryCollection ReplacePolygonsByLines()
```

### 戻り値

ポリゴンジオメトリを持たないジオメトリです。以下の変換が適用されます：ポリゴンは線形化され（LineString に変換され）、マルチポリゴンはマルチラインストリングに結合されます。

### 例外

| 例外 | 条件 |
| --- | --- |
| ArgumentOutOfRangeException |  |

### 関連項目

* interface [IGeometryCollection](../)
* namespace [Aspose.Gis.Geometries](../../igeometrycollection/)
* assembly [Aspose.GIS](../../../)


