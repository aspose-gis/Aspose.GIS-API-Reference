---
title: "FileGdbCoordinatePrecisionGrid.XYScale"
second_title: "Aspose.GIS for .NET API リファレンス"
description: "FileGdbCoordinatePrecisionGrid プロパティ。X および Y 座標のスケールを取得または設定します。null に設定された場合はデフォルトが使用されます。"
type: docs
weight: 60
url: /ja/net/aspose.gis.formats.filegdb/filegdbcoordinateprecisiongrid/xyscale/
---
## FileGdbCoordinatePrecisionGrid.XYScale property

X座標とY座標のスケールを取得または設定します。`null`に設定した場合、デフォルトが使用されます。

```csharp
public double? XYScale { get; set; }
```

### 例外

| 例外 | 条件 |
| --- | --- |
| ArgumentOutOfRangeException | 引数が正の数ではありません。 |

## 備考

デフォルト値は、地理的な [`SpatialReferenceSystem`](../../../aspose.gis.spatialreferencing/spatialreferencesystem/) を持つ [`VectorLayer`](../../../aspose.gis/vectorlayer/) に対して `1e9`、投影された [`SpatialReferenceSystem`](../../../aspose.gis.spatialreferencing/spatialreferencesystem/) を持つ [`VectorLayer`](../../../aspose.gis/vectorlayer/) に対して `XYScale = 1 / XYTolerance * 10` です。

### 関連項目

* class [FileGdbCoordinatePrecisionGrid](../)
* namespace [Aspose.Gis.Formats.FileGdb](../../filegdbcoordinateprecisiongrid/)
* assembly [Aspose.GIS](../../../)


