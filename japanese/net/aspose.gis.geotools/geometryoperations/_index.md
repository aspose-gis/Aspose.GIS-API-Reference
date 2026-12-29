---
title: "クラス GeometryOperations"
second_title: "Aspose.GIS for .NET API リファレンス"
description: "Aspose.Gis.GeoTools.GeometryOperations クラス。ジオメトリ操作クラスは、ジオメトリ向けの追加のジオプロセシングアルゴリズムを提供します"
type: docs
weight: 2490
url: /ja/net/aspose.gis.geotools/geometryoperations/
---
## GeometryOperations class

ジオメトリ操作クラスは、ジオメトリ向けの追加のジオプロセシングアルゴリズムを提供します。

```csharp
public static class GeometryOperations
```

## メソッド

| 名前 | 説明 |
| --- | --- |
| static [BuildCenterline](../../aspose.gis.geotools/geometryoperations/buildcenterline/#buildcenterline_1)(IEnumerable&lt;Point&gt;) | ポイント（サイト）のコレクションのセンタライン図を作成する |
| static [BuildCenterline](../../aspose.gis.geotools/geometryoperations/buildcenterline/#buildcenterline)(Polygon) | ポリゴンのセンタライン図を作成する |
| static [CloseLinearRing](../../aspose.gis.geotools/geometryoperations/closelinearring/)(IGeometry) | 必要に応じてリング内のジオメトリセグメントを閉じます。 |
| static [CreateMidpoints](../../aspose.gis.geotools/geometryoperations/createmidpoints/)(IGeometry) | 各セグメントの中間に新しい点を追加して中点を作成します。 |
| static [DeleteNearPoints](../../aspose.gis.geotools/geometryoperations/deletenearpoints/)(IGeometry, NearPointsCleanerOptions) | 互いに近すぎるポイントを削除します。 |
| static [ExtractGeometryCollection](../../aspose.gis.geotools/geometryoperations/extractgeometrycollection/)(VectorLayer) | レイヤーからジオメトリコレクションを抽出する |
| static [GetCenterlineLength](../../aspose.gis.geotools/geometryoperations/getcenterlinelength/#getcenterlinelength_1)(IEnumerable&lt;Point&gt;) | センタラインの長さを取得する |
| static [GetCenterlineLength](../../aspose.gis.geotools/geometryoperations/getcenterlinelength/#getcenterlinelength)(Polygon) | センタラインの長さを取得する |
| static [MakeVoronoiGraph](../../aspose.gis.geotools/geometryoperations/makevoronoigraph/)(IEnumerable&lt;IPoint&gt;) | ポイント（サイト）のコレクションの \"Voronoi\" 図を作成する |
| static [OrderGeometryCollection](../../aspose.gis.geotools/geometryoperations/ordergeometrycollection/)(IGeometry) | ジオメトリコレクションをタイプ別に並べ替えて、4つのコレクション（ポイント、ライン、ポリゴン、その他のタイプ）に分割する |
| static [SimplifySegments](../../aspose.gis.geotools/geometryoperations/simplifysegments/)(IGeometry, SimplifySegmentsOptions) | 同じセグメント上にあるポイントを削除する。 |

## 備考

[`Geometry`](../../aspose.gis.geometries/geometry/) のメソッドで見つけられるその他のアルゴリズム

### 関連項目

* namespace [Aspose.Gis.GeoTools](../../aspose.gis.geotools/)
* assembly [Aspose.GIS](../../)


