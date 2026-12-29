---
title: "TopoJsonOptions.Transform"
second_title: "Aspose.GIS for .NET API リファレンス"
description: "TopoJsonOptions プロパティ。出力 TopoJSON の座標を量子化し、弧をデルタエンコードするために使用する変換オブジェクトを指定します"
type: docs
weight: 60
url: /ja/net/aspose.gis.formats.topojson/topojsonoptions/transform/
---
## TopoJsonOptions.Transform property

出力TopoJSONで座標を量子化し、弧をデルタエンコードするために使用する変換オブジェクトを指定します。

```csharp
public TopoJsonTransform Transform { get; set; }
```

## 備考

これは書き込みオプションであり、読み取りには影響しません。このオプションは [`QuantizationNumber`](../quantizationnumber/) と相互排他的です - この 2 つのオプションのうち `null` でないものは一つだけです。これが `null` でない場合、出力 TopoJSON の座標は指定された変換オブジェクトで量子化され、弧はデルタエンコードされます。変換オブジェクトの詳細については TopoJSON 仕様を参照してください。デフォルトは `null` です。

### 関連項目

* class [TopoJsonTransform](../../topojsontransform/)
* class [TopoJsonOptions](../)
* namespace [Aspose.Gis.Formats.TopoJson](../../topojsonoptions/)
* assembly [Aspose.GIS](../../../)


