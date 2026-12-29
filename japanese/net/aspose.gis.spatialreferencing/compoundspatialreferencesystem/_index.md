---
title: "クラス CompoundSpatialReferenceSystem"
second_title: "Aspose.GIS for .NET API リファレンス"
description: "Aspose.Gis.SpatialReferencing.CompoundSpatialReferenceSystem クラス。複合 SRS は、どちらも複合にできない 2 つの基礎 SRS を結合します。"
type: docs
weight: 4510
url: /ja/net/aspose.gis.spatialreferencing/compoundspatialreferencesystem/
---
## CompoundSpatialReferenceSystem class

複合 SRS は 2 つの基礎となる SRS を結合しますが、いずれも複合であってはなりません。

```csharp
public class CompoundSpatialReferenceSystem : SpatialReferenceSystem
```

## プロパティ

| 名前 | 説明 |
| --- | --- |
| override [AsCompound](../../aspose.gis.spatialreferencing/compoundspatialreferencesystem/ascompound/) { get; } | このオブジェクトを返します。 |
| virtual [AsGeocentric](../../aspose.gis.spatialreferencing/spatialreferencesystem/asgeocentric/) { get; } | この SRS を [`GeocentricSpatialReferenceSystem`](../geocentricspatialreferencesystem/) に変換して返します。変換が可能かどうかは [`Type`](../spatialreferencesystem/type/) を使用して確認してください。 |
| override [AsGeographic](../../aspose.gis.spatialreferencing/compoundspatialreferencesystem/asgeographic/) { get; } | この SRS の地理的表現を返します。この複合 SRS が実際に地理的 SRS を表す場合、結果は三次元の地理的 SRS（経度、緯度、高さの次元を含む）になります。そうでない場合は例外がスローされます。 |
| virtual [AsLocal](../../aspose.gis.spatialreferencing/spatialreferencesystem/aslocal/) { get; } | この SRS を [`LocalSpatialReferenceSystem`](../localspatialreferencesystem/) に変換して返します。変換が可能かどうかは [`Type`](../spatialreferencesystem/type/) を使用して確認してください。 |
| override [AsProjected](../../aspose.gis.spatialreferencing/compoundspatialreferencesystem/asprojected/) { get; } | この SRS の投影表現を返します。この複合 SRS が実際に投影 SRS を表す場合、結果は三次元の投影 SRS（X、Y、高さの次元を含む）になります。そうでない場合は例外がスローされます。 |
| virtual [AsVertical](../../aspose.gis.spatialreferencing/spatialreferencesystem/asvertical/) { get; } | この SRS を [`VerticalSpatialReferenceSystem`](../verticalspatialreferencesystem/) に変換したものを返します。変換が可能かどうかは [`Type`](../spatialreferencesystem/type/) を使用して確認してください。 |
| override [DimensionsCount](../../aspose.gis.spatialreferencing/compoundspatialreferencesystem/dimensionscount/) { get; } | 次元数。複合 SRS の場合、これは基礎 SRS の次元数の合計です。 |
| [EpsgCode](../../aspose.gis.spatialreferencing/identifiableobject/epsgcode/) { get; } | このオブジェクトの識別子が EPSG 識別子の場合はそのコードを返します。それ以外の場合は -1 を返します。 |
| override [GeographicDatum](../../aspose.gis.spatialreferencing/compoundspatialreferencesystem/geographicdatum/) { get; } | この SRS の地理データムを返します。[`Head`](./head/) と [`Tail`](./tail/) の両方が地理データムを持つ場合、ヘッドの地理データムを返します。 |
| override [HasGeographicDatum](../../aspose.gis.spatialreferencing/compoundspatialreferencesystem/hasgeographicdatum/) { get; } | 基礎 SRS のいずれかが地理データムを持つ場合、複合 SRS は地理データムを持ちます。 |
| override [HasPrimeMeridian](../../aspose.gis.spatialreferencing/compoundspatialreferencesystem/hasprimemeridian/) { get; } | 基礎 SRS のいずれかが本初子午線を持つ場合、複合 SRS は本初子午線を持ちます。 |
| [Head](../../aspose.gis.spatialreferencing/compoundspatialreferencesystem/head/) { get; } | 最初の基礎 SRS。 |
| [Identifier](../../aspose.gis.spatialreferencing/identifiableobject/identifier/) { get; } | この識別可能オブジェクトの識別子。 |
| override [IsCompound](../../aspose.gis.spatialreferencing/compoundspatialreferencesystem/iscompound/) { get; } | `true` を返します。 |
| [IsSingle](../../aspose.gis.spatialreferencing/spatialreferencesystem/issingle/) { get; } | この SRS が単一（2 つの SRS の合成でない）かどうかを返します。 |
| [IsValid](../../aspose.gis.spatialreferencing/spatialreferencesystem/isvalid/) { get; } | [`Validate`](../spatialreferencesystem/validate/) と同じですが、エラーメッセージは返しません。 |
| [Name](../../aspose.gis.spatialreferencing/identifiableobject/name/) { get; } | このオブジェクトの名前。 |
| override [PrimeMeridian](../../aspose.gis.spatialreferencing/compoundspatialreferencesystem/primemeridian/) { get; } | この SRS の本初子午線を返します。[`Head`](./head/) と [`Tail`](./tail/) の両方が本初子午線を持つ場合、ヘッドの本初子午線を返します。 |
| [Tail](../../aspose.gis.spatialreferencing/compoundspatialreferencesystem/tail/) { get; } | 2 番目の基礎 SRS。 |
| override [Type](../../aspose.gis.spatialreferencing/compoundspatialreferencesystem/type/) { get; } | この複合 SRS のタイプ。地理的 SRS と垂直 SRS の組み合わせである場合は Geographic、投影 SRS と垂直 SRS の組み合わせである場合は Projected となります。 |

## メソッド

| 名前 | 説明 |
| --- | --- |
| [CreateTransformationTo](../../aspose.gis.spatialreferencing/spatialreferencesystem/createtransformationto/)(SpatialReferenceSystem) | この `SpatialReferenceSystem` から別の `SpatialReferenceSystem` への変換を作成します。 |
| [ExportToWkt](../../aspose.gis.spatialreferencing/spatialreferencesystem/exporttowkt/)() | この SRS の表現を WKT 文字列として返します。結果の WKT 文字列は OGC 01-009 仕様に合致し、通常は "WKT1" と呼ばれます。 |
| override [GetAxis](../../aspose.gis.spatialreferencing/compoundspatialreferencesystem/getaxis/)(int) | 次元を記述する [`Axis`](../axis/) を取得します。 |
| override [GetUnit](../../aspose.gis.spatialreferencing/compoundspatialreferencesystem/getunit/)(int) | 次元の [`Unit`](../unit/) を取得します。 |
| override [IsEquivalent](../../aspose.gis.spatialreferencing/compoundspatialreferencesystem/isequivalent/)(SpatialReferenceSystem) | この SRS が他の SRS と等価かどうかを検出します。 |
| override [ToString](../../aspose.gis.spatialreferencing/identifiableobject/tostring/)() | 現在のオブジェクトを表す文字列を返します。 |
| [TryCreateTransformationTo](../../aspose.gis.spatialreferencing/spatialreferencesystem/trycreatetransformationto/)(SpatialReferenceSystem, out SpatialReferenceSystemTransformation) | この `SpatialReferenceSystem` から別の `SpatialReferenceSystem` への変換を作成します。 |
| override [Validate](../../aspose.gis.spatialreferencing/compoundspatialreferencesystem/validate/)(out string) | この SRS が有効かどうかを判断します。有効性の説明については [`Validate`](../spatialreferencesystem/validate/) を参照してください。 |

### 関連項目

* class [SpatialReferenceSystem](../spatialreferencesystem/)
* namespace [Aspose.Gis.SpatialReferencing](../../aspose.gis.spatialreferencing/)
* assembly [Aspose.GIS](../../)


