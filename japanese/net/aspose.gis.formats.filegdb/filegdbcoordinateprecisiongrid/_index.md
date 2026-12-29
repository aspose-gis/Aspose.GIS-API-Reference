---
title: "クラス FileGdbCoordinatePrecisionGrid"
second_title: "Aspose.GIS for .NET API リファレンス"
description: "Aspose.Gis.Formats.FileGdb.FileGdbCoordinatePrecisionGrid クラス。FileGDB レイヤー内の座標精度グリッド。"
type: docs
weight: 1840
url: /ja/net/aspose.gis.formats.filegdb/filegdbcoordinateprecisiongrid/
---
## FileGdbCoordinatePrecisionGrid class

FileGDB レイヤー内の座標精度グリッド。

```csharp
public sealed class FileGdbCoordinatePrecisionGrid
```

## コンストラクタ

| 名前 | 説明 |
| --- | --- |
| [FileGdbCoordinatePrecisionGrid](filegdbcoordinateprecisiongrid/)() | デフォルトコンストラクタです。 |

## プロパティ

| 名前 | 説明 |
| --- | --- |
| [MOrigin](../../aspose.gis.formats.filegdb/filegdbcoordinateprecisiongrid/morigin/) { get; set; } | M 座標の原点を取得または設定します。`null` に設定された場合、既定が使用されます。 |
| [MScale](../../aspose.gis.formats.filegdb/filegdbcoordinateprecisiongrid/mscale/) { get; set; } | M 座標のスケールを取得または設定します。`null` に設定された場合、既定が使用されます。 |
| [XOrigin](../../aspose.gis.formats.filegdb/filegdbcoordinateprecisiongrid/xorigin/) { get; set; } | X座標の原点を取得または設定します。`null`に設定した場合、デフォルトが使用されます。 |
| [XYScale](../../aspose.gis.formats.filegdb/filegdbcoordinateprecisiongrid/xyscale/) { get; set; } | X座標とY座標のスケールを取得または設定します。`null`に設定した場合、デフォルトが使用されます。 |
| [YOrigin](../../aspose.gis.formats.filegdb/filegdbcoordinateprecisiongrid/yorigin/) { get; set; } | Y座標の原点を取得または設定します。`null`に設定した場合、デフォルトが使用されます。 |
| [ZOrigin](../../aspose.gis.formats.filegdb/filegdbcoordinateprecisiongrid/zorigin/) { get; set; } | Z座標の原点を取得または設定します。`null`に設定した場合、デフォルトが使用されます。 |
| [ZScale](../../aspose.gis.formats.filegdb/filegdbcoordinateprecisiongrid/zscale/) { get; set; } | Z座標のスケールを取得または設定します。`null`に設定した場合、デフォルトが使用されます。 |

## メソッド

| 名前 | 説明 |
| --- | --- |
| static [CreateFromRectangle](../../aspose.gis.formats.filegdb/filegdbcoordinateprecisiongrid/createfromrectangle/)(IPoint, IPoint) | `FileGdbCoordinatePrecisionGrid` を新規作成し、矩形内のすべての値が表現可能になるようにします。 |

## 備考

座標精度グリッドは、FileGDB レイヤーにおける座標の有効領域と解像度を定義します。Origin は空間内の座標精度グリッドへのパスを定義します。Scale は解像度を定義します（スケールが大きいほど、より精密な値が書き込まれます）。精度グリッドは座標の有効な値範囲を指定します：

```csharp
XMin = XOrigin
YMin = YOrigin
ZMin = ZOrigin
MMin = MOrigin
XMax = XOrigin + 9e+15 / XYScale
YMax = YOrigin + 9e+15 / XYScale
ZMax = ZOrigin + 9e+15 / ZScale
MMax = MOrigin + 9e+15 / MScale
```

[`VectorLayer`](../../aspose.gis/vectorlayer/) のすべての座標はこの範囲内でなければなりません。範囲外の座標は後で読み取りエラーの原因となり、ArcGIS で誤って処理される可能性があります。プロパティを指定しない場合（`null` のままにする）、デフォルト値が使用されます。デフォルト値は [`VectorLayer`](../../aspose.gis/vectorlayer/) の [`SpatialReferenceSystem`](../../aspose.gis.spatialreferencing/spatialreferencesystem/) に依存します。地理的な [`SpatialReferenceSystem`](../../aspose.gis.spatialreferencing/spatialreferencesystem/) のデフォルトは次のとおりです：

```csharp
XOrigin = -400
YOrigin = -400
ZOrigin = -1e5
MOrigin = -1e5
XYScale = 1e9
ZScale  = 1 / ZTolerance * 10
MScale  = 1 / MTolerance * 10
```

投影された [`SpatialReferenceSystem`](../../aspose.gis.spatialreferencing/spatialreferencesystem/) のデフォルトは次のとおりです：

```csharp
XOrigin = -2147483647
YOrigin = -2147483647
ZOrigin = -1e5
MOrigin = -1e5
XYScale = 1 / XYTolerance * 10
ZScale  = 1 / ZTolerance  * 10
MScale  = 1 / MTolerance  * 10
```

`XYTolerance`、`ZTolerance`、`MTolerance` は [`FileGdbOptions`](../filegdboptions/) の値です。

### 関連項目

* namespace [Aspose.Gis.Formats.FileGdb](../../aspose.gis.formats.filegdb/)
* assembly [Aspose.GIS](../../)


