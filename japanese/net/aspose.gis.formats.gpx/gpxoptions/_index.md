---
title: "クラス GpxOptions"
second_title: "Aspose.GIS for .NET API リファレンス"
description: "Aspose.Gis.Formats.Gpx.GpxOptions クラス。GPX フォーマット用のドライバ固有オプション。"
type: docs
weight: 1980
url: /ja/net/aspose.gis.formats.gpx/gpxoptions/
---
## GpxOptions class

GPX 形式のドライバー固有オプションです。

```csharp
public class GpxOptions : DriverOptions
```

## コンストラクタ

| 名前 | 説明 |
| --- | --- |
| [GpxOptions](gpxoptions/)() | 新しいインスタンスを作成します。 |

## プロパティ

| 名前 | 説明 |
| --- | --- |
| [CloseLinearRing](../../aspose.gis/driveroptions/closelinearring/) { get; set; } | 各ジオメトリで未閉鎖の LinearRing を閉じるかどうかを決定します。デフォルトは `false` です。 |
| [CreateMidpoints](../../aspose.gis/driveroptions/createmidpoints/) { get; set; } | ジオメトリの各セグメントの中間に新しい点を追加するかどうかを決定します。デフォルトは `false` です。 |
| [DeleteNearPoints](../../aspose.gis/driveroptions/deletenearpoints/) { get; set; } | 各ジオメトリで近接点を削除するかどうかを決定します。デフォルトは `false` です。 |
| [DeleteNearPointsDistance](../../aspose.gis/driveroptions/deletenearpointsdistance/) { get; set; } | [`DeleteNearPoints`](../../aspose.gis/driveroptions/deletenearpoints/) の距離を決定します。デフォルトは `0` です。 |
| [LinearizationTolerance](../../aspose.gis/driveroptions/linearizationtolerance/) { get; set; } | 曲線ジオメトリを直線化するために使用する許容値。 |
| [MAttribute](../../aspose.gis.formats.gpx/gpxoptions/mattribute/) { get; set; } | どの GPX 属性がウェイポイント、ルートポイント、トラックポイントの 'M' 座標としてエクスポートされるかを決定します。動作は [`ZAttribute`](./zattribute/) と同じで、デフォルトは `null` です。 |
| [MPrecisionModel](../../aspose.gis/driveroptions/mprecisionmodel/) { get; set; } | ジオメトリが [`VectorLayer`](../../aspose.gis/vectorlayer/) に追加されるとき、または [`VectorLayer`](../../aspose.gis/vectorlayer/) から読み込まれるときに M 座標に適用される [`PrecisionModel`](../../aspose.gis/precisionmodel/) です。デフォルト値は [`Exact`](../../aspose.gis/precisionmodel/exact/) です。 |
| [NestedAttributeSeparator](../../aspose.gis.formats.gpx/gpxoptions/nestedattributeseparator/) { get; } | 入れ子属性名とそのインデックスを区切る文字列です。デフォルトは二重アンダースコア "__" です。 |
| [ReadNestedAttributes](../../aspose.gis.formats.gpx/gpxoptions/readnestedattributes/) { get; set; } | GPX ポイント（例: 'trkpt' や 'rtept'）が内部属性を含むか、読み取るべきかを決定します。デフォルトは `false` です。 |
| [SimplifySegments](../../aspose.gis/driveroptions/simplifysegments/) { get; set; } | 各ジオメトリで同じセグメント上にある点を削除するかどうかを決定します。デフォルトは `false` です。 |
| [SimplifySegmentsDistance](../../aspose.gis/driveroptions/simplifysegmentsdistance/) { get; set; } | [`SimplifySegments`](../../aspose.gis/driveroptions/simplifysegments/) の距離を決定します。デフォルトは `0` です。 |
| [ValidateGeometriesOnWrite](../../aspose.gis/driveroptions/validategeometriesonwrite/) { get; set; } | ジオメトリがレイヤーに追加される際に検証すべきかどうかを決定します。`true` に設定すると、ジオメトリがレイヤーに追加されるたびに [`IsValid`](../../aspose.gis.geometries/geometry/isvalid/) が呼び出され、検証に失敗した場合（[`IsValid`](../../aspose.gis.geometries/geometry/isvalid/) が `false`）、[`GisException`](../../aspose.gis/gisexception/) がスローされます。 |
| [WritePolygonsAsLines](../../aspose.gis/driveroptions/writepolygonsaslines/) { get; set; } | ポリゴンまたはマルチポリゴンをラインストリングに変換できるかどうかを決定します。デフォルトは `false` です。 |
| [XYPrecisionModel](../../aspose.gis/driveroptions/xyprecisionmodel/) { get; set; } | ジオメトリが [`VectorLayer`](../../aspose.gis/vectorlayer/) に追加されるとき、または [`VectorLayer`](../../aspose.gis/vectorlayer/) から読み込まれるときに X および Y 座標に適用される [`PrecisionModel`](../../aspose.gis/precisionmodel/) です。デフォルト値は [`Exact`](../../aspose.gis/precisionmodel/exact/) です。 |
| [ZAttribute](../../aspose.gis.formats.gpx/gpxoptions/zattribute/) { get; set; } | どの GPX 属性がウェイポイント、ルートポイント、トラックポイントの 'Z' 座標としてエクスポートされるかを決定します。`null` の場合、'Z' 座標としてエクスポートされる属性はありません。デフォルトは "ele" です。可能な値は、double として表現できるすべての GPX XML 属性名（例: "speed", "magvar", "geoidheight" など）です。 |
| [ZPrecisionModel](../../aspose.gis/driveroptions/zprecisionmodel/) { get; set; } | ジオメトリが [`VectorLayer`](../../aspose.gis/vectorlayer/) に追加されるとき、または [`VectorLayer`](../../aspose.gis/vectorlayer/) から読み込まれるときに Z 座標に適用される [`PrecisionModel`](../../aspose.gis/precisionmodel/) です。デフォルト値は [`Exact`](../../aspose.gis/precisionmodel/exact/) です。 |

### 関連項目

* class [DriverOptions](../../aspose.gis/driveroptions/)
* namespace [Aspose.Gis.Formats.Gpx](../../aspose.gis.formats.gpx/)
* assembly [Aspose.GIS](../../)


