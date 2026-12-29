---
title: "SpatialReferenceSystem.CreateTransformationTo"
second_title: "Справочник API Aspose.GIS для .NET"
description: "Метод SpatialReferenceSystem. Создаёт преобразование от этой SpatialReferenceSystem к другой SpatialReferenceSystem"
type: docs
weight: 180
url: /ru/net/aspose.gis.spatialreferencing/spatialreferencesystem/createtransformationto/
---
## SpatialReferenceSystem.CreateTransformationTo method

Создаёт преобразование из этой `SpatialReferenceSystem` в другую `SpatialReferenceSystem`.

```csharp
public SpatialReferenceSystemTransformation CreateTransformationTo(SpatialReferenceSystem targetSrs)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| targetSrs | SpatialReferenceSystem | Другая `SpatialReferenceSystem`. |

### Возвращаемое значение

Преобразование от этой `SpatialReferenceSystem` к другой `SpatialReferenceSystem`.

### Исключения

| исключение | условие |
| --- | --- |
| NotSupportedException | Преобразование между этой `SpatialReferenceSystem` и аргументом не поддерживается. Это может произойти, если одна из проекций не поддерживается, или одна из систем является [`VerticalSpatialReferenceSystem`](../../verticalspatialreferencesystem/) или [`LocalSpatialReferenceSystem`](../../localspatialreferencesystem/). |
| [TransformationException](../../transformationexception/) | Не удалось создать преобразование из‑за неверных параметров внутри `SpatialReferenceSystem`. |

### См. также

* method [TryCreateTransformationTo](../trycreatetransformationto/)
* class [SpatialReferenceSystemTransformation](../../spatialreferencesystemtransformation/)
* class [SpatialReferenceSystem](../)
* namespace [Aspose.Gis.SpatialReferencing](../../spatialreferencesystem/)
* assembly [Aspose.GIS](../../../)


