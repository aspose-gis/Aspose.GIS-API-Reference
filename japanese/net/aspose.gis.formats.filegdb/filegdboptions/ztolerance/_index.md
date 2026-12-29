---
title: "FileGdbOptions.ZTolerance"
second_title: "Aspose.GIS for .NET API リファレンス"
description: "FileGdbOptions プロパティ。Z スナップ許容値"
type: docs
weight: 110
url: /ja/net/aspose.gis.formats.filegdb/filegdboptions/ztolerance/
---
## FileGdbOptions.ZTolerance property

Z のスナップ許容誤差。

```csharp
public double? ZTolerance { get; set; }
```

## 備考

これは作成オプションであり、読み取りや編集には影響しません。このパラメータは高度な ArcGIS 機能で使用されるスナップ許容値を制御します。Aspose.GIS の動作には影響せず、ArcGIS で使用できます。パラメータの単位は空間参照系の単位です。`null` に設定された場合、既定値が使用されます。空間参照系が不明または3次元未満の場合、既定は 0.001 です。空間参照系が3次元の場合、既定は 0.001 メートルを第3次元の単位に変換した値です。

### 関連項目

* class [FileGdbOptions](../)
* namespace [Aspose.Gis.Formats.FileGdb](../../filegdboptions/)
* assembly [Aspose.GIS](../../../)


