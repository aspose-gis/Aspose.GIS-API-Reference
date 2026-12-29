---
title: "FileDriver.SupportsSpatialReferenceSystem"
second_title: "Aspose.GIS for .NET API 参考"
description: "FileDriver 方法。确定指定的空间参考系统是否受驱动程序支持。`null` 被视为任何驱动程序都支持。"
type: docs
weight: 100
url: /zh/net/aspose.gis/filedriver/supportsspatialreferencesystem/
---
## FileDriver.SupportsSpatialReferenceSystem method

确定指定的空间参考系统是否受驱动程序支持。

```csharp
public abstract bool SupportsSpatialReferenceSystem(SpatialReferenceSystem spatialReferenceSystem)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| spatialReferenceSystem | SpatialReferenceSystem | 空间参考系统。 |

### 返回值

如果空间参考系统不受支持，并且您将其传递给 [`CreateLayer`](../createlayer/) 方法，将抛出 NotSupportedException。

## 备注

FileDriver.CanOpenDatasets

### 另见

* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)


