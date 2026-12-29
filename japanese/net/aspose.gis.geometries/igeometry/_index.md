---
title: "インターフェイス IGeometry"
second_title: "Aspose.GIS for .NET API リファレンス"
description: "Aspose.Gis.Geometries.IGeometry インターフェイス。ジオメトリ階層のインターフェイス ルートクラスです。"
type: docs
weight: 2780
url: /ja/net/aspose.gis.geometries/igeometry/
---
## IGeometry interface

ジオメトリ階層のインターフェイスルートクラスです。

```csharp
public interface IGeometry
```

## プロパティ

| 名前 | 説明 |
| --- | --- |
| [Dimension](../../aspose.gis.geometries/igeometry/dimension/) { get; } | この `IGeometry` の位相次元を取得します。次元が不明な場合（例: 空の GEOMETRYCOLLECTION の場合）は Point が返されます。 |
| [GeometryType](../../aspose.gis.geometries/igeometry/geometrytype/) { get; } | ジオメトリのタイプを取得します。 |
| [HasCurveGeometry](../../aspose.gis.geometries/igeometry/hascurvegeometry/) { get; } | このジオメトリが曲線（線形でない）ジオメトリであるか、含んでいるかを示す値を取得します。 |
| [HasM](../../aspose.gis.geometries/igeometry/hasm/) { get; } | このインスタンスが M 座標を持つかどうかを示す値を取得します。 |
| [HasZ](../../aspose.gis.geometries/igeometry/hasz/) { get; } | このインスタンスが Z 座標を持つかどうかを示す値を取得します。 |
| [IsEmpty](../../aspose.gis.geometries/igeometry/isempty/) { get; } | このインスタンスが空かどうかを示す値を取得します（空の点集合を表します）。 |
| [IsSimple](../../aspose.gis.geometries/igeometry/issimple/) { get; } | このインスタンスが SFA の観点から単純かどうかを示す値を取得します。 |
| [IsValid](../../aspose.gis.geometries/igeometry/isvalid/) { get; } | このインスタンスが有効かどうかを示す値を取得します。 |
| [SpatialReferenceSystem](../../aspose.gis.geometries/igeometry/spatialreferencesystem/) { get; } | このインスタンスの SpatialReferenceSystem を取得します。このプロパティは、SpatialReferenceSystem が不明な場合 `null` になる可能性があります。 |

## メソッド

| 名前 | 説明 |
| --- | --- |
| [AsBinary](../../aspose.gis.geometries/igeometry/asbinary/#asbinary)() | このジオメトリを Well-Known Binary 表現に変換します。 |
| [AsBinary](../../aspose.gis.geometries/igeometry/asbinary/#asbinary_1)(WkbVariant) | このジオメトリを Well-Known Binary 表現に変換します。 |
| [AsImage](../../aspose.gis.geometries/igeometry/asimage/#asimage)(Measurement, Measurement, Renderer, VectorSymbolizer) | このジオメトリを画像表現にエクスポートします。 |
| [AsImage](../../aspose.gis.geometries/igeometry/asimage/#asimage_1)(AbstractPath, Measurement, Measurement, Renderer, VectorSymbolizer) | このジオメトリを画像表現にエクスポートします。 |
| [AsImage](../../aspose.gis.geometries/igeometry/asimage/#asimage_2)(string, Measurement, Measurement, Renderer, VectorSymbolizer) | このジオメトリを画像表現にエクスポートします。 |
| [AsText](../../aspose.gis.geometries/igeometry/astext/#astext)() | このジオメトリを Well-Known Text 表現に変換します。 |
| [AsText](../../aspose.gis.geometries/igeometry/astext/#astext_1)(WktVariant) | このジオメトリを Well-Known Text 表現に変換します。 |
| [AsText](../../aspose.gis.geometries/igeometry/astext/#astext_2)(WktVariant, NumericFormat) | このジオメトリを Well-Known Text 表現に変換します。 |
| [Clone](../../aspose.gis.geometries/igeometry/clone/)() | このインスタンスをクローンします。 |
| [CoveredBy](../../aspose.gis.geometries/igeometry/coveredby/)(IGeometry) | このジオメトリが指定されたジオメトリに覆われているかどうかを判定します。 |
| [Covers](../../aspose.gis.geometries/igeometry/covers/)(IGeometry) | このジオメトリが指定されたジオメトリを覆っているかどうかを判定します。 |
| [Crosses](../../aspose.gis.geometries/igeometry/crosses/)(IGeometry) | このジオメトリと指定されたジオメトリが交差しているかどうかを判定します。 |
| [Difference](../../aspose.gis.geometries/igeometry/difference/)(IGeometry) | 指定されたジオメトリをこのジオメトリから減算します。 |
| [Disjoint](../../aspose.gis.geometries/igeometry/disjoint/)(IGeometry) | このジオメトリが指定されたジオメトリと離散しているかどうかを判定します。 |
| [GetArea](../../aspose.gis.geometries/igeometry/getarea/)() | このジオメトリの面積を計算します。 |
| [GetBuffer](../../aspose.gis.geometries/igeometry/getbuffer/)(double, int) | このジオメトリの周囲にバッファ領域を計算します。 |
| [GetCentroid](../../aspose.gis.geometries/igeometry/getcentroid/)() | このジオメトリの重心を計算します。 |
| [GetConvexHull](../../aspose.gis.geometries/igeometry/getconvexhull/)() | このジオメトリの凸包を計算します。 |
| [GetDistanceTo](../../aspose.gis.geometries/igeometry/getdistanceto/)(IGeometry) | このジオメトリと指定されたジオメトリ間の最小距離を計算します。 |
| [GetExtent](../../aspose.gis.geometries/igeometry/getextent/)() | このジオメトリのバウンディング範囲を計算し、返します。 |
| [GetLength](../../aspose.gis.geometries/igeometry/getlength/)() | このジオメトリの長さを計算します。 |
| [Intersection](../../aspose.gis.geometries/igeometry/intersection/)(IGeometry) | このジオメトリと指定されたジオメトリの交差を作成します。 |
| [Intersects](../../aspose.gis.geometries/igeometry/intersects/#intersects)(Extent) | このジオメトリが指定された範囲と交差するかどうかを判定します。 |
| [Intersects](../../aspose.gis.geometries/igeometry/intersects/#intersects_1)(IGeometry) | このジオメトリと指定されたジオメトリが交差するかどうかを判定します。 |
| [Overlaps](../../aspose.gis.geometries/igeometry/overlaps/)(IGeometry) | このジオメトリが指定されたジオメトリと重なるかどうかを判定します。 |
| [Relate](../../aspose.gis.geometries/igeometry/relate/)(IGeometry, string) | このジオメトリと指定されたジオメトリの DE-9IM 交差行列が提供されたパターンと一致するかどうかを判定します。 |
| [ReplacePolygonsByLines](../../aspose.gis.geometries/igeometry/replacepolygonsbylines/)() | このジオメトリの線として表現されたポリゴンを取得します。 |
| [SpatiallyContains](../../aspose.gis.geometries/igeometry/spatiallycontains/)(IGeometry) | このジオメトリが指定されたジオメトリを空間的に含むかどうかを判定します。 |
| [SpatiallyEquals](../../aspose.gis.geometries/igeometry/spatiallyequals/)(IGeometry) | このジオメトリが指定されたジオメトリと空間的に等しいかどうかを判定します。 |
| [SymDifference](../../aspose.gis.geometries/igeometry/symdifference/)(IGeometry) | このジオメトリと指定されたジオメトリの対称差を作成します。 |
| [ToEditable](../../aspose.gis.geometries/igeometry/toeditable/#toeditable)() | このジオメトリの編集可能なコピーを取得します。 |
| [ToEditable&lt;T&gt;](../../aspose.gis.geometries/igeometry/toeditable/#toeditable_1)() | このジオメトリの編集可能なコピーを取得します。 |
| [ToLinearGeometry](../../aspose.gis.geometries/igeometry/tolineargeometry/#tolineargeometry)() | デフォルトの `tolerance` を使用して、このジオメトリの近似または等価な非曲線バージョンを取得します。 |
| [ToLinearGeometry](../../aspose.gis.geometries/igeometry/tolineargeometry/#tolineargeometry_1)(double) | 指定された `tolerance` を使用して、このジオメトリの近似または等価な非曲線バージョンを取得します。 |
| [Touches](../../aspose.gis.geometries/igeometry/touches/)(IGeometry) | このジオメトリと指定されたジオメトリが接触するかどうかを判定します。 |
| [Union](../../aspose.gis.geometries/igeometry/union/)(IGeometry) | このジオメトリと指定されたジオメトリを結合します。 |
| [Within](../../aspose.gis.geometries/igeometry/within/#within)(Extent) | このジオメトリが指定された範囲内にあるかどうかを判定します。 |
| [Within](../../aspose.gis.geometries/igeometry/within/#within_1)(IGeometry) | このジオメトリが指定されたジオメトリ内にあるかどうかを判定します。 |

### 関連項目

* namespace [Aspose.Gis.Geometries](../../aspose.gis.geometries/)
* assembly [Aspose.GIS](../../)


