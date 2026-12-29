---
title: "DriverOptions.LinearizationTolerance"
second_title: "Aspose.GIS for .NET API 参考"
description: "DriverOptions 属性。用于线性化曲线几何体的容差"
type: docs
weight: 50
url: /zh/net/aspose.gis/driveroptions/linearizationtolerance/
---
## DriverOptions.LinearizationTolerance property

用于线性化曲线几何体的容差。

```csharp
public double LinearizationTolerance { get; set; }
```

### Property Value

在添加几何体之前，传递给[`ToLinearGeometry`](../../../aspose.gis.geometries/geometry/tolineargeometry/)的容差。

## 备注

这是创建选项——不影响打开。如果驱动程序不支持非线性几何体，它们会自动被线性化。此属性指定传递给用于线性化的[`ToLinearGeometry`](../../../aspose.gis.geometries/geometry/tolineargeometry/)方法的参数。

### 另见

* class [DriverOptions](../)
* namespace [Aspose.Gis](../../driveroptions/)
* assembly [Aspose.GIS](../../../)


