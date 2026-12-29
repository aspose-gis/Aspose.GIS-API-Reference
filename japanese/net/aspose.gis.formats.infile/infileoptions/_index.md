---
title: "クラス InFileOptions"
second_title: "Aspose.GIS for .NET API リファレンス"
description: "Aspose.Gis.Formats.InFile.InFileOptions クラス。InFile レイヤー用のドライバ固有オプションです。"
type: docs
weight: 2000
url: /ja/net/aspose.gis.formats.infile/infileoptions/
---
## InFileOptions class

InFile レイヤー用のドライバー固有オプションです。

```csharp
public class InFileOptions : DriverOptions
```

## コンストラクタ

| 名前 | 説明 |
| --- | --- |
| [InFileOptions](infileoptions/)() | 新しいインスタンスを作成します。 |

## プロパティ

| 名前 | 説明 |
| --- | --- |
| [ArrayAsString](../../aspose.gis.formats.infile/infileoptions/arrayasstring/) { get; set; } | 文字列、整数、実数のJSon配列を文字列として公開するかどうか。 |
| [AttributesSkip](../../aspose.gis.formats.infile/infileoptions/attributesskip/) { get; set; } | 属性の変換を制御します: yes - すべての属性をスキップ |
| [AutoId](../../aspose.gis.formats.infile/infileoptions/autoid/) { get; set; } | ID を自動生成します。 |
| [CloseLinearRing](../../aspose.gis/driveroptions/closelinearring/) { get; set; } | 各ジオメトリで未閉鎖の LinearRing を閉じるかどうかを決定します。デフォルトは `false` です。 |
| [CountOfFeatureInPart](../../aspose.gis.formats.infile/infileoptions/countoffeatureinpart/) { get; set; } | ファイルの各部分におけるフィーチャの最大数。 |
| [CreateMidpoints](../../aspose.gis/driveroptions/createmidpoints/) { get; set; } | ジオメトリの各セグメントの中間に新しい点を追加するかどうかを決定します。デフォルトは `false` です。 |
| [DateAsString](../../aspose.gis.formats.infile/infileoptions/dateasstring/) { get; set; } | JSon の日付/時刻/日時を文字列として公開するかどうか。 |
| [DeleteNearPoints](../../aspose.gis/driveroptions/deletenearpoints/) { get; set; } | 各ジオメトリで近接点を削除するかどうかを決定します。デフォルトは `false` です。 |
| [DeleteNearPointsDistance](../../aspose.gis/driveroptions/deletenearpointsdistance/) { get; set; } | [`DeleteNearPoints`](../../aspose.gis/driveroptions/deletenearpoints/) の距離を決定します。デフォルトは `0` です。 |
| [GeometryAsCollection](../../aspose.gis.formats.infile/infileoptions/geometryascollection/) { get; set; } | ジオメトリの変換を制御します: yes - ジオメトリを GeometryCollection 型でラップ |
| [LinearizationTolerance](../../aspose.gis/driveroptions/linearizationtolerance/) { get; set; } | 曲線ジオメトリを直線化するために使用する許容値。 |
| [MPrecisionModel](../../aspose.gis/driveroptions/mprecisionmodel/) { get; set; } | ジオメトリが [`VectorLayer`](../../aspose.gis/vectorlayer/) に追加されるとき、または [`VectorLayer`](../../aspose.gis/vectorlayer/) から読み込まれるときに M 座標に適用される [`PrecisionModel`](../../aspose.gis/precisionmodel/) です。デフォルト値は [`Exact`](../../aspose.gis/precisionmodel/exact/) です。 |
| [NestedPropertiesSeparator](../../aspose.gis.formats.infile/infileoptions/nestedpropertiesseparator/) { get; set; } | 入れ子属性のコンポーネントを区切るために使用される文字列を取得または設定します。デフォルトは "_" です。 |
| [SimplifySegments](../../aspose.gis/driveroptions/simplifysegments/) { get; set; } | 各ジオメトリで同じセグメント上にある点を削除するかどうかを決定します。デフォルトは `false` です。 |
| [SimplifySegmentsDistance](../../aspose.gis/driveroptions/simplifysegmentsdistance/) { get; set; } | [`SimplifySegments`](../../aspose.gis/driveroptions/simplifysegments/) の距離を決定します。デフォルトは `0` です。 |
| [ValidateGeometriesOnWrite](../../aspose.gis/driveroptions/validategeometriesonwrite/) { get; set; } | ジオメトリがレイヤーに追加される際に検証すべきかどうかを決定します。`true` に設定すると、ジオメトリがレイヤーに追加されるたびに [`IsValid`](../../aspose.gis.geometries/geometry/isvalid/) が呼び出され、検証に失敗した場合（[`IsValid`](../../aspose.gis.geometries/geometry/isvalid/) が `false`）、[`GisException`](../../aspose.gis/gisexception/) がスローされます。 |
| [WritePolygonsAsLines](../../aspose.gis/driveroptions/writepolygonsaslines/) { get; set; } | ポリゴンまたはマルチポリゴンをラインストリングに変換できるかどうかを決定します。デフォルトは `false` です。 |
| [WriteUnsetAttribute](../../aspose.gis.formats.infile/infileoptions/writeunsetattribute/) { get; set; } | 未設定の属性を書き込む際に 'null' 値を追加するかどうか。 |
| [XYPrecisionModel](../../aspose.gis/driveroptions/xyprecisionmodel/) { get; set; } | ジオメトリが [`VectorLayer`](../../aspose.gis/vectorlayer/) に追加されるとき、または [`VectorLayer`](../../aspose.gis/vectorlayer/) から読み込まれるときに X および Y 座標に適用される [`PrecisionModel`](../../aspose.gis/precisionmodel/) です。デフォルト値は [`Exact`](../../aspose.gis/precisionmodel/exact/) です。 |
| [ZPrecisionModel](../../aspose.gis/driveroptions/zprecisionmodel/) { get; set; } | ジオメトリが [`VectorLayer`](../../aspose.gis/vectorlayer/) に追加されるとき、または [`VectorLayer`](../../aspose.gis/vectorlayer/) から読み込まれるときに Z 座標に適用される [`PrecisionModel`](../../aspose.gis/precisionmodel/) です。デフォルト値は [`Exact`](../../aspose.gis/precisionmodel/exact/) です。 |

### 関連項目

* class [DriverOptions](../../aspose.gis/driveroptions/)
* namespace [Aspose.Gis.Formats.InFile](../../aspose.gis.formats.infile/)
* assembly [Aspose.GIS](../../)


