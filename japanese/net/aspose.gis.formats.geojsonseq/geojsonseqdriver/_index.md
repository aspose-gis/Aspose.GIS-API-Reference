---
title: "クラス GeoJsonSeqDriver"
second_title: "Aspose.GIS for .NET API リファレンス"
description: "Aspose.Gis.Formats.GeoJsonSeq.GeoJsonSeqDriver クラス。GeoJSON Seq フォーマット用のドライバーです。"
type: docs
weight: 1910
url: /ja/net/aspose.gis.formats.geojsonseq/geojsonseqdriver/
---
## GeoJsonSeqDriver class

GeoJSON Seq 形式用のドライバーです。

```csharp
public sealed class GeoJsonSeqDriver : FileDriver
```

## プロパティ

| 名前 | 説明 |
| --- | --- |
| override [CanCreateDatasets](../../aspose.gis.formats.geojsonseq/geojsonseqdriver/cancreatedatasets/) { get; } | このドライバがデータセットを作成できるかどうかを示す値を取得します。 |
| override [CanCreateLayers](../../aspose.gis.formats.geojsonseq/geojsonseqdriver/cancreatelayers/) { get; } | このドライバがベクターレイヤーを作成できるかどうかを示す値を取得します。 |
| virtual [CanOpenDatasets](../../aspose.gis/filedriver/canopendatasets/) { get; } | このドライバがデータセットを開くことができるかどうかを示す値を取得します。 |
| override [CanOpenLayers](../../aspose.gis.formats.geojsonseq/geojsonseqdriver/canopenlayers/) { get; } | このドライバがベクターレイヤーを開くことができるかどうかを示す値を取得します。 |

## メソッド

| 名前 | 説明 |
| --- | --- |
| [CreateDataset](../../aspose.gis/filedriver/createdataset/)(AbstractPath) | データセットを作成します。 |
| [CreateDataset](../../aspose.gis/filedriver/createdataset/)(string) | データセットを作成します。 |
| virtual [CreateDataset](../../aspose.gis/filedriver/createdataset/)(AbstractPath, DriverOptions) | データセットを作成します。 |
| [CreateDataset](../../aspose.gis/filedriver/createdataset/)(string, DriverOptions) | データセットを作成します。 |
| [CreateLayer](../../aspose.gis/filedriver/createlayer/)(AbstractPath) | レイヤーを作成し、追加書き込み用に開きます。 |
| [CreateLayer](../../aspose.gis/filedriver/createlayer/)(string) | レイヤーを作成し、追加書き込み用に開きます。 |
| [CreateLayer](../../aspose.gis/filedriver/createlayer/)(AbstractPath, DriverOptions) | レイヤーを作成し、追加書き込み用に開きます。 |
| [CreateLayer](../../aspose.gis.formats.geojsonseq/geojsonseqdriver/createlayer/#createlayer_3)(AbstractPath, GeoJsonSeqOptions) | レイヤーを作成し、新しいフィーチャの追加用に開きます。 |
| [CreateLayer](../../aspose.gis/filedriver/createlayer/)(AbstractPath, SpatialReferenceSystem) | レイヤーを作成し、追加書き込み用に開きます。 |
| [CreateLayer](../../aspose.gis/filedriver/createlayer/)(string, DriverOptions) | レイヤーを作成し、追加書き込み用に開きます。 |
| [CreateLayer](../../aspose.gis.formats.geojsonseq/geojsonseqdriver/createlayer/#createlayer_9)(string, GeoJsonSeqOptions) | レイヤーを作成し、新しいフィーチャの追加用に開きます。 |
| [CreateLayer](../../aspose.gis/filedriver/createlayer/)(string, SpatialReferenceSystem) | レイヤーを作成し、追加書き込み用に開きます。 |
| override [CreateLayer](../../aspose.gis.formats.geojsonseq/geojsonseqdriver/createlayer/#createlayer_2)(AbstractPath, DriverOptions, SpatialReferenceSystem) | レイヤーを作成し、新しいフィーチャの追加用に開きます。 |
| [CreateLayer](../../aspose.gis.formats.geojsonseq/geojsonseqdriver/createlayer/#createlayer_4)(AbstractPath, GeoJsonSeqOptions, SpatialReferenceSystem) | レイヤーを作成し、新しいフィーチャの追加用に開きます。 |
| [CreateLayer](../../aspose.gis/filedriver/createlayer/)(string, DriverOptions, SpatialReferenceSystem) | レイヤーを作成し、追加書き込み用に開きます。 |
| virtual [EditLayer](../../aspose.gis/filedriver/editlayer/)(AbstractPath, DriverOptions) | レイヤーを編集用に開きます。 |
| [EditLayer](../../aspose.gis/filedriver/editlayer/)(string, DriverOptions) | レイヤーを編集用に開きます。 |
| [OpenDataset](../../aspose.gis/filedriver/opendataset/)(AbstractPath) | データセットを開きます。 |
| [OpenDataset](../../aspose.gis/filedriver/opendataset/)(string) | データセットを開きます。 |
| virtual [OpenDataset](../../aspose.gis/filedriver/opendataset/)(AbstractPath, DriverOptions) | データセットを開きます。 |
| [OpenDataset](../../aspose.gis/filedriver/opendataset/)(string, DriverOptions) | データセットを開きます。 |
| [OpenLayer](../../aspose.gis/filedriver/openlayer/)(AbstractPath) | レイヤーを読み取り用に開きます。 |
| [OpenLayer](../../aspose.gis/filedriver/openlayer/)(string) | レイヤーを読み取り用に開きます。 |
| override [OpenLayer](../../aspose.gis.formats.geojsonseq/geojsonseqdriver/openlayer/#openlayer_1)(AbstractPath, DriverOptions) | レイヤーを読み取り用に開きます。 |
| [OpenLayer](../../aspose.gis.formats.geojsonseq/geojsonseqdriver/openlayer/#openlayer_2)(AbstractPath, GeoJsonSeqOptions) | レイヤーを読み取り用に開きます。 |
| [OpenLayer](../../aspose.gis/filedriver/openlayer/)(string, DriverOptions) | レイヤーを読み取り用に開きます。 |
| [OpenLayer](../../aspose.gis.formats.geojsonseq/geojsonseqdriver/openlayer/#openlayer_5)(string, GeoJsonSeqOptions) | レイヤーを読み取り用に開きます。 |
| override [SupportsSpatialReferenceSystem](../../aspose.gis.formats.geojsonseq/geojsonseqdriver/supportsspatialreferencesystem/)(SpatialReferenceSystem) | 指定された空間参照系がドライバでサポートされているかどうかを判定します。 |

### 関連項目

* class [FileDriver](../../aspose.gis/filedriver/)
* namespace [Aspose.Gis.Formats.GeoJsonSeq](../../aspose.gis.formats.geojsonseq/)
* assembly [Aspose.GIS](../../)


