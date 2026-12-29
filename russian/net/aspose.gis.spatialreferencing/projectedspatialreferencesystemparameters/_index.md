---
title: "Класс ProjectedSpatialReferenceSystemParameters"
second_title: "Справочник API Aspose.GIS для .NET"
description: "Aspose.Gis.SpatialReferencing.ProjectedSpatialReferenceSystemParameters класс. Параметры для создания проецируемой СРС. Некоторые параметры имеют значения по умолчанию. Некоторые параметры имеют разумные значения по умолчанию, поэтому вам не нужно назначать только их. Если вы назначите null этим параметрам, будет использовано значение по умолчанию. ProjectionMethodName и Base не имеют значений по умолчанию, вам нужно задать ненулевое значение для этих свойств."
type: docs
weight: 4680
url: /ru/net/aspose.gis.spatialreferencing/projectedspatialreferencesystemparameters/
---
## ProjectedSpatialReferenceSystemParameters class

Параметры для создания проецируемой СРС. Некоторые параметры имеют значения по умолчанию. Некоторые параметры имеют разумные значения по умолчанию, поэтому вам не нужно назначать только их. Если вы назначите `null` этим параметрам, будет использовано значение по умолчанию. [`ProjectionMethodName`](./projectionmethodname/) и [`Base`](./base/) не имеют значений по умолчанию — вам нужно задать ненулевое значение для этих свойств.

```csharp
public class ProjectedSpatialReferenceSystemParameters
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [ProjectedSpatialReferenceSystemParameters](projectedspatialreferencesystemparameters/)() | Создаёт новый экземпляр. |

## Свойства

| Имя | Описание |
| --- | --- |
| [AxisesOrder](../../aspose.gis.spatialreferencing/projectedspatialreferencesystemparameters/axisesorder/) { get; set; } | Порядок осей. По умолчанию XY. |
| [Base](../../aspose.gis.spatialreferencing/projectedspatialreferencesystemparameters/base/) { get; set; } | Базовая географическая СРС (СРС, к которой применяется проекция). Вы ДОЛЖНЫ установить это свойство в ненулевое значение, чтобы создать корректную СРС, у этого свойства нет значения по умолчанию. |
| [LinearUnit](../../aspose.gis.spatialreferencing/projectedspatialreferencesystemparameters/linearunit/) { get; set; } | Единицы, используемые в этой СРС. По умолчанию — [`Meter`](../unit/meter/). |
| [Name](../../aspose.gis.spatialreferencing/projectedspatialreferencesystemparameters/name/) { get; set; } | Имя проецируемой СРС. По умолчанию — "Unnamed". |
| [ProjectionMethodIdentifier](../../aspose.gis.spatialreferencing/projectedspatialreferencesystemparameters/projectionmethodidentifier/) { get; set; } | Идентификатор метода проекции. Нет значения по умолчанию, вы можете установить этот параметр в ненулевое значение, если хотите привязать идентификатор к проекции. Если вы сделаете это, вам следует убедиться, что идентификатор соответствует имени метода проекции (имя метода проекции не изменится при установке этого свойства). |
| [ProjectionMethodName](../../aspose.gis.spatialreferencing/projectedspatialreferencesystemparameters/projectionmethodname/) { get; set; } | Имя метода проекции. Нет значения по умолчанию, и вы ДОЛЖНЫ установить этот параметр в ненулевое значение, поскольку проецируемая СРС без имени проекции бесполезна. |
| [XAxis](../../aspose.gis.spatialreferencing/projectedspatialreferencesystemparameters/xaxis/) { get; set; } | Ось, описывающая измерение X (горизонтальное). По умолчанию — ось, направленная на восток. |
| [YAxis](../../aspose.gis.spatialreferencing/projectedspatialreferencesystemparameters/yaxis/) { get; set; } | Ось, описывающая измерение Y (вертикальное). По умолчанию — ось, направленная на север. |

## Методы

| Имя | Описание |
| --- | --- |
| [AddProjectionParameter](../../aspose.gis.spatialreferencing/projectedspatialreferencesystemparameters/addprojectionparameter/)(string, double) | Добавляет параметр проекции в эту СРС. Если параметр с таким именем уже был добавлен — обновите его. |
| [GetProjectionParameter](../../aspose.gis.spatialreferencing/projectedspatialreferencesystemparameters/getprojectionparameter/)(string) | Получает параметр проекции с указанным именем. |

### См. также

* namespace [Aspose.Gis.SpatialReferencing](../../aspose.gis.spatialreferencing/)
* assembly [Aspose.GIS](../../)


