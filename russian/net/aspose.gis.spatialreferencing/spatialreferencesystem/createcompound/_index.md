---
title: "SpatialReferenceSystem.CreateCompound"
second_title: "Справочник API Aspose.GIS для .NET"
description: "Метод SpatialReferenceSystem. Создать составной SRS"
type: docs
weight: 340
url: /ru/net/aspose.gis.spatialreferencing/spatialreferencesystem/createcompound/
---
## SpatialReferenceSystem.CreateCompound method

Создать составную SRS.

```csharp
public static CompoundSpatialReferenceSystem CreateCompound(string name, 
    SpatialReferenceSystem head, SpatialReferenceSystem tail, Identifier identifier = null)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| имя | String | Имя нового SRS. |
| head | SpatialReferenceSystem | Head SRS нового SRS. |
| tail | SpatialReferenceSystem | Tail SRS нового SRS. |
| идентификатор | Идентификатор | Идентификатор, который будет прикреплён к SRS. Прикрепление Идентификатора не изменит другие параметры SRS. От вас зависит обеспечить согласованность идентификатора и параметров SRS. |

### Возвращаемое значение

Новый составной SRS.

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentNullException | Любой аргумент, кроме *identifier*, имеет значение `null`. |
| InvalidOperationException | *head* или *tail* являются составными SRS. |

### См. также

* class [CompoundSpatialReferenceSystem](../../compoundspatialreferencesystem/)
* class [Identifier](../../identifier/)
* class [SpatialReferenceSystem](../)
* namespace [Aspose.Gis.SpatialReferencing](../../spatialreferencesystem/)
* assembly [Aspose.GIS](../../../)


