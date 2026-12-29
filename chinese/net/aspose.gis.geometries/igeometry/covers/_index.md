---
title: "IGeometry.Covers"
second_title: "Aspose.GIS for .NET API 参考"
description: "IGeometry 方法。确定此几何体是否覆盖指定几何体"
type: docs
weight: 150
url: /zh/net/aspose.gis.geometries/igeometry/covers/
---
## IGeometry.Covers method

确定此几何体是否覆盖指定几何体。

```csharp
public bool Covers(IGeometry other)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 其他 | IGeometry | 一个几何体。 |

### 返回值

`true` 表示此几何对象“空间上覆盖”另一个几何对象。`false` 表示否则。

### 异常

| 异常 | 条件 |
| --- | --- |
| ArgumentNullException | 参数为 `null`。 |
| ArgumentException | 其中一个几何体无效，导致操作无法完成。 |
| ArgumentException | [`SpatialReferenceSystem`](../spatialreferencesystem/) 的几何体不等价。您可以使用 [`SpatialReferenceSystemTransformation`](../../../aspose.gis.spatialreferencing/spatialreferencesystemtransformation/) 将几何体转换为相同的空间参考系统。 |

## 备注

此方法根据 DE-9IM 交叉矩阵测试一个几何体是否覆盖另一个几何体。如果一个几何体包含另一个几何体的所有点，则前者覆盖后者。该方法类似于 [`SpatiallyContains`](../spatiallycontains/)，但更常返回 `true`，因为它不区分内部点和边界点。因此，如果几何体 A 位于几何体 B 的边界上，[`SpatiallyContains`](../spatiallycontains/) 返回 `false`，而此方法返回 `true`。此方法等价于：

```csharp
this.Relate(other, "T*****FF*") || this.Relate(other, "*T****FF*") || this.Relate(other, "***T**FF*) || this.Relate(other, "***T*FF*");
```

### 另见

* method [SpatiallyContains](../spatiallycontains/)
* method [CoveredBy](../coveredby/)
* interface [IGeometry](../)
* namespace [Aspose.Gis.Geometries](../../igeometry/)
* assembly [Aspose.GIS](../../../)


