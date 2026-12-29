---
title: "クラス WarpOptions"
second_title: "Aspose.GIS for .NET API リファレンス"
description: "Aspose.Gis.Raster.WarpOptions クラス。ラスタのワーピングに関するオプションです。"
type: docs
weight: 3870
url: /ja/net/aspose.gis.raster/warpoptions/
---
## WarpOptions class

ラスタ ワーピングのオプション。

```csharp
public class WarpOptions
```

## コンストラクタ

| 名前 | 説明 |
| --- | --- |
| [WarpOptions](warpoptions/)() | デフォルトコンストラクタです。 |

## プロパティ

| 名前 | 説明 |
| --- | --- |
| [CellHeight](../../aspose.gis.raster/warpoptions/cellheight/) { get; set; } | ラスタセルの新しい高さ（対象のジオリファレンス単位）を指定します。値が 0 に設定された場合、[`CellHeight`](./cellheight/) は自動的に計算されます。デフォルト値は "0" です。 |
| [CellWidth](../../aspose.gis.raster/warpoptions/cellwidth/) { get; set; } | ラスタセルの新しい幅（対象のジオリファレンス単位）を指定します。値が 0 に設定された場合、[`CellWidth`](./cellwidth/) は自動的に計算されます。デフォルト値は "0" です。 |
| [DefaultSpatialReferenceSystem](../../aspose.gis.raster/warpoptions/defaultspatialreferencesystem/) { get; set; } | ソースの空間参照が欠落している場合の値を指定します。 |
| [Height](../../aspose.gis.raster/warpoptions/height/) { get; set; } | 出力ラスタの高さ（ピクセルと列）を指定します。値が 0 に設定された場合、高さは自動的に計算されます。デフォルト値は "0" です。 |
| [TargetExtent](../../aspose.gis.raster/warpoptions/targetextent/) { get; set; } | ラスタレイヤーのワープ対象の境界を指定します。`null` に設定された場合、ワープ中にラスタのすべてのセルを含むように範囲が計算されます。 |
| [TargetSpatialReferenceSystem](../../aspose.gis.raster/warpoptions/targetspatialreferencesystem/) { get; set; } | 対象の空間参照を指定します。`null` に設定された場合、デフォルトまたはソースの空間参照が使用されます。 |
| [Width](../../aspose.gis.raster/warpoptions/width/) { get; set; } | 出力ラスタの幅（ピクセル数および列数）を指定します。値が 0 に設定された場合、幅は自動的に計算されます。デフォルト値は "0" です。 |

### 関連項目

* namespace [Aspose.Gis.Raster](../../aspose.gis.raster/)
* assembly [Aspose.GIS](../../)


