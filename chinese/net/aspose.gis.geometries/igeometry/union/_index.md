---
title: "IGeometry.Union"
second_title: "Aspose.GIS for .NET API 参考"
description: "IGeometry 方法。将此几何体与指定几何体合并。"
type: docs
weight: 370
url: /zh/net/aspose.gis.geometries/igeometry/union/
---
## IGeometry.Union method

合并此几何体与指定几何体。

```csharp
public IGeometry Union(IGeometry other)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 其他 | IGeometry | 用于合并的几何。 |

### 返回值

表示此几何与参数的并集的几何。结果几何包含出现在此几何或参数中的点集。

### 异常

| 异常 | 条件 |
| --- | --- |
| ArgumentNullException | *other* 为 `null`。 |
| ArgumentException | 其中一个几何体无效，导致操作无法完成。 |
| ArgumentException | [`SpatialReferenceSystem`](../spatialreferencesystem/) 的几何体不等价。您可以使用 [`SpatialReferenceSystemTransformation`](../../../aspose.gis.spatialreferencing/spatialreferencesystemtransformation/) 将几何体转换为相同的空间参考系统。 |

### 另见

* interface [IGeometry](../)
* namespace [Aspose.Gis.Geometries](../../igeometry/)
* assembly [Aspose.GIS](../../../)


