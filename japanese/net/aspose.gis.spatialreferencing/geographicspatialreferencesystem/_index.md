---
title: "クラス GeographicSpatialReferenceSystem"
second_title: "Aspose.GIS for .NET API リファレンス"
description: "Aspose.Gis.SpatialReferencing.GeographicSpatialReferenceSystem クラス。地理座標系は経度と緯度に基づく座標系です。地理座標系は2次元または3次元にすることができます。地理座標系が3次元の場合、実際には2次元の座標系と垂直座標系からなる複合座標系です"
type: docs
weight: 4580
url: /ja/net/aspose.gis.spatialreferencing/geographicspatialreferencesystem/
---
## GeographicSpatialReferenceSystem class

地理的 SRS は経度と緯度に基づく SRS です。地理的 SRS は 2 次元または 3 次元にできます。地理的 SRS が 3 次元の場合、実際には 2 次元の SRS と垂直 SRS からなる複合 SRS です。

```csharp
public abstract class GeographicSpatialReferenceSystem : SpatialReferenceSystem
```

## プロパティ

| 名前 | 説明 |
| --- | --- |
| abstract [AngularUnit](../../aspose.gis.spatialreferencing/geographicspatialreferencesystem/angularunit/) { get; } | この座標系で角度の次元に使用される単位。 |
| virtual [AsCompound](../../aspose.gis.spatialreferencing/spatialreferencesystem/ascompound/) { get; } | この SRS を [`CompoundSpatialReferenceSystem`](../compoundspatialreferencesystem/) に変換して返します。変換が可能かどうかは [`IsCompound`](../spatialreferencesystem/iscompound/) を使用して確認してください。 |
| virtual [AsGeocentric](../../aspose.gis.spatialreferencing/spatialreferencesystem/asgeocentric/) { get; } | この SRS を [`GeocentricSpatialReferenceSystem`](../geocentricspatialreferencesystem/) に変換して返します。変換が可能かどうかは [`Type`](../spatialreferencesystem/type/) を使用して確認してください。 |
| [AsGeographic](../../aspose.gis.spatialreferencing/geographicspatialreferencesystem/asgeographic/) { get; } | このインスタンスを返します。 |
| virtual [AsLocal](../../aspose.gis.spatialreferencing/spatialreferencesystem/aslocal/) { get; } | この SRS を [`LocalSpatialReferenceSystem`](../localspatialreferencesystem/) に変換して返します。変換が可能かどうかは [`Type`](../spatialreferencesystem/type/) を使用して確認してください。 |
| virtual [AsProjected](../../aspose.gis.spatialreferencing/spatialreferencesystem/asprojected/) { get; } | この SRS を [`ProjectedSpatialReferenceSystem`](../projectedspatialreferencesystem/) に変換して返します。変換が可能かどうかは [`Type`](../spatialreferencesystem/type/) を使用して確認してください。 |
| virtual [AsVertical](../../aspose.gis.spatialreferencing/spatialreferencesystem/asvertical/) { get; } | この SRS を [`VerticalSpatialReferenceSystem`](../verticalspatialreferencesystem/) に変換したものを返します。変換が可能かどうかは [`Type`](../spatialreferencesystem/type/) を使用して確認してください。 |
| abstract [AxisesOrder](../../aspose.gis.spatialreferencing/geographicspatialreferencesystem/axisesorder/) { get; } | この SRS の軸の順序です。この SRS が無効で軸の方向が誤っている場合、Invalid が返されます。 |
| abstract [DimensionsCount](../../aspose.gis.spatialreferencing/geographicspatialreferencesystem/dimensionscount/) { get; } | この座標系の次元数を返します。地理座標系の場合、次のようになります：2 - 単一の地理座標系の場合。3 - 複合座標系の場合で、単一の2次元地理座標系と垂直座標系から構成され、3次元目が追加されます。 |
| [EpsgCode](../../aspose.gis.spatialreferencing/identifiableobject/epsgcode/) { get; } | このオブジェクトの識別子が EPSG 識別子の場合はそのコードを返します。それ以外の場合は -1 を返します。 |
| abstract [GeographicDatum](../../aspose.gis.spatialreferencing/spatialreferencesystem/geographicdatum/) { get; } | この SRS の地理データムを返します。 |
| [HasGeographicDatum](../../aspose.gis.spatialreferencing/geographicspatialreferencesystem/hasgeographicdatum/) { get; } | 地理座標系は常に本初子午線を持つため、`true` を返します。 |
| [HasPrimeMeridian](../../aspose.gis.spatialreferencing/geographicspatialreferencesystem/hasprimemeridian/) { get; } | 地理座標系は常に本初子午線を持つため、`true` を返します。 |
| [Identifier](../../aspose.gis.spatialreferencing/identifiableobject/identifier/) { get; } | この識別可能オブジェクトの識別子。 |
| virtual [IsCompound](../../aspose.gis.spatialreferencing/spatialreferencesystem/iscompound/) { get; } | この SRS が複合（2 つの SRS の合成）かどうかを返します。複合 SRS で有効とみなされる組み合わせは次のとおりです：Geographic SRS + Vertical SRS の場合、複合 SRS のタイプは Geographic になります。Projected SRS + Vertical SRS の場合、複合 SRS のタイプは Projected になります。組み合わせが異なる場合、複合 SRS のタイプは Unknown になります。 |
| [IsSingle](../../aspose.gis.spatialreferencing/spatialreferencesystem/issingle/) { get; } | この SRS が単一（2 つの SRS の合成でない）かどうかを返します。 |
| [IsValid](../../aspose.gis.spatialreferencing/spatialreferencesystem/isvalid/) { get; } | [`Validate`](../spatialreferencesystem/validate/) と同じですが、エラーメッセージは返しません。 |
| [Name](../../aspose.gis.spatialreferencing/identifiableobject/name/) { get; } | このオブジェクトの名前。 |
| abstract [PrimeMeridian](../../aspose.gis.spatialreferencing/spatialreferencesystem/primemeridian/) { get; } | この SRS のプライム子午線を返します。 |
| [Type](../../aspose.gis.spatialreferencing/geographicspatialreferencesystem/type/) { get; } | Geographic を返します。 |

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


