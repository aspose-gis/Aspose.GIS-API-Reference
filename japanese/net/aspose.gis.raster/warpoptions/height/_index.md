---
title: "WarpOptions.Height"
second_title: "Aspose.GIS for .NET API リファレンス"
description: "WarpOptions プロパティ。出力ラスタの高さをピクセルと列で指定します。値が 0 に設定されている場合、高さは自動的に計算されます。既定値は 0 です。"
type: docs
weight: 50
url: /ja/net/aspose.gis.raster/warpoptions/height/
---
## WarpOptions.Height property

出力ラスタの高さ（ピクセルと列）を指定します。値が 0 に設定された場合、高さは自動的に計算されます。デフォルト値は "0" です。

```csharp
public int Height { get; set; }
```

## 備考

高さが 0 に設定されている場合、元の高さから取得するか、[`CellHeight`](../cellheight/) から計算されます。`Height` は [`CellHeight`](../cellheight/) と併用できないことに注意してください。

### 関連項目

* class [WarpOptions](../)
* namespace [Aspose.Gis.Raster](../../warpoptions/)
* assembly [Aspose.GIS](../../../)


