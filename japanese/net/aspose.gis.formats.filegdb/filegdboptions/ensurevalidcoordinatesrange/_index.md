---
title: "FileGdbOptions.EnsureValidCoordinatesRange"
second_title: "Aspose.GIS for .NET API リファレンス"
description: "FileGdbOptions プロパティ。座標が有効な範囲にあるべきかどうか"
type: docs
weight: 30
url: /ja/net/aspose.gis.formats.filegdb/filegdboptions/ensurevalidcoordinatesrange/
---
## FileGdbOptions.EnsureValidCoordinatesRange property

座標が有効な範囲内であるかどうか。

```csharp
public bool EnsureValidCoordinatesRange { get; set; }
```

## 備考

これは作成オプションであり、読み取りや編集には影響しません。`true` に設定すると、有効範囲外の座標を書き込もうとした際に例外がスローされます。`false` に設定すると、そのような座標は黙って書き込まれます。有効範囲は [`CoordinatePrecisionGrid`](../coordinateprecisiongrid/) で定義されています。座標精度グリッドから有効範囲がどのように決定されるかについては、[`CoordinatePrecisionGrid`](../coordinateprecisiongrid/) のドキュメントを参照してください。既定は `false` です。

### 関連項目

* class [FileGdbOptions](../)
* namespace [Aspose.Gis.Formats.FileGdb](../../filegdboptions/)
* assembly [Aspose.GIS](../../../)


