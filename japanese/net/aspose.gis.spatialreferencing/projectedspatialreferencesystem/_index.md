---
title: "クラス ProjectedSpatialReferenceSystem"
second_title: "Aspose.GIS for .NET API リファレンス"
description: "Aspose.Gis.SpatialReferencing.ProjectedSpatialReferenceSystem クラス。投影 SRS は地理的 SRS に投影を適用した結果です。投影 SRS は 2 次元または 3 次元になる可能性があります。投影 SRS が 3 次元の場合、それは実際には 2 次元投影 SRS と 1 次元垂直 SRS からなる複合 SRS です"
type: docs
weight: 4670
url: /ja/net/aspose.gis.spatialreferencing/projectedspatialreferencesystem/
---
## ProjectedSpatialReferenceSystem class

投影 SRS は、地理的 SRS に投影を適用した結果です。投影 SRS は 2 次元または 3 次元にできます。投影 SRS が 3 次元の場合、実際には 2 次元の投影 SRS と 1 次元の垂直 SRS からなる複合 SRS です。

```csharp
public abstract class ProjectedSpatialReferenceSystem : SpatialReferenceSystem
```

## プロパティ

| 名前 | 説明 |
| --- | --- |
| abstract [AngularUnit](../../aspose.gis.spatialreferencing/projectedspatialreferencesystem/angularunit/) { get; } | この SRS で角度値に使用される単位および [`Projection`](./projection/) の角度パラメータに使用される単位です。[`Base`](./base/) の角度単位と一致します |
| virtual [AsCompound](../../aspose.gis.spatialreferencing/spatialreferencesystem/ascompound/) { get; } | この SRS を [`CompoundSpatialReferenceSystem`](../compoundspatialreferencesystem/) に変換して返します。変換が可能かどうかは [`IsCompound`](../spatialreferencesystem/iscompound/) を使用して確認してください。 |
| virtual [AsGeocentric](../../aspose.gis.spatialreferencing/spatialreferencesystem/asgeocentric/) { get; } | この SRS を [`GeocentricSpatialReferenceSystem`](../geocentricspatialreferencesystem/) に変換して返します。変換が可能かどうかは [`Type`](../spatialreferencesystem/type/) を使用して確認してください。 |
| virtual [AsGeographic](../../aspose.gis.spatialreferencing/spatialreferencesystem/asgeographic/) { get; } | この SRS を [`GeographicSpatialReferenceSystem`](../geographicspatialreferencesystem/) に変換して返します。変換が可能かどうかは [`Type`](../spatialreferencesystem/type/) を使用して確認してください。 |
| virtual [AsLocal](../../aspose.gis.spatialreferencing/spatialreferencesystem/aslocal/) { get; } | この SRS を [`LocalSpatialReferenceSystem`](../localspatialreferencesystem/) に変換して返します。変換が可能かどうかは [`Type`](../spatialreferencesystem/type/) を使用して確認してください。 |
| [AsProjected](../../aspose.gis.spatialreferencing/projectedspatialreferencesystem/asprojected/) { get; } | このオブジェクトを返します。 |
| virtual [AsVertical](../../aspose.gis.spatialreferencing/spatialreferencesystem/asvertical/) { get; } | この SRS を [`VerticalSpatialReferenceSystem`](../verticalspatialreferencesystem/) に変換したものを返します。変換が可能かどうかは [`Type`](../spatialreferencesystem/type/) を使用して確認してください。 |
| abstract [AxisesOrder](../../aspose.gis.spatialreferencing/projectedspatialreferencesystem/axisesorder/) { get; } | この SRS の軸の順序です。この SRS が無効で軸の方向が誤っている場合、Invalid が返されます。 |
| abstract [Base](../../aspose.gis.spatialreferencing/projectedspatialreferencesystem/base/) { get; } | この SRS を取得するために [`Projection`](./projection/) が適用された地理的 SRS。 |
| abstract [DimensionsCount](../../aspose.gis.spatialreferencing/projectedspatialreferencesystem/dimensionscount/) { get; } | この SRS の次元数を返します。投影 SRS の場合、次のいずれかです：2 次元 - 単一の投影 SRS の場合。3 次元 - 単一の 2 次元投影 SRS と垂直 SRS から構成され、3 番目の次元を追加する複合 SRS の場合。 |
| [EpsgCode](../../aspose.gis.spatialreferencing/identifiableobject/epsgcode/) { get; } | このオブジェクトの識別子が EPSG 識別子の場合はそのコードを返します。それ以外の場合は -1 を返します。 |
| abstract [GeographicDatum](../../aspose.gis.spatialreferencing/spatialreferencesystem/geographicdatum/) { get; } | この SRS の地理データムを返します。 |
| [HasGeographicDatum](../../aspose.gis.spatialreferencing/projectedspatialreferencesystem/hasgeographicdatum/) { get; } | 投影 SRS は常にプライム子午線を持つため、true を返します。 |
| [HasPrimeMeridian](../../aspose.gis.spatialreferencing/projectedspatialreferencesystem/hasprimemeridian/) { get; } | 投影 SRS は常にプライム子午線を持つため、true を返します。 |
| [Identifier](../../aspose.gis.spatialreferencing/identifiableobject/identifier/) { get; } | この識別可能オブジェクトの識別子。 |
| virtual [IsCompound](../../aspose.gis.spatialreferencing/spatialreferencesystem/iscompound/) { get; } | この SRS が複合（2 つの SRS の合成）かどうかを返します。複合 SRS で有効とみなされる組み合わせは次のとおりです：Geographic SRS + Vertical SRS の場合、複合 SRS のタイプは Geographic になります。Projected SRS + Vertical SRS の場合、複合 SRS のタイプは Projected になります。組み合わせが異なる場合、複合 SRS のタイプは Unknown になります。 |
| [IsSingle](../../aspose.gis.spatialreferencing/spatialreferencesystem/issingle/) { get; } | この SRS が単一（2 つの SRS の合成でない）かどうかを返します。 |
| [IsValid](../../aspose.gis.spatialreferencing/spatialreferencesystem/isvalid/) { get; } | [`Validate`](../spatialreferencesystem/validate/) と同じですが、エラーメッセージは返しません。 |
| abstract [LinearUnit](../../aspose.gis.spatialreferencing/projectedspatialreferencesystem/linearunit/) { get; } | この SRS で線形寸法に使用される単位および [`Projection`](./projection/) の線形パラメータに使用される単位です。 |
| [Name](../../aspose.gis.spatialreferencing/identifiableobject/name/) { get; } | このオブジェクトの名前。 |
| abstract [PrimeMeridian](../../aspose.gis.spatialreferencing/spatialreferencesystem/primemeridian/) { get; } | この SRS のプライム子午線を返します。 |
| abstract [Projection](../../aspose.gis.spatialreferencing/projectedspatialreferencesystem/projection/) { get; } | この SRS を取得するために [`Base`](./base/) に適用された投影です。 |
| [Type](../../aspose.gis.spatialreferencing/projectedspatialreferencesystem/type/) { get; } | Projected を返します。 |

## メソッド

| 名前 | 説明 |
| --- | --- |
| [CreateTransformationTo](../../aspose.gis.spatialreferencing/spatialreferencesystem/createtransformationto/)(SpatialReferenceSystem) | この `SpatialReferenceSystem` から別の `SpatialReferenceSystem` への変換を作成します。 |
| [ExportToWkt](../../aspose.gis.spatialreferencing/spatialreferencesystem/exporttowkt/)() | この SRS の表現を WKT 文字列として返します。結果の WKT 文字列は OGC 01-009 仕様に合致し、通常は "WKT1" と呼ばれます。 |
| abstract [GetAxis](../../aspose.gis.spatialreferencing/spatialreferencesystem/getaxis/)(int) | 次元を記述する [`Axis`](../axis/) を取得します。 |
| abstract [GetUnit](../../aspose.gis.spatialreferencing/spatialreferencesystem/getunit/)(int) | 次元の [`Unit`](../unit/) を取得します。 |
| virtual [IsEquivalent](../../aspose.gis.spatialreferencing/spatialreferencesystem/isequivalent/)(SpatialReferenceSystem) | この SRS が他の SRS と等価かどうかを検出します。 |
| override [ToString](../../aspose.gis.spatialreferencing/identifiableobject/tostring/)() | 現在のオブジェクトを表す文字列を返します。 |
| [TryCreateTransformationTo](../../aspose.gis.spatialreferencing/spatialreferencesystem/trycreatetransformationto/)(SpatialReferenceSystem, out SpatialReferenceSystemTransformation) | この `SpatialReferenceSystem` から別の `SpatialReferenceSystem` への変換を作成します。 |
| abstract [Validate](../../aspose.gis.spatialreferencing/spatialreferencesystem/validate/)(out string) | この SRS が有効かどうかを判定します。 |

### 関連項目

* class [SpatialReferenceSystem](../spatialreferencesystem/)
* namespace [Aspose.Gis.SpatialReferencing](../../aspose.gis.spatialreferencing/)
* assembly [Aspose.GIS](../../)


