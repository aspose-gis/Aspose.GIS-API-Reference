---
title: "クラス CsvOptions"
second_title: "Aspose.GIS for .NET API リファレンス"
description: "Aspose.Gis.Formats.Csv.CsvOptions クラス。CSV 形式のドライバー固有オプション。"
type: docs
weight: 1700
url: /ja/net/aspose.gis.formats.csv/csvoptions/
---
## CsvOptions class

CSV 形式のドライバー固有オプションです。

```csharp
public class CsvOptions : DriverOptions
```

## コンストラクタ

| 名前 | 説明 |
| --- | --- |
| [CsvOptions](csvoptions/)() | 新しいインスタンスを作成します。 |

## プロパティ

| 名前 | 説明 |
| --- | --- |
| [CloseLinearRing](../../aspose.gis/driveroptions/closelinearring/) { get; set; } | 各ジオメトリで未閉鎖の LinearRing を閉じるかどうかを決定します。デフォルトは `false` です。 |
| [ColumnM](../../aspose.gis.formats.csv/csvoptions/columnm/) { get; set; } | M 座標値を含む列の名前を取得または設定します。デフォルトは `null` です。 |
| [ColumnWkt](../../aspose.gis.formats.csv/csvoptions/columnwkt/) { get; set; } | ジオメトリを表す Well-Known Text を含む列の名前を取得または設定します。デフォルトは `null` です。 |
| [ColumnX](../../aspose.gis.formats.csv/csvoptions/columnx/) { get; set; } | X 座標値を含む列の名前を取得または設定します。デフォルトは `null` です。 |
| [ColumnY](../../aspose.gis.formats.csv/csvoptions/columny/) { get; set; } | Y 座標値を含む列の名前を取得または設定します。デフォルトは `null` です。 |
| [ColumnZ](../../aspose.gis.formats.csv/csvoptions/columnz/) { get; set; } | Z 座標値を含む列の名前を取得または設定します。デフォルトは `null` です。 |
| [CreateMidpoints](../../aspose.gis/driveroptions/createmidpoints/) { get; set; } | ジオメトリの各セグメントの中間に新しい点を追加するかどうかを決定します。デフォルトは `false` です。 |
| [DeleteNearPoints](../../aspose.gis/driveroptions/deletenearpoints/) { get; set; } | 各ジオメトリで近接点を削除するかどうかを決定します。デフォルトは `false` です。 |
| [DeleteNearPointsDistance](../../aspose.gis/driveroptions/deletenearpointsdistance/) { get; set; } | [`DeleteNearPoints`](../../aspose.gis/driveroptions/deletenearpoints/) の距離を決定します。デフォルトは `0` です。 |
| [Delimiter](../../aspose.gis.formats.csv/csvoptions/delimiter/) { get; set; } | 値を区切るデリミタとして使用される文字を取得または設定します。デフォルトは ',' です。 |
| [DoubleQuoteEscape](../../aspose.gis.formats.csv/csvoptions/doublequoteescape/) { get; set; } | 二重引用符のエスケープ文字として使用される文字を取得または設定します。デフォルトは '\"' です。 |
| [HasAttributeNames](../../aspose.gis.formats.csv/csvoptions/hasattributenames/) { get; set; } | 属性名を含むヘッダー行が存在するかどうかを決定します。デフォルトは `true` です。 |
| [LinearizationTolerance](../../aspose.gis/driveroptions/linearizationtolerance/) { get; set; } | 曲線ジオメトリを直線化するために使用する許容値。 |
| [MPrecisionModel](../../aspose.gis/driveroptions/mprecisionmodel/) { get; set; } | ジオメトリが [`VectorLayer`](../../aspose.gis/vectorlayer/) に追加されるとき、または [`VectorLayer`](../../aspose.gis/vectorlayer/) から読み込まれるときに M 座標に適用される [`PrecisionModel`](../../aspose.gis/precisionmodel/) です。デフォルト値は [`Exact`](../../aspose.gis/precisionmodel/exact/) です。 |
| [SimplifySegments](../../aspose.gis/driveroptions/simplifysegments/) { get; set; } | 各ジオメトリで同じセグメント上にある点を削除するかどうかを決定します。デフォルトは `false` です。 |
| [SimplifySegmentsDistance](../../aspose.gis/driveroptions/simplifysegmentsdistance/) { get; set; } | [`SimplifySegments`](../../aspose.gis/driveroptions/simplifysegments/) の距離を決定します。デフォルトは `0` です。 |
| [StartLineNumber](../../aspose.gis.formats.csv/csvoptions/startlinenumber/) { get; set; } | データを読み取る際に最初になる行のゼロベース番号を取得または設定します。デフォルトは 0 です。 |
| [ValidateGeometriesOnWrite](../../aspose.gis/driveroptions/validategeometriesonwrite/) { get; set; } | ジオメトリがレイヤーに追加される際に検証すべきかどうかを決定します。`true` に設定すると、ジオメトリがレイヤーに追加されるたびに [`IsValid`](../../aspose.gis.geometries/geometry/isvalid/) が呼び出され、検証に失敗した場合（[`IsValid`](../../aspose.gis.geometries/geometry/isvalid/) が `false`）、[`GisException`](../../aspose.gis/gisexception/) がスローされます。 |
| [WritePolygonsAsLines](../../aspose.gis/driveroptions/writepolygonsaslines/) { get; set; } | ポリゴンまたはマルチポリゴンをラインストリングに変換できるかどうかを決定します。デフォルトは `false` です。 |
| [XYPrecisionModel](../../aspose.gis/driveroptions/xyprecisionmodel/) { get; set; } | ジオメトリが [`VectorLayer`](../../aspose.gis/vectorlayer/) に追加されるとき、または [`VectorLayer`](../../aspose.gis/vectorlayer/) から読み込まれるときに X および Y 座標に適用される [`PrecisionModel`](../../aspose.gis/precisionmodel/) です。デフォルト値は [`Exact`](../../aspose.gis/precisionmodel/exact/) です。 |
| [ZPrecisionModel](../../aspose.gis/driveroptions/zprecisionmodel/) { get; set; } | ジオメトリが [`VectorLayer`](../../aspose.gis/vectorlayer/) に追加されるとき、または [`VectorLayer`](../../aspose.gis/vectorlayer/) から読み込まれるときに Z 座標に適用される [`PrecisionModel`](../../aspose.gis/precisionmodel/) です。デフォルト値は [`Exact`](../../aspose.gis/precisionmodel/exact/) です。 |

### 関連項目

* class [DriverOptions](../../aspose.gis/driveroptions/)
* namespace [Aspose.Gis.Formats.Csv](../../aspose.gis.formats.csv/)
* assembly [Aspose.GIS](../../)


