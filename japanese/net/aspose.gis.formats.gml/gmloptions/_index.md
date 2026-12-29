---
title: "クラス GmlOptions"
second_title: "Aspose.GIS for .NET API リファレンス"
description: "Aspose.Gis.Formats.Gml.GmlOptions クラス。GML 形式のドライバ固有オプション"
type: docs
weight: 1960
url: /ja/net/aspose.gis.formats.gml/gmloptions/
---
## GmlOptions class

GML フォーマット用のドライバー固有オプション。

```csharp
public class GmlOptions : DriverOptions
```

## コンストラクタ

| 名前 | 説明 |
| --- | --- |
| [GmlOptions](gmloptions/)() | 新しいインスタンスを作成します。 |

## プロパティ

| 名前 | 説明 |
| --- | --- |
| [CloseLinearRing](../../aspose.gis/driveroptions/closelinearring/) { get; set; } | 各ジオメトリで未閉鎖の LinearRing を閉じるかどうかを決定します。デフォルトは `false` です。 |
| [CreateMidpoints](../../aspose.gis/driveroptions/createmidpoints/) { get; set; } | ジオメトリの各セグメントの中間に新しい点を追加するかどうかを決定します。デフォルトは `false` です。 |
| [DeleteNearPoints](../../aspose.gis/driveroptions/deletenearpoints/) { get; set; } | 各ジオメトリで近接点を削除するかどうかを決定します。デフォルトは `false` です。 |
| [DeleteNearPointsDistance](../../aspose.gis/driveroptions/deletenearpointsdistance/) { get; set; } | [`DeleteNearPoints`](../../aspose.gis/driveroptions/deletenearpoints/) の距離を決定します。デフォルトは `0` です。 |
| [LinearizationTolerance](../../aspose.gis/driveroptions/linearizationtolerance/) { get; set; } | 曲線ジオメトリを直線化するために使用する許容値。 |
| [LoadSchemasFromInternet](../../aspose.gis.formats.gml/gmloptions/loadschemasfrominternet/) { get; set; } | Aspose.GIS がインターネットから XML スキーマをロードできるかどうかを決定します。`false` に設定すると、'file://' で始まらない絶対 URI のスキーマはロードされません。デフォルトは `false` です。 |
| [MPrecisionModel](../../aspose.gis/driveroptions/mprecisionmodel/) { get; set; } | ジオメトリが [`VectorLayer`](../../aspose.gis/vectorlayer/) に追加されるとき、または [`VectorLayer`](../../aspose.gis/vectorlayer/) から読み込まれるときに M 座標に適用される [`PrecisionModel`](../../aspose.gis/precisionmodel/) です。デフォルト値は [`Exact`](../../aspose.gis/precisionmodel/exact/) です。 |
| [NestedPropertiesSeparator](../../aspose.gis.formats.gml/gmloptions/nestedpropertiesseparator/) { get; set; } | 入れ子属性のコンポーネントを区切るために使用される文字列を取得または設定します。デフォルトは "_" です。 |
| [RestoreSchema](../../aspose.gis.formats.gml/gmloptions/restoreschema/) { get; set; } | XML スキーマが欠落しているかロードできない Gml ファイルの属性を Aspose.GIS が解析できるかどうかを決定します。`true` に設定すると、Aspose.GIS リーダーは XML スキーマの存在を必要としません。デフォルトは `false` です。 |
| [SchemaLocation](../../aspose.gis.formats.gml/gmloptions/schemalocation/) { get; set; } | スペースで区切られた URI ペアのリスト。各ペアの最初の URI は名前空間の URI、2 番目の URI はその名前空間の XML スキーマへのパスです。`null` に設定すると、[`GmlDriver`](../gmldriver/) はドキュメントのルート要素から schemaLocation の読み取りを試みます。デフォルトは `null` です。 |
| [SimplifySegments](../../aspose.gis/driveroptions/simplifysegments/) { get; set; } | 各ジオメトリで同じセグメント上にある点を削除するかどうかを決定します。デフォルトは `false` です。 |
| [SimplifySegmentsDistance](../../aspose.gis/driveroptions/simplifysegmentsdistance/) { get; set; } | [`SimplifySegments`](../../aspose.gis/driveroptions/simplifysegments/) の距離を決定します。デフォルトは `0` です。 |
| [ValidateGeometriesOnWrite](../../aspose.gis/driveroptions/validategeometriesonwrite/) { get; set; } | ジオメトリがレイヤーに追加される際に検証すべきかどうかを決定します。`true` に設定すると、ジオメトリがレイヤーに追加されるたびに [`IsValid`](../../aspose.gis.geometries/geometry/isvalid/) が呼び出され、検証に失敗した場合（[`IsValid`](../../aspose.gis.geometries/geometry/isvalid/) が `false`）、[`GisException`](../../aspose.gis/gisexception/) がスローされます。 |
| [WritePolygonsAsLines](../../aspose.gis/driveroptions/writepolygonsaslines/) { get; set; } | ポリゴンまたはマルチポリゴンをラインストリングに変換できるかどうかを決定します。デフォルトは `false` です。 |
| [XmlResolver](../../aspose.gis.formats.gml/gmloptions/xmlresolver/) { get; set; } | 外部リソースの解決に使用される[`XmlResolver`](./xmlresolver/)です。デフォルトは XmlUrlResolver です。 |
| [XYPrecisionModel](../../aspose.gis/driveroptions/xyprecisionmodel/) { get; set; } | ジオメトリが [`VectorLayer`](../../aspose.gis/vectorlayer/) に追加されるとき、または [`VectorLayer`](../../aspose.gis/vectorlayer/) から読み込まれるときに X および Y 座標に適用される [`PrecisionModel`](../../aspose.gis/precisionmodel/) です。デフォルト値は [`Exact`](../../aspose.gis/precisionmodel/exact/) です。 |
| [ZPrecisionModel](../../aspose.gis/driveroptions/zprecisionmodel/) { get; set; } | ジオメトリが [`VectorLayer`](../../aspose.gis/vectorlayer/) に追加されるとき、または [`VectorLayer`](../../aspose.gis/vectorlayer/) から読み込まれるときに Z 座標に適用される [`PrecisionModel`](../../aspose.gis/precisionmodel/) です。デフォルト値は [`Exact`](../../aspose.gis/precisionmodel/exact/) です。 |

### 関連項目

* class [DriverOptions](../../aspose.gis/driveroptions/)
* namespace [Aspose.Gis.Formats.Gml](../../aspose.gis.formats.gml/)
* assembly [Aspose.GIS](../../)


