---
title: "WarpOptions.Width"
second_title: "Aspose.GIS for .NET API リファレンス"
description: "WarpOptions プロパティ。出力ラスタの幅をピクセルと列で指定します。値が 0 に設定されている場合、幅は自動的に計算されます。既定値は 0 です。"
type: docs
weight: 80
url: /ja/net/aspose.gis.raster/warpoptions/width/
---
## WarpOptions.Width property

出力ラスタの幅（ピクセル数および列数）を指定します。値が 0 に設定された場合、幅は自動的に計算されます。デフォルト値は "0" です。

```csharp
public int Width { get; set; }
```

## 備考

幅が 0 に設定されている場合、元の幅から取得するか、[`CellWidth`](../cellwidth/) から計算されます。`Width` は [`CellWidth`](../cellwidth/) と併用できないことに注意してください。

### 関連項目

* class [WarpOptions](../)
* namespace [Aspose.Gis.Raster](../../warpoptions/)
* assembly [Aspose.GIS](../../../)


