---
title: "NumericFormat.RoundTrip"
second_title: "Aspose.GIS for .NET API 参考"
description: "NumericFormat 属性。将数值转换为字符串并尝试确保该字符串能够解析回相同的数值。"
type: docs
weight: 10
url: /zh/net/aspose.gis/numericformat/roundtrip/
---
## NumericFormat.RoundTrip property

转换并尝试确保被转换为字符串的数值能够解析回相同的数值。

```csharp
public static NumericFormat RoundTrip { get; }
```

## 备注

内部代码通过以下方式为 WKT 生成数值字符串：coordinate.ToString("R", CultureInfo.InvariantCulture)。

### 另见

* class [NumericFormat](../)
* namespace [Aspose.Gis](../../numericformat/)
* assembly [Aspose.GIS](../../../)


