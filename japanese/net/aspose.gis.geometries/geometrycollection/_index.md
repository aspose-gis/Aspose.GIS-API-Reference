---
title: "クラス GeometryCollection"
second_title: "Aspose.GIS for .NET API リファレンス"
description: "Aspose.Gis.Geometries.GeometryCollection クラス。GeometryCollection は、1 つ以上のジオメトリのコレクションである Geometry です"
type: docs
weight: 2710
url: /ja/net/aspose.gis.geometries/geometrycollection/
---
## GeometryCollection class

`GeometryCollection` は、1 つ以上のジオメトリのコレクションである [`Geometry`](../geometry/) です。

```csharp
public class GeometryCollection : Geometry, IGeometryCollection
```

## コンストラクタ

| 名前 | 説明 |
| --- | --- |
| [GeometryCollection](geometrycollection/)() | `GeometryCollection` クラスの新しいインスタンスを初期化します。 |

## プロパティ

| 名前 | 説明 |
| --- | --- |
| [CoordinateDimension](../../aspose.gis.geometries/geometry/coordinatedimension/) { get; } | この [`Geometry`](../geometry/) の座標次元数を取得します。 |
| [Count](../../aspose.gis.geometries/geometrycollection/count/) { get; } | このコレクション内のジオメトリ数を取得します。 |
| override [Dimension](../../aspose.gis.geometries/geometrycollection/dimension/) { get; } | この [`Geometry`](../geometry/) の位相次元を取得します。コレクションが空の場合、Point が返されます。 |
| override [GeometryType](../../aspose.gis.geometries/geometrycollection/geometrytype/) { get; } | ジオメトリのタイプを取得します。 |
| override [HasCurveGeometry](../../aspose.gis.geometries/geometrycollection/hascurvegeometry/) { get; } | このジオメトリが曲線（線形でない）ジオメトリであるか、含んでいるかを示す値を取得します。 |
| override [HasM](../../aspose.gis.geometries/geometrycollection/hasm/) { get; set; } | このインスタンスが M 座標を持つかどうかを示す値を取得します。 |
| override [HasZ](../../aspose.gis.geometries/geometrycollection/hasz/) { get; set; } | このインスタンスが Z 座標を持つかどうかを示す値を取得します。 |
| override [IsEmpty](../../aspose.gis.geometries/geometrycollection/isempty/) { get; } | このインスタンスが空かどうかを示す値を取得します。 |
| [IsSimple](../../aspose.gis.geometries/geometry/issimple/) { get; } | このインスタンスが SFA の観点から単純かどうかを示す値を取得します。 |
| [IsValid](../../aspose.gis.geometries/geometry/isvalid/) { get; } | このインスタンスが有効かどうかを示す値を取得します。 |
| [Item](../../aspose.gis.geometries/geometrycollection/item/) { get; } | 指定されたインデックスの [`IGeometry`](../igeometry/) を取得します。 |
| override [SpatialReferenceSystem](../../aspose.gis.geometries/geometrycollection/spatialreferencesystem/) { get; set; } | このインスタンスの SpatialReferenceSystem を取得します。このプロパティは `null` にでき、SpatialReferenceSystem が不明な場合です。新しい SpatialReferenceSystem を割り当てても座標変換は行われず、参照のみが変更されます。 |

## メソッド

| 名前 | 説明 |
| --- | --- |
| [Add](../../aspose.gis.geometries/geometrycollection/add/)(IGeometry) | 指定されたジオメトリをコレクションに追加します。 |
| [AddRange](../../aspose.gis.geometries/geometrycollection/addrange/)(IEnumerable&lt;IGeometry&gt;) | 指定されたジオメトリ群をコレクションに追加します。 |
| [AsBinary](../../aspose.gis.geometries/geometry/asbinary/)() | このジオメトリを Well-Known Binary 表現に変換します。 |
| [AsBinary](../../aspose.gis.geometries/geometry/asbinary/)(WkbVariant) | このジオメトリを Well-Known Binary 表現に変換します。 |
| [AsImage](../../aspose.gis.geometries/geometry/asimage/)(Measurement, Measurement, Renderer, VectorSymbolizer) | このジオメトリを画像表現にエクスポートします。 |
| [AsImage](../../aspose.gis.geometries/geometry/asimage/)(AbstractPath, Measurement, Measurement, Renderer, VectorSymbolizer) | このジオメトリを画像表現にエクスポートします。 |
| [AsImage](../../aspose.gis.geometries/geometry/asimage/)(string, Measurement, Measurement, Renderer, VectorSymbolizer) | このジオメトリを画像表現にエクスポートします。 |
| [AsText](../../aspose.gis.geometries/geometry/astext/)() | このジオメトリを Well-Known Text 表現に変換します。 |
| [AsText](../../aspose.gis.geometries/geometry/astext/)(WktVariant) | このジオメトリを Well-Known Text 表現に変換します。 |
| [AsText](../../aspose.gis.geometries/geometry/astext/)(WktVariant, NumericFormat) | このジオメトリを Well-Known Text 表現に変換します。 |
| override [Clone](../../aspose.gis.geometries/geometrycollection/clone/)() | このインスタンスをクローンします。 |
| [CoveredBy](../../aspose.gis.geometries/geometry/coveredby/)(IGeometry) | このジオメトリが指定されたジオメトリに覆われているかどうかを判定します。 |
| [Covers](../../aspose.gis.geometries/geometry/covers/)(IGeometry) | このジオメトリが指定されたジオメトリを覆っているかどうかを判定します。 |
| [Crosses](../../aspose.gis.geometries/geometry/crosses/)(IGeometry) | このジオメトリと指定されたジオメトリが交差しているかどうかを判定します。 |
| [Difference](../../aspose.gis.geometries/geometry/difference/)(IGeometry) | 指定されたジオメトリをこのジオメトリから減算します。 |
| [Disjoint](../../aspose.gis.geometries/geometry/disjoint/)(IGeometry) | このジオメトリが指定されたジオメトリと離散しているかどうかを判定します。 |
| [Equals](../../aspose.gis.geometries/geometrycollection/equals/#equals)(IGeometryCollection) | 現在のオブジェクトが同じ型の別のオブジェクトと等しいかどうかを示します。 |
| override [Equals](../../aspose.gis.geometries/geometrycollection/equals/#equals_1)(object) | 指定されたオブジェクトが現在のオブジェクトと等しいかどうかを判定します。 |
| [GetArea](../../aspose.gis.geometries/geometry/getarea/)() | このジオメトリの面積を計算します。 |
| [GetBuffer](../../aspose.gis.geometries/geometry/getbuffer/)(double, int) | このジオメトリの周囲にバッファ領域を計算します。 |
| [GetCentroid](../../aspose.gis.geometries/geometry/getcentroid/)() | このジオメトリの重心を計算します。 |
| [GetConvexHull](../../aspose.gis.geometries/geometry/getconvexhull/)() | このジオメトリの凸包を計算します。 |
| [GetDistanceTo](../../aspose.gis.geometries/geometry/getdistanceto/)(IGeometry) | このジオメトリと指定されたジオメトリ間の最小距離を計算します。 |
| [GetEnumerator](../../aspose.gis.geometries/geometrycollection/getenumerator/)() | コレクションを反復処理する列挙子を返します。 |
| [GetExtent](../../aspose.gis.geometries/geometry/getextent/)() | このジオメトリのバウンディング範囲を計算し、返します。 |
| override [GetHashCode](../../aspose.gis.geometries/geometrycollection/gethashcode/)() | デフォルトのハッシュ関数として機能します。 |
| [GetLength](../../aspose.gis.geometries/geometry/getlength/)() | このジオメトリの長さを計算します。 |
| [GetPointOnSurface](../../aspose.gis.geometries/geometrycollection/getpointonsurface/)() | このコレクション内のいずれかのサーフェス上に必ず存在する点を見つけます。 |
| [Intersection](../../aspose.gis.geometries/geometry/intersection/)(IGeometry) | このジオメトリと指定されたジオメトリの交差を作成します。 |
| [Intersects](../../aspose.gis.geometries/geometry/intersects/)(Extent) | このジオメトリが指定された範囲と交差するかどうかを判定します。 |
| [Intersects](../../aspose.gis.geometries/geometry/intersects/)(IGeometry) | このジオメトリと指定されたジオメトリが交差するかどうかを判定します。 |
| [Overlaps](../../aspose.gis.geometries/geometry/overlaps/)(IGeometry) | このジオメトリが指定されたジオメトリと重なるかどうかを判定します。 |
| [Relate](../../aspose.gis.geometries/geometry/relate/)(IGeometry, string) | このジオメトリと指定されたジオメトリの DE-9IM 交差行列が提供されたパターンと一致するかどうかを判定します。 |
| [RemoveAt](../../aspose.gis.geometries/geometrycollection/removeat/)(int) | 指定されたジオメトリをコレクションから削除します。 |
| [ReplacePolygonsByLines](../../aspose.gis.geometries/geometrycollection/replacepolygonsbylines/#replacepolygonsbylines_1)() | このジオメトリの線として表現されたポリゴンを取得します。（2 つのメソッド） |
| [RoundM](../../aspose.gis.geometries/geometry/roundm/)(int) | M 座標を指定された小数桁数に丸めます。 |
| [RoundXY](../../aspose.gis.geometries/geometry/roundxy/)(int) | X および Y 座標を指定された小数桁数に丸めます。 |
| [RoundZ](../../aspose.gis.geometries/geometry/roundz/)(int) | Z 座標を指定された小数桁数に丸めます。 |
| override [SetEmpty](../../aspose.gis.geometries/geometrycollection/setempty/)() | この [`Geometry`](../geometry/) を空にします。 |
| [SpatiallyContains](../../aspose.gis.geometries/geometry/spatiallycontains/)(IGeometry) | このジオメトリが指定されたジオメトリを空間的に含むかどうかを判定します。 |
| [SpatiallyEquals](../../aspose.gis.geometries/geometry/spatiallyequals/)(IGeometry) | このジオメトリが指定されたジオメトリと空間的に等しいかどうかを判定します。 |
| [SymDifference](../../aspose.gis.geometries/geometry/symdifference/)(IGeometry) | このジオメトリと指定されたジオメトリの対称差を作成します。 |
| [ToEditable](../../aspose.gis.geometries/geometrycollection/toeditable/#toeditable_1)() | このジオメトリの編集可能なコピーを取得します。（2 つのメソッド） |
| [ToEditable&lt;T&gt;](../../aspose.gis.geometries/geometry/toeditable/)() | このジオメトリの編集可能なコピーを取得します。 |
| [ToLinearGeometry](../../aspose.gis.geometries/geometrycollection/tolineargeometry/#tolineargeometry_2)() | デフォルトの `tolerance` を使用してこのジオメトリの近似または同等の非曲線バージョンを取得します。（2 つのメソッド） |
| [ToLinearGeometry](../../aspose.gis.geometries/geometrycollection/tolineargeometry/#tolineargeometry_3)(double) | 指定された `tolerance` を使用してこのジオメトリの近似または同等の非曲線バージョンを取得します。（2 つのメソッド） |
| override [ToString](../../aspose.gis.geometries/geometry/tostring/)() | 現在のオブジェクトを表す文字列を返します。 |
| [ToSvg](../../aspose.gis.geometries/geometry/tosvg/)(Extent) | このジオメトリを Svg 表現に変換します。 |
| [Touches](../../aspose.gis.geometries/geometry/touches/)(IGeometry) | このジオメトリと指定されたジオメトリが接触するかどうかを判定します。 |
| [Union](../../aspose.gis.geometries/geometry/union/)(IGeometry) | このジオメトリと指定されたジオメトリを結合します。 |
| [Within](../../aspose.gis.geometries/geometry/within/)(Extent) | このジオメトリが指定された範囲内にあるかどうかを判定します。 |
| [Within](../../aspose.gis.geometries/geometry/within/)(IGeometry) | このジオメトリが指定されたジオメトリ内にあるかどうかを判定します。 |
| [operator ==](../../aspose.gis.geometries/geometrycollection/op_equality/) | 演算子 == を実装します。 |
| [operator !=](../../aspose.gis.geometries/geometrycollection/op_inequality/) | 演算子 != を実装します。 |

### 関連項目

* class [Geometry](../geometry/)
* interface [IGeometryCollection](../igeometrycollection/)
* namespace [Aspose.Gis.Geometries](../../aspose.gis.geometries/)
* assembly [Aspose.GIS](../../)


