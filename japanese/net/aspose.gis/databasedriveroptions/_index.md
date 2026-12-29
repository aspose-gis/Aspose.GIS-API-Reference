---
title: "DatabaseDriverOptions クラス"
second_title: "Aspose.GIS for .NET API リファレンス"
description: "Aspose.Gis.DatabaseDriverOptions クラス。DatabaseDriver のオプションです"
type: docs
weight: 1420
url: /ja/net/aspose.gis/databasedriveroptions/
---
## DatabaseDriverOptions class

[`DatabaseDriver`](../databasedriver/) のオプションです。

```csharp
public abstract class DatabaseDriverOptions : DriverOptions
```

## プロパティ

| 名前 | 説明 |
| --- | --- |
| [CloseLinearRing](../../aspose.gis/driveroptions/closelinearring/) { get; set; } | 各ジオメトリで未閉鎖の LinearRing を閉じるかどうかを決定します。デフォルトは `false` です。 |
| [CreateMidpoints](../../aspose.gis/driveroptions/createmidpoints/) { get; set; } | ジオメトリの各セグメントの中間に新しい点を追加するかどうかを決定します。デフォルトは `false` です。 |
| [DeleteNearPoints](../../aspose.gis/driveroptions/deletenearpoints/) { get; set; } | 各ジオメトリで近接点を削除するかどうかを決定します。デフォルトは `false` です。 |
| [DeleteNearPointsDistance](../../aspose.gis/driveroptions/deletenearpointsdistance/) { get; set; } | `[`DeleteNearPoints`](../driveroptions/deletenearpoints/)` の距離を決定します。デフォルトは `0` です。 |
| [LinearizationTolerance](../../aspose.gis/driveroptions/linearizationtolerance/) { get; set; } | 曲線ジオメトリを直線化するために使用する許容値。 |
| [MPrecisionModel](../../aspose.gis/driveroptions/mprecisionmodel/) { get; set; } | `[`PrecisionModel`](../precisionmodel/)` は、ジオメトリが [`VectorLayer`](../vectorlayer/) に追加されるとき、または [`VectorLayer`](../vectorlayer/) から読み込まれるときに M 座標に適用されます。デフォルト値は [`Exact`](../precisionmodel/exact/) です。 |
| [SimplifySegments](../../aspose.gis/driveroptions/simplifysegments/) { get; set; } | 各ジオメトリで同じセグメント上にある点を削除するかどうかを決定します。デフォルトは `false` です。 |
| [SimplifySegmentsDistance](../../aspose.gis/driveroptions/simplifysegmentsdistance/) { get; set; } | `[`SimplifySegments`](../driveroptions/simplifysegments/)` の距離を決定します。デフォルトは `0` です。 |
| [SpatialReferenceSystemMode](../../aspose.gis/databasedriveroptions/spatialreferencesystemmode/) { get; set; } | 不明なジオメトリのデータベース用 SRS がレイヤーに追加される際の処理方法を決定します。デフォルト値は ThrowException です。 |
| [ValidateGeometriesOnWrite](../../aspose.gis/driveroptions/validategeometriesonwrite/) { get; set; } | ジオメトリがレイヤーに追加される際に検証すべきかを決定します。`true` に設定すると、ジオメトリがレイヤーに追加されるたびに [`IsValid`](../../aspose.gis.geometries/geometry/isvalid/) が呼び出され、検証が失敗した場合（[`IsValid`](../../aspose.gis.geometries/geometry/isvalid/) が `false`）、[`GisException`](../gisexception/) がスローされます。 |
| [WritePolygonsAsLines](../../aspose.gis/driveroptions/writepolygonsaslines/) { get; set; } | ポリゴンまたはマルチポリゴンをラインストリングに変換できるかどうかを決定します。デフォルトは `false` です。 |
| [XYPrecisionModel](../../aspose.gis/driveroptions/xyprecisionmodel/) { get; set; } | `[`PrecisionModel`](../precisionmodel/)` は、ジオメトリが [`VectorLayer`](../vectorlayer/) に追加されるとき、または [`VectorLayer`](../vectorlayer/) から読み込まれるときに X および Y 座標に適用されます。デフォルト値は [`Exact`](../precisionmodel/exact/) です。 |
| [ZPrecisionModel](../../aspose.gis/driveroptions/zprecisionmodel/) { get; set; } | `[`PrecisionModel`](../precisionmodel/)` は、ジオメトリが [`VectorLayer`](../vectorlayer/) に追加されるとき、または [`VectorLayer`](../vectorlayer/) から読み込まれるときに Z 座標に適用されます。デフォルト値は [`Exact`](../precisionmodel/exact/) です。 |

### 関連項目

* class [DriverOptions](../driveroptions/)
* namespace [Aspose.Gis](../../aspose.gis/)
* assembly [Aspose.GIS](../../)


