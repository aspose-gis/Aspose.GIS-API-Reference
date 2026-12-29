---
title: "FileGdbOptions.XYTolerance"
second_title: "Aspose.GIS for .NET API リファレンス"
description: "FileGdbOptions プロパティ。X および Y のスナップ許容値"
type: docs
weight: 100
url: /ja/net/aspose.gis.formats.filegdb/filegdboptions/xytolerance/
---
## FileGdbOptions.XYTolerance property

X と Y のスナップ許容誤差。

```csharp
public double? XYTolerance { get; set; }
```

## 備考

これは作成オプションであり、読み取りや編集には影響しません。このパラメータは高度な ArcGIS 機能で使用されるスナップ許容値を制御します。Aspose.GIS の動作には影響しませんが、ArcGIS で使用できます。パラメータの単位は空間参照系の単位です。`null` に設定された場合、既定値が使用されます。既定値は空間参照系に依存し、地理系では 0.000000008983153 度、投影系では 0.001 メートル（値は空間参照系の単位に変換されます）となります。空間参照系が不明な場合、既定値は 0.001 です。

### 関連項目

* class [FileGdbOptions](../)
* namespace [Aspose.Gis.Formats.FileGdb](../../filegdboptions/)
* assembly [Aspose.GIS](../../../)


