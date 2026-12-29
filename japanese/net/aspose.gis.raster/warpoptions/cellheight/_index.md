---
title: "WarpOptions.CellHeight"
second_title: "Aspose.GIS for .NET API リファレンス"
description: "WarpOptions プロパティ。対象のジオリファレンス単位でラスタセルの新しい高さを指定します。値が 0 に設定されている場合、CellHeight は自動的に計算されます。既定値は 0 です。"
type: docs
weight: 20
url: /ja/net/aspose.gis.raster/warpoptions/cellheight/
---
## WarpOptions.CellHeight property

ラスタセルの新しい高さを（対象のジオリファレンス単位で）指定します。値が 0 に設定されている場合、`CellHeight` は自動的に計算されます。既定値は "0" です。

```csharp
public double CellHeight { get; set; }
```

## 備考

セルの高さが 0 に設定されている場合、元のセル高さから取得するか、[`Height`](../height/) から計算されます。`CellHeight` は [`Height`](../height/) と併用できないことに注意してください。

### 関連項目

* class [WarpOptions](../)
* namespace [Aspose.Gis.Raster](../../warpoptions/)
* assembly [Aspose.GIS](../../../)


