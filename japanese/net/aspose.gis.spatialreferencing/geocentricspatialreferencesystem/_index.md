---
title: "クラス GeocentricSpatialReferenceSystem"
second_title: "Aspose.GIS for .NET API リファレンス"
description: "Aspose.Gis.SpatialReferencing.GeocentricSpatialReferenceSystem クラス。ジオセントリック SRS は、地球中心を原点とする 3 次元直交座標系 SRS です。"
type: docs
weight: 4540
url: /ja/net/aspose.gis.spatialreferencing/geocentricspatialreferencesystem/
---
## GeocentricSpatialReferenceSystem class

ジオセントリック SRS は、原点が地球中心にある 3 次元デカルト SRS です。

```csharp
public class GeocentricSpatialReferenceSystem : SpatialReferenceSystem
```

## プロパティ

| 名前 | 説明 |
| --- | --- |
| virtual [AsCompound](../../aspose.gis.spatialreferencing/spatialreferencesystem/ascompound/) { get; } | この SRS を [`CompoundSpatialReferenceSystem`](../compoundspatialreferencesystem/) に変換して返します。変換が可能かどうかは [`IsCompound`](../spatialreferencesystem/iscompound/) を使用して確認してください。 |
| override [AsGeocentric](../../aspose.gis.spatialreferencing/geocentricspatialreferencesystem/asgeocentric/) { get; } | このオブジェクトを返します。 |
| virtual [AsGeographic](../../aspose.gis.spatialreferencing/spatialreferencesystem/asgeographic/) { get; } | この SRS を [`GeographicSpatialReferenceSystem`](../geographicspatialreferencesystem/) に変換して返します。変換が可能かどうかは [`Type`](../spatialreferencesystem/type/) を使用して確認してください。 |
| virtual [AsLocal](../../aspose.gis.spatialreferencing/spatialreferencesystem/aslocal/) { get; } | この SRS を [`LocalSpatialReferenceSystem`](../localspatialreferencesystem/) に変換して返します。変換が可能かどうかは [`Type`](../spatialreferencesystem/type/) を使用して確認してください。 |
| virtual [AsProjected](../../aspose.gis.spatialreferencing/spatialreferencesystem/asprojected/) { get; } | この SRS を [`ProjectedSpatialReferenceSystem`](../projectedspatialreferencesystem/) に変換して返します。変換が可能かどうかは [`Type`](../spatialreferencesystem/type/) を使用して確認してください。 |
| virtual [AsVertical](../../aspose.gis.spatialreferencing/spatialreferencesystem/asvertical/) { get; } | この SRS を [`VerticalSpatialReferenceSystem`](../verticalspatialreferencesystem/) に変換したものを返します。変換が可能かどうかは [`Type`](../spatialreferencesystem/type/) を使用して確認してください。 |
| [AxisesOrder](../../aspose.gis.spatialreferencing/geocentricspatialreferencesystem/axisesorder/) { get; } | この SRS の軸の順序です。この SRS が無効で軸の方向が誤っている場合、Invalid が返されます。 |
| override [DimensionsCount](../../aspose.gis.spatialreferencing/geocentricspatialreferencesystem/dimensionscount/) { get; } | ジオセントリック SRS は常に 3 次元であるため、3 を返します。 |
| [EpsgCode](../../aspose.gis.spatialreferencing/identifiableobject/epsgcode/) { get; } | このオブジェクトの識別子が EPSG 識別子の場合はそのコードを返します。それ以外の場合は -1 を返します。 |
| override [GeographicDatum](../../aspose.gis.spatialreferencing/geocentricspatialreferencesystem/geographicdatum/) { get; } | この SRS の測地系基準を返します。 |
| override [HasGeographicDatum](../../aspose.gis.spatialreferencing/geocentricspatialreferencesystem/hasgeographicdatum/) { get; } | `true` を返します。ジオセントリック SRS は常に測地系基準を持つためです。 |
| override [HasPrimeMeridian](../../aspose.gis.spatialreferencing/geocentricspatialreferencesystem/hasprimemeridian/) { get; } | `true` を返します。ジオセントリック SRS は常に本初子午線を持つためです。 |
| [Identifier](../../aspose.gis.spatialreferencing/identifiableobject/identifier/) { get; } | この識別可能オブジェクトの識別子。 |
| virtual [IsCompound](../../aspose.gis.spatialreferencing/spatialreferencesystem/iscompound/) { get; } | この SRS が複合（2 つの SRS の合成）かどうかを返します。複合 SRS で有効とみなされる組み合わせは次のとおりです：Geographic SRS + Vertical SRS の場合、複合 SRS のタイプは Geographic になります。Projected SRS + Vertical SRS の場合、複合 SRS のタイプは Projected になります。組み合わせが異なる場合、複合 SRS のタイプは Unknown になります。 |
| [IsSingle](../../aspose.gis.spatialreferencing/spatialreferencesystem/issingle/) { get; } | この SRS が単一（2 つの SRS の合成でない）かどうかを返します。 |
| [IsValid](../../aspose.gis.spatialreferencing/spatialreferencesystem/isvalid/) { get; } | [`Validate`](../spatialreferencesystem/validate/) と同じですが、エラーメッセージは返しません。 |
| [LinearUnit](../../aspose.gis.spatialreferencing/geocentricspatialreferencesystem/linearunit/) { get; } | この SRS で使用される単位。 |
| [Name](../../aspose.gis.spatialreferencing/identifiableobject/name/) { get; } | このオブジェクトの名前。 |
| override [PrimeMeridian](../../aspose.gis.spatialreferencing/geocentricspatialreferencesystem/primemeridian/) { get; } | この SRS の本初子午線を返します。 |
| override [Type](../../aspose.gis.spatialreferencing/geocentricspatialreferencesystem/type/) { get; } | Geocentric を返します。 |

## メソッド

| 名前 | 説明 |
| --- | --- |
| [CreateTransformationTo](../../aspose.gis.spatialreferencing/spatialreferencesystem/createtransformationto/)(SpatialReferenceSystem) | この `SpatialReferenceSystem` から別の `SpatialReferenceSystem` への変換を作成します。 |
| [ExportToWkt](../../aspose.gis.spatialreferencing/spatialreferencesystem/exporttowkt/)() | この SRS の表現を WKT 文字列として返します。結果の WKT 文字列は OGC 01-009 仕様に合致し、通常は "WKT1" と呼ばれます。 |
| override [GetAxis](../../aspose.gis.spatialreferencing/geocentricspatialreferencesystem/getaxis/)(int) | 次元を記述する [`Axis`](../axis/) を取得します。 |
| override [GetUnit](../../aspose.gis.spatialreferencing/geocentricspatialreferencesystem/getunit/)(int) | 次元の [`Unit`](../unit/) を取得します。 |
| virtual [IsEquivalent](../../aspose.gis.spatialreferencing/spatialreferencesystem/isequivalent/)(SpatialReferenceSystem) | この SRS が他の SRS と等価かどうかを検出します。 |
| override [ToString](../../aspose.gis.spatialreferencing/identifiableobject/tostring/)() | 現在のオブジェクトを表す文字列を返します。 |
| [TryCreateTransformationTo](../../aspose.gis.spatialreferencing/spatialreferencesystem/trycreatetransformationto/)(SpatialReferenceSystem, out SpatialReferenceSystemTransformation) | この `SpatialReferenceSystem` から別の `SpatialReferenceSystem` への変換を作成します。 |
| override [Validate](../../aspose.gis.spatialreferencing/geocentricspatialreferencesystem/validate/)(out string) | この SRS が有効かどうかを判断します。有効性の説明については [`Validate`](../spatialreferencesystem/validate/) を参照してください。 |

### 関連項目

* class [SpatialReferenceSystem](../spatialreferencesystem/)
* namespace [Aspose.Gis.SpatialReferencing](../../aspose.gis.spatialreferencing/)
* assembly [Aspose.GIS](../../)


