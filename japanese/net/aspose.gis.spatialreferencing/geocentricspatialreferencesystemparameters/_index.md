---
title: "クラス GeocentricSpatialReferenceSystemParameters"
second_title: "Aspose.GIS for .NET API リファレンス"
description: "Aspose.Gis.SpatialReferencing.GeocentricSpatialReferenceSystemParameters クラス。ジオセントリック SRS を作成するためのパラメータです。パラメータには妥当なデフォルトが設定されているため、必要なものだけを割り当てればよいです。任意のパラメータに null を割り当てた場合、デフォルト値が使用されます。"
type: docs
weight: 4550
url: /ja/net/aspose.gis.spatialreferencing/geocentricspatialreferencesystemparameters/
---
## GeocentricSpatialReferenceSystemParameters class

ジオセントリック SRS を作成するためのパラメータです。パラメータには妥当なデフォルトが設定されているため、いくつかだけを指定すれば構いません。任意のパラメータに `null` を割り当てた場合、デフォルト値が使用されます。

```csharp
public class GeocentricSpatialReferenceSystemParameters
```

## コンストラクタ

| 名前 | 説明 |
| --- | --- |
| [GeocentricSpatialReferenceSystemParameters](geocentricspatialreferencesystemparameters/)() | デフォルトコンストラクタです。 |

## プロパティ

| 名前 | 説明 |
| --- | --- |
| [AxisesOrder](../../aspose.gis.spatialreferencing/geocentricspatialreferencesystemparameters/axisesorder/) { get; set; } | 軸の順序。デフォルトは XYZ です。 |
| [Datum](../../aspose.gis.spatialreferencing/geocentricspatialreferencesystemparameters/datum/) { get; set; } | ジオセントリック SRS の基準系。デフォルトは [`Wgs84`](../geographicdatum/wgs84/) です。 |
| [LinearUnit](../../aspose.gis.spatialreferencing/geocentricspatialreferencesystemparameters/linearunit/) { get; set; } | この SRS で使用される単位。デフォルトは [`Meter`](../unit/meter/) です。 |
| [Name](../../aspose.gis.spatialreferencing/geocentricspatialreferencesystemparameters/name/) { get; set; } | ジオセントリック SRS の名前。デフォルトは "Unnamed" です。 |
| [PrimeMeridian](../../aspose.gis.spatialreferencing/geocentricspatialreferencesystemparameters/primemeridian/) { get; set; } | この SRS の本初子午線。デフォルトは [`Greenwich`](../primemeridian/greenwich/) です。 |
| [XAxis](../../aspose.gis.spatialreferencing/geocentricspatialreferencesystemparameters/xaxis/) { get; set; } | ジオセントリック SRS の 'X' 次元を表す軸（本初子午線を指す軸）。 |
| [YAxis](../../aspose.gis.spatialreferencing/geocentricspatialreferencesystemparameters/yaxis/) { get; set; } | ジオセントリック SRS の 'Y' 次元を表す軸（赤道面上で X 軸の左または右を指す軸）。デフォルトは東方向の軸です。 |
| [ZAxis](../../aspose.gis.spatialreferencing/geocentricspatialreferencesystemparameters/zaxis/) { get; set; } | ジオセントリック SRS の 'Z' 次元を表す軸（北極または南極を指す軸）。デフォルトは北方向の軸です。 |

### 関連項目

* namespace [Aspose.Gis.SpatialReferencing](../../aspose.gis.spatialreferencing/)
* assembly [Aspose.GIS](../../)


