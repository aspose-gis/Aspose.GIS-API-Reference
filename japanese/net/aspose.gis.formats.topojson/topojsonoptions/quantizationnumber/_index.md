---
title: "TopoJsonOptions.QuantizationNumber"
second_title: "Aspose.GIS for .NET API リファレンス"
description: "TopoJsonOptions プロパティ。出力 TopoJSON の座標を量子化し、弧をデルタエンコードするために使用する量子化番号を指定します"
type: docs
weight: 50
url: /ja/net/aspose.gis.formats.topojson/topojsonoptions/quantizationnumber/
---
## TopoJsonOptions.QuantizationNumber property

出力TopoJSONで座標を量子化し、弧をデルタエンコードするために使用する量子化数を指定します。

```csharp
public int? QuantizationNumber { get; set; }
```

### 例外

| 例外 | 条件 |
| --- | --- |
| ArgumentOutOfRangeException | 引数が 2 未満です。 |

## 備考

これは書き込みオプションであり、読み取りには影響しません。このオプションは [`Transform`](../transform/) と相互排他的です - この 2 つのオプションのうち `null` でないものは一つだけです。これが `null` でない場合、出力 TopoJSON の座標は指定された量子化番号で量子化され、弧はデルタエンコードされます。量子化番号は、結果として得られる量子化座標の各次元あたり表現可能な最大値の数を決定します。通常、10 のべき乗が選択されます。デフォルトは `null` です。

### 関連項目

* class [TopoJsonOptions](../)
* namespace [Aspose.Gis.Formats.TopoJson](../../topojsonoptions/)
* assembly [Aspose.GIS](../../../)


