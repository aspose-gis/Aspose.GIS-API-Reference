---
title: "VectorLayer.ReplaceAt"
second_title: "Aspose.GIS for .NET API 参考"
description: "VectorLayer 方法。 在指定索引处替换 Feature。"
type: docs
weight: 190
url: /zh/net/aspose.gis/vectorlayer/replaceat/
---
## VectorLayer.ReplaceAt method

在指定索引处替换[`Feature`](../../feature/)。

```csharp
public virtual void ReplaceAt(int index, Feature feature)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 索引 | Int32 | Feature 的索引。 |
| feature | Feature | 要设置的要素。 |

### 异常

| 异常 | 条件 |
| --- | --- |
| InvalidOperationException | 如果图层不可编辑，则抛出。 |
| ArgumentOutOfRangeException | 索引超出范围。 |
| IOException | 发生了 I/O 错误。 |

### 另见

* class [Feature](../../feature/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)


