---
title: "SpatialReferenceSystem.CreateLocal"
second_title: "Справочник API Aspose.GIS для .NET"
description: "Метод SpatialReferenceSystem. Создать локальную систему пространственных ссылок"
type: docs
weight: 370
url: /ru/net/aspose.gis.spatialreferencing/spatialreferencesystem/createlocal/
---
## SpatialReferenceSystem.CreateLocal method

Создать локальную пространственную систему координат.

```csharp
public static LocalSpatialReferenceSystem CreateLocal(string name, LocalDatum datum, Unit unit, 
    ICollection<Axis> axises, Identifier identifier = null)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| имя | String | Имя системы пространственных ссылок. |
| датум | LocalDatum | Datum, используемый в SRS. |
| единица | Единица | Единица измерения, используемая в SRS. |
| оси | ICollection`1 | Оси, используемые в SRS. Должны быть непустыми |
| идентификатор | Идентификатор | Идентификатор, который будет прикреплён к SRS. Прикрепление Идентификатора не изменит другие параметры SRS. От вас зависит обеспечить согласованность идентификатора и параметров SRS. |

### Возвращаемое значение

Новая локальная система пространственных ссылок.

### Исключения

| исключение | условие |
| --- | --- |
| InvalidOperationException | Должна быть как минимум одна ось. |
| InvalidOperationException | *axises* пустой. |
| ArgumentNullException | Любой аргумент, кроме *identifier*, равен null. |

### См. также

* class [LocalSpatialReferenceSystem](../../localspatialreferencesystem/)
* class [LocalDatum](../../localdatum/)
* class [Unit](../../unit/)
* class [Axis](../../axis/)
* class [Identifier](../../identifier/)
* class [SpatialReferenceSystem](../)
* namespace [Aspose.Gis.SpatialReferencing](../../spatialreferencesystem/)
* assembly [Aspose.GIS](../../../)


