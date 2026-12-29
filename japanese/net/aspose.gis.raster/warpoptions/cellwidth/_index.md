---
title: "WarpOptions.CellWidth"
second_title: "Aspose.GIS for .NET API リファレンス"
description: "WarpOptions プロパティ。対象のジオリファレンス単位でラスタセルの新しい幅を指定します。値が 0 に設定されている場合、CellWidth は自動的に計算されます。既定値は 0 です。"
type: docs
weight: 30
url: /ja/net/aspose.gis.raster/warpoptions/cellwidth/
---
## WarpOptions.CellWidth property

ラスタセルの新しい幅を（対象のジオリファレンス単位で）指定します。値が 0 に設定されている場合、`CellWidth` は自動的に計算されます。既定値は "0" です。

```csharp
public double CellWidth { get; set; }
```

## 備考

セル幅が 0 に設定されている場合、元のセル幅から取得するか、[`Width`](../width/) から計算されます。`CellWidth` は [`Width`](../width/) と併用できないことに注意してください。

### 関連項目

* class [WarpOptions](../)
* namespace [Aspose.Gis.Raster](../../warpoptions/)
* assembly [Aspose.GIS](../../../)


