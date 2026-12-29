---
title: "SpatialReferenceSystem.CreateProjected"
second_title: "Справочник API Aspose.GIS для .NET"
description: "Метод SpatialReferenceSystem. Создать проецированную SRS из пользовательских параметров"
type: docs
weight: 380
url: /ru/net/aspose.gis.spatialreferencing/spatialreferencesystem/createprojected/
---
## SpatialReferenceSystem.CreateProjected method

Создать проекционную SRS из пользовательских параметров.

```csharp
public static ProjectedSpatialReferenceSystem CreateProjected(
    ProjectedSpatialReferenceSystemParameters parameters, Identifier identifier = null)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| параметры | ProjectedSpatialReferenceSystemParameters | Параметры для создания. |
| идентификатор | Идентификатор | Идентификатор, который будет прикреплён к SRS. Прикрепление Идентификатора не изменит другие параметры SRS. От вас зависит обеспечить согласованность идентификатора и параметров SRS. |

### Возвращаемое значение

Новая проецированная SRS.

### Исключения

| исключение | условие |
| --- | --- |
| InvalidOperationException | Базовая SRS в параметрах имеет значение `null`. Метод проекции в параметрах имеет значение `null`. |

### См. также

* class [ProjectedSpatialReferenceSystem](../../projectedspatialreferencesystem/)
* class [ProjectedSpatialReferenceSystemParameters](../../projectedspatialreferencesystemparameters/)
* class [Identifier](../../identifier/)
* class [SpatialReferenceSystem](../)
* namespace [Aspose.Gis.SpatialReferencing](../../spatialreferencesystem/)
* assembly [Aspose.GIS](../../../)


