---
title: "クラス GeographicDatum"
second_title: "Aspose.GIS for .NET API リファレンス"
description: "Aspose.Gis.SpatialReferencing.GeographicDatum クラス。Geographic datum は経度と緯度を地球上の特定の場所に関連付けます。"
type: docs
weight: 4570
url: /ja/net/aspose.gis.spatialreferencing/geographicdatum/
---
## GeographicDatum class

測地系は経度と緯度を地球上の特定の場所に結び付けます。

```csharp
public class GeographicDatum : IdentifiableObject
```

## コンストラクタ

| 名前 | 説明 |
| --- | --- |
| [GeographicDatum](geographicdatum/)(string, Ellipsoid, BursaWolfParameters, Identifier) | 新しいインスタンスを作成します。 |

## プロパティ

| 名前 | 説明 |
| --- | --- |
| static [Etrs89](../../aspose.gis.spatialreferencing/geographicdatum/etrs89/) { get; } | ETRS 89 データム。 |
| static [Nad83](../../aspose.gis.spatialreferencing/geographicdatum/nad83/) { get; } | NAD 83 データム。 |
| static [Osgb36](../../aspose.gis.spatialreferencing/geographicdatum/osgb36/) { get; } | OSGB 1936 データム。 |
| static [Wgs72](../../aspose.gis.spatialreferencing/geographicdatum/wgs72/) { get; } | WGS 72 データム。 |
| static [Wgs84](../../aspose.gis.spatialreferencing/geographicdatum/wgs84/) { get; } | WGS 84 データム。 |
| [Ellipsoid](../../aspose.gis.spatialreferencing/geographicdatum/ellipsoid/) { get; } | 楕円体は、このデータムで地球を近似するために使用されます。 |
| [EpsgCode](../../aspose.gis.spatialreferencing/identifiableobject/epsgcode/) { get; } | このオブジェクトの識別子が EPSG 識別子の場合はそのコードを返します。それ以外の場合は -1 を返します。 |
| [Identifier](../../aspose.gis.spatialreferencing/identifiableobject/identifier/) { get; } | この識別可能オブジェクトの識別子。 |
| [Name](../../aspose.gis.spatialreferencing/identifiableobject/name/) { get; } | このオブジェクトの名前。 |
| [ToWgs84Parameters](../../aspose.gis.spatialreferencing/geographicdatum/towgs84parameters/) { get; } | BursaWolfParamters は、このデータムの座標を WGS84 データムの座標に変換するために使用できます。 |

## メソッド

| 名前 | 説明 |
| --- | --- |
| [IsEquivalent](../../aspose.gis.spatialreferencing/geographicdatum/isequivalent/)(GeographicDatum) | 2 つのデータムが等価かどうかを判定します。等価なデータムの同じ座標は地球上の同じ場所に一致します。等価なデータムの一部のパラメータは異なる場合があります。例えば [`Name`](../identifiableobject/name/) のように。 |
| override [ToString](../../aspose.gis.spatialreferencing/identifiableobject/tostring/)() | 現在のオブジェクトを表す文字列を返します。 |
| static [IsEquivalent](../../aspose.gis.spatialreferencing/geographicdatum/isequivalent/)(GeographicDatum, GeographicDatum) | 2 つのデータムが等価かどうかを判定します。等価なデータムの同じ座標は地球上の同じ場所に一致します。等価なデータムの一部のパラメータは異なる場合があります。例えば [`Name`](../identifiableobject/name/) のように。 |

### 関連項目

* class [IdentifiableObject](../identifiableobject/)
* namespace [Aspose.Gis.SpatialReferencing](../../aspose.gis.spatialreferencing/)
* assembly [Aspose.GIS](../../)


