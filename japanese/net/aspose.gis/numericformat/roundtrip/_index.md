---
title: "NumericFormat.RoundTrip"
second_title: "Aspose.GIS for .NET API リファレンス"
description: "NumericFormat プロパティ。数値を文字列に変換した後、同じ数値に再解析できるように変換し、保証しようとします。"
type: docs
weight: 10
url: /ja/net/aspose.gis/numericformat/roundtrip/
---
## NumericFormat.RoundTrip property

数値を文字列に変換した後、同じ数値に再解析できるように変換し、保証しようとします。

```csharp
public static NumericFormat RoundTrip { get; }
```

## 備考

内部ではコードが WKT 用の数値文字列を次の方法で生成しています: coordinate.ToString("R", CultureInfo.InvariantCulture) の決定。

### 関連項目

* class [NumericFormat](../)
* namespace [Aspose.Gis](../../numericformat/)
* assembly [Aspose.GIS](../../../)


