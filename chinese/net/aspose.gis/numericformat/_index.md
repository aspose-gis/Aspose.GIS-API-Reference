---
title: "类 NumericFormat"
second_title: "Aspose.GIS for .NET API 参考"
description: "Aspose.Gis.NumericFormat 类。NumericFormat 用于在文本中格式化常见数值类型"
type: docs
weight: 3440
url: /zh/net/aspose.gis/numericformat/
---
## NumericFormat class

`NumericFormat` 用于在文本中格式化常见数值类型。

```csharp
public abstract class NumericFormat
```

## 属性

| 名称 | 描述 |
| --- | --- |
| static [RoundTrip](../../aspose.gis/numericformat/roundtrip/) { get; } | 转换并尝试确保被转换为字符串的数值能够解析回相同的数值。 |

## 方法

| 名称 | 描述 |
| --- | --- |
| static [Flat](../../aspose.gis/numericformat/flat/)(int) | 将数字转换为固定点文本，且不使用科学计数法。 |
| static [General](../../aspose.gis/numericformat/general/)(int) | 根据数字的类型以及是否存在精度说明符，将数字转换为固定点或科学计数法中更紧凑的形式。推荐使用。 |

## 备注

`NumericFormat` 有三种类型：General - 固定点或科学计数法。某些位数是有效的。RoundTrip - 固定点或科学计数法。最多位数是有效的。Flat - 固定点计数法。某些位数是有效的。  可以通过 [`IGeometry`](../../aspose.gis.geometries/igeometry/) 的 [`AsText`](../../aspose.gis.geometries/igeometry/astext/) 将 `NumericFormat` 设置为，以在将几何体转换为其 Well-Known Text（WKT）表示时指定数值格式。

### 另见

* namespace [Aspose.Gis](../../aspose.gis/)
* assembly [Aspose.GIS](../../)


