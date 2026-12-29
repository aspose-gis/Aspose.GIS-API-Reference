---
title: "クラス SpatialReferenceSystem"
second_title: "Aspose.GIS for .NET API リファレンス"
description: "Aspose.Gis.SpatialReferencing.SpatialReferenceSystem クラス。空間参照系は座標を地球上の場所にマッピングします。SRS にはさまざまなタイプがあり、Type を参照してください。さらに、SRS のタイプが Geographic または Projected の場合、SRS は複合または単一になる可能性があり、IsCompound を参照してください。"
type: docs
weight: 4700
url: /ja/net/aspose.gis.spatialreferencing/spatialreferencesystem/
---
## SpatialReferenceSystem class

空間参照系は座標を地球上の場所にマッピングします。さまざまなタイプの SRS があり、[`Type`](./type/) を参照してください。さらに、SRS のタイプが Geographic または Projected の場合、SRS は複合または単一になる可能性があり、[`IsCompound`](./iscompound/) を参照してください。

```csharp
public abstract class SpatialReferenceSystem : IdentifiableObject
```

## プロパティ

| 名前 | 説明 |
| --- | --- |
| virtual [AsCompound](../../aspose.gis.spatialreferencing/spatialreferencesystem/ascompound/) { get; } | この SRS を [`CompoundSpatialReferenceSystem`](../compoundspatialreferencesystem/) に変換して返します。変換が可能かどうかは [`IsCompound`](./iscompound/) を使用して確認してください。 |
| virtual [AsGeocentric](../../aspose.gis.spatialreferencing/spatialreferencesystem/asgeocentric/) { get; } | この SRS を [`GeocentricSpatialReferenceSystem`](../geocentricspatialreferencesystem/) に変換して返します。変換が可能かどうかは [`Type`](./type/) を使用して確認してください。 |
| virtual [AsGeographic](../../aspose.gis.spatialreferencing/spatialreferencesystem/asgeographic/) { get; } | この SRS を [`GeographicSpatialReferenceSystem`](../geographicspatialreferencesystem/) に変換して返します。変換が可能かどうかは [`Type`](./type/) を使用して確認してください。 |
| virtual [AsLocal](../../aspose.gis.spatialreferencing/spatialreferencesystem/aslocal/) { get; } | この SRS を [`LocalSpatialReferenceSystem`](../localspatialreferencesystem/) に変換して返します。変換が可能かどうかは [`Type`](./type/) を使用して確認してください。 |
| virtual [AsProjected](../../aspose.gis.spatialreferencing/spatialreferencesystem/asprojected/) { get; } | この SRS を [`ProjectedSpatialReferenceSystem`](../projectedspatialreferencesystem/) に変換して返します。変換が可能かどうかは [`Type`](./type/) を使用して確認してください。 |
| virtual [AsVertical](../../aspose.gis.spatialreferencing/spatialreferencesystem/asvertical/) { get; } | この SRS を [`VerticalSpatialReferenceSystem`](../verticalspatialreferencesystem/) に変換して返します。変換が可能かどうかは [`Type`](./type/) を使用して確認してください。 |
| abstract [DimensionsCount](../../aspose.gis.spatialreferencing/spatialreferencesystem/dimensionscount/) { get; } | この SRS の次元数を返します。 |
| [EpsgCode](../../aspose.gis.spatialreferencing/identifiableobject/epsgcode/) { get; } | このオブジェクトの識別子が EPSG 識別子の場合はそのコードを返します。それ以外の場合は -1 を返します。 |
| abstract [GeographicDatum](../../aspose.gis.spatialreferencing/spatialreferencesystem/geographicdatum/) { get; } | この SRS の地理データムを返します。 |
| abstract [HasGeographicDatum](../../aspose.gis.spatialreferencing/spatialreferencesystem/hasgeographicdatum/) { get; } | この SRS が測地系基準を持つかどうかを判定します。これはすべての Geographic、Projected、Geocentric SRS に対して true です。 |
| abstract [HasPrimeMeridian](../../aspose.gis.spatialreferencing/spatialreferencesystem/hasprimemeridian/) { get; } | この SRS が本初子午線を持つかどうかを返します。これはすべての geographic、projected、geocentric SRS に対して true です。 |
| [Identifier](../../aspose.gis.spatialreferencing/identifiableobject/identifier/) { get; } | この識別可能オブジェクトの識別子。 |
| virtual [IsCompound](../../aspose.gis.spatialreferencing/spatialreferencesystem/iscompound/) { get; } | この SRS が複合（2 つの SRS の合成）かどうかを返します。複合 SRS で有効とみなされる組み合わせは次のとおりです：Geographic SRS + Vertical SRS の場合、複合 SRS のタイプは Geographic になります。Projected SRS + Vertical SRS の場合、複合 SRS のタイプは Projected になります。組み合わせが異なる場合、複合 SRS のタイプは Unknown になります。 |
| [IsSingle](../../aspose.gis.spatialreferencing/spatialreferencesystem/issingle/) { get; } | この SRS が単一（2 つの SRS の合成でない）かどうかを返します。 |
| [IsValid](../../aspose.gis.spatialreferencing/spatialreferencesystem/isvalid/) { get; } | [`Validate`](./validate/) と同じですが、エラーメッセージは返しません。 |
| [Name](../../aspose.gis.spatialreferencing/identifiableobject/name/) { get; } | このオブジェクトの名前。 |
| abstract [PrimeMeridian](../../aspose.gis.spatialreferencing/spatialreferencesystem/primemeridian/) { get; } | この SRS のプライム子午線を返します。 |
| abstract [Type](../../aspose.gis.spatialreferencing/spatialreferencesystem/type/) { get; } | この SRS のタイプを取得します。[`SpatialReferenceSystemType`](../spatialreferencesystemtype/) を参照してください。 |
| static [Etrs89](../../aspose.gis.spatialreferencing/spatialreferencesystem/etrs89/) { get; } | ETRS 89 (EPSG:4258) 空間参照系です。 |
| static [Etrs89LambertAzimuthalEqualArea](../../aspose.gis.spatialreferencing/spatialreferencesystem/etrs89lambertazimuthalequalarea/) { get; } | ETRS 89 / ETRS Lambert Azimuthal Equal Area (EPSG:3035) 空間参照系です。 |
| static [Etrs89LambertConformalConic](../../aspose.gis.spatialreferencing/spatialreferencesystem/etrs89lambertconformalconic/) { get; } | ETRS 89 / Lambert Conformal Conic (EPSG:3034) 空間参照系です。 |
| static [Nad83](../../aspose.gis.spatialreferencing/spatialreferencesystem/nad83/) { get; } | NAD 83 (EPSG:4269) 空間参照系です。 |
| static [Osgb36](../../aspose.gis.spatialreferencing/spatialreferencesystem/osgb36/) { get; } | OSGB 36 (EPSG:4277) 空間参照系です。 |
| static [Osgb36BritishNationalGrid](../../aspose.gis.spatialreferencing/spatialreferencesystem/osgb36britishnationalgrid/) { get; } | OSGB 36 / British National Grid (EPSG:27700) 空間参照系です。 |
| static [WebMercator](../../aspose.gis.spatialreferencing/spatialreferencesystem/webmercator/) { get; } | Web Mercator (EPSG:3857) 空間参照系です。 |
| static [Wgs72](../../aspose.gis.spatialreferencing/spatialreferencesystem/wgs72/) { get; } | WGS 72 (EPSG:4322) 空間参照系です。 |
| static [Wgs84](../../aspose.gis.spatialreferencing/spatialreferencesystem/wgs84/) { get; } | WGS 84 (EPSG:4326) 空間参照系です。 |

## メソッド

| 名前 | 説明 |
| --- | --- |
| static [CreateFromEpsg](../../aspose.gis.spatialreferencing/spatialreferencesystem/createfromepsg/)(int) | 指定された EPSG コードに基づく空間参照系を作成します。 |
| static [CreateFromWkt](../../aspose.gis.spatialreferencing/spatialreferencesystem/createfromwkt/)(string) | WKT（Well-Known Text）文字列に基づいて新しい `SpatialReferenceSystem` を作成します。 |
| [CreateTransformationTo](../../aspose.gis.spatialreferencing/spatialreferencesystem/createtransformationto/)(SpatialReferenceSystem) | この `SpatialReferenceSystem` から別の `SpatialReferenceSystem` への変換を作成します。 |
| [ExportToWkt](../../aspose.gis.spatialreferencing/spatialreferencesystem/exporttowkt/)() | この SRS の表現を WKT 文字列として返します。結果の WKT 文字列は OGC 01-009 仕様に合致し、通常は "WKT1" と呼ばれます。 |
| abstract [GetAxis](../../aspose.gis.spatialreferencing/spatialreferencesystem/getaxis/)(int) | 次元を記述する [`Axis`](../axis/) を取得します。 |
| abstract [GetUnit](../../aspose.gis.spatialreferencing/spatialreferencesystem/getunit/)(int) | 次元の [`Unit`](../unit/) を取得します。 |
| virtual [IsEquivalent](../../aspose.gis.spatialreferencing/spatialreferencesystem/isequivalent/)(SpatialReferenceSystem) | この SRS が他の SRS と等価かどうかを検出します。 |
| override [ToString](../../aspose.gis.spatialreferencing/identifiableobject/tostring/)() | 現在のオブジェクトを表す文字列を返します。 |
| [TryCreateTransformationTo](../../aspose.gis.spatialreferencing/spatialreferencesystem/trycreatetransformationto/)(SpatialReferenceSystem, out SpatialReferenceSystemTransformation) | この `SpatialReferenceSystem` から別の `SpatialReferenceSystem` への変換を作成します。 |
| abstract [Validate](../../aspose.gis.spatialreferencing/spatialreferencesystem/validate/)(out string) | この SRS が有効かどうかを判定します。 |
| static [CreateCompound](../../aspose.gis.spatialreferencing/spatialreferencesystem/createcompound/)(string, SpatialReferenceSystem, SpatialReferenceSystem, Identifier) | 複合 SRS を作成します。 |
| static [CreateGeocentric](../../aspose.gis.spatialreferencing/spatialreferencesystem/creategeocentric/)(GeocentricSpatialReferenceSystemParameters, Identifier) | カスタムパラメータからジオセントリック SRS を作成します。 |
| static [CreateGeographic](../../aspose.gis.spatialreferencing/spatialreferencesystem/creategeographic/)(GeographicSpatialReferenceSystemParameters, Identifier) | カスタムパラメータから地理的 SRS を作成します。 |
| static [CreateLocal](../../aspose.gis.spatialreferencing/spatialreferencesystem/createlocal/)(string, LocalDatum, Unit, ICollection&lt;Axis&gt;, Identifier) | ローカル空間参照系を作成します。 |
| static [CreateProjected](../../aspose.gis.spatialreferencing/spatialreferencesystem/createprojected/)(ProjectedSpatialReferenceSystemParameters, Identifier) | カスタムパラメータから投影 SRS を作成します。 |
| static [CreateVertical](../../aspose.gis.spatialreferencing/spatialreferencesystem/createvertical/)(string, VerticalDatum, Unit, Axis, Identifier) | 垂直 SRS を作成します。 |
| static [IsEquivalent](../../aspose.gis.spatialreferencing/spatialreferencesystem/isequivalent/)(SpatialReferenceSystem, SpatialReferenceSystem) | 2 つの SRS が等価かどうかを判定します。等価な SRS の同じ座標は地球上の同じ場所に対応します。等価な SRS のパラメータは異なる場合があります。例えば [`Name`](../identifiableobject/name/) などです。 |
| static [TryCreateFromEpsg](../../aspose.gis.spatialreferencing/spatialreferencesystem/trycreatefromepsg/)(int, out SpatialReferenceSystem) | 指定された EPSG コードに基づく空間参照系を作成します。 |
| static [TryCreateFromWkt](../../aspose.gis.spatialreferencing/spatialreferencesystem/trycreatefromwkt/)(string, out SpatialReferenceSystem) | WKT（Well-Known Text）文字列に基づいて新しい `SpatialReferenceSystem` を作成します。 |

### 関連項目

* class [IdentifiableObject](../identifiableobject/)
* namespace [Aspose.Gis.SpatialReferencing](../../aspose.gis.spatialreferencing/)
* assembly [Aspose.GIS](../../)


