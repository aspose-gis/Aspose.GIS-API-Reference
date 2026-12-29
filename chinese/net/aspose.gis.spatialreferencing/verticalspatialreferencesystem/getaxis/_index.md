---
title: "VerticalSpatialReferenceSystem.GetAxis"
second_title: "Aspose.GIS for .NET API 参考"
description: "VerticalSpatialReferenceSystem 方法。获取描述维度的轴"
type: docs
weight: 100
url: /zh/net/aspose.gis.spatialreferencing/verticalspatialreferencesystem/getaxis/
---
## VerticalSpatialReferenceSystem.GetAxis method

获取 [`Axis`](../../axis/) 描述维度的轴。

```csharp
public override Axis GetAxis(int dimension)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| dimension | Int32 | 维度的数量。 |

### 返回值

描述维度的轴。

### 异常

| 异常 | 条件 |
| --- | --- |
| ArgumentOutOfRangeException | *dimension* 小于 0 或大于或等于 [`DimensionsCount`](../dimensionscount/)。 |

### 另见

* class [Axis](../../axis/)
* class [VerticalSpatialReferenceSystem](../)
* namespace [Aspose.Gis.SpatialReferencing](../../verticalspatialreferencesystem/)
* assembly [Aspose.GIS](../../../)


