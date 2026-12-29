---
title: "クラス RasterLayer"
second_title: "Aspose.GIS for .NET API リファレンス"
description: "Aspose.Gis.Raster.RasterLayer クラス。ラスタ レイヤーを表します"
type: docs
weight: 3830
url: /ja/net/aspose.gis.raster/rasterlayer/
---
## RasterLayer class

ラスタ レイヤーを表します。

```csharp
public abstract class RasterLayer : IDisposable
```

## プロパティ

| 名前 | 説明 |
| --- | --- |
| abstract [BandCount](../../aspose.gis.raster/rasterlayer/bandcount/) { get; } | ラスタ レイヤーのバンド数を取得します。 |
| [Bounds](../../aspose.gis.raster/rasterlayer/bounds/) { get; } | ラスタの境界を取得します。 |
| abstract [CellSize](../../aspose.gis.raster/rasterlayer/cellsize/) { get; } | ラスタのセルまたはピクセルサイズを取得します。 |
| abstract [Driver](../../aspose.gis.raster/rasterlayer/driver/) { get; } | このレイヤーをインスタンス化した [`Driver`](./driver/) を取得します。 |
| abstract [Height](../../aspose.gis.raster/rasterlayer/height/) { get; } | ラスタの高さ（ピクセル単位）を取得します。また、行数としても知られています。 |
| abstract [NoDataValues](../../aspose.gis.raster/rasterlayer/nodatavalues/) { get; } | ラスタの背景または「データなし」を表す値を取得します。 |
| abstract [SpatialReferenceSystem](../../aspose.gis.raster/rasterlayer/spatialreferencesystem/) { get; } | ラスタの空間参照系を取得します。未知の場合は `null` になる可能性があります。 |
| abstract [UpperLeftX](../../aspose.gis.raster/rasterlayer/upperleftx/) { get; } | ラスタの左上隅の x 座標を取得します。 |
| abstract [UpperLeftY](../../aspose.gis.raster/rasterlayer/upperlefty/) { get; } | ラスタの左上隅の y 座標を取得します。 |
| abstract [Width](../../aspose.gis.raster/rasterlayer/width/) { get; } | ラスタの幅（ピクセル単位）を取得します。また、列数としても知られています。 |

## メソッド

| 名前 | 説明 |
| --- | --- |
| [Crop](../../aspose.gis.raster/rasterlayer/crop/#crop_1)(double[]) | バンド マスクを使用してラスタ レイヤーをクロップします)。 |
| [Crop](../../aspose.gis.raster/rasterlayer/crop/#crop)(IGeometry, double[]) | シェイプ フォーム（およびバンド マスク）を使用してラスタ レイヤーをクロップします。 |
| [Dispose](../../aspose.gis.raster/rasterlayer/dispose/)() | `RasterLayer` が使用するリソースを解放します。 |
| abstract [GetBand](../../aspose.gis.raster/rasterlayer/getband/)(int) | 指定されたインデックスでバンドを取得します。 |
| virtual [GetExtent](../../aspose.gis.raster/rasterlayer/getextent/)() | このレイヤーの空間範囲を計算します。 |
| [GetSpatialPoint](../../aspose.gis.raster/rasterlayer/getspatialpoint/)(int, int) | 指定された列と行を空間座標に変換します。 |
| [GetStatistics](../../aspose.gis.raster/rasterlayer/getstatistics/)(int, bool) | カウント、合計、平均、最小、最大からなる要約統計量を計算します。 |
| [GetValues](../../aspose.gis.raster/rasterlayer/getvalues/)(int, int) | 指定されたセルの値を読み取ります。 |
| [GetValuesDump](../../aspose.gis.raster/rasterlayer/getvaluesdump/)(RasterRect) | 指定されたブロックの値を 1 次元配列として読み取ります。 |
| [GetValuesOnExpression](../../aspose.gis.raster/rasterlayer/getvaluesonexpression/)(RasterRect, RasterReadExpression) | 式内でバンド値を読み取り、処理します。 |
| override [ToString](../../aspose.gis.raster/rasterlayer/tostring/)() | 現在のオブジェクトを表す文字列を返します。 |
| [Warp](../../aspose.gis.raster/rasterlayer/warp/)(WarpOptions) | ラスタ レイヤーを別のものにワープします。 |

### 関連項目

* namespace [Aspose.Gis.Raster](../../aspose.gis.raster/)
* assembly [Aspose.GIS](../../)


