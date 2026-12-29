---
title: "SpatialReferenceSystemTransformation.SpatialReferenceSystemTransformation"
second_title: "Справочник API Aspose.GIS для .NET"
description: "Конструктор SpatialReferenceSystemTransformation. Создаёт новый экземпляр."
type: docs
weight: 10
url: /ru/net/aspose.gis.spatialreferencing/spatialreferencesystemtransformation/spatialreferencesystemtransformation/
---
## SpatialReferenceSystemTransformation constructor

Создаёт новый экземпляр.

```csharp
public SpatialReferenceSystemTransformation(SpatialReferenceSystem sourceSrs, 
    SpatialReferenceSystem targetSrs)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| sourceSrs | SpatialReferenceSystem | Источник [`SpatialReferenceSystem`](../../spatialreferencesystem/). |
| targetSrs | SpatialReferenceSystem | Цель [`SpatialReferenceSystem`](../../spatialreferencesystem/). |

### Исключения

| исключение | условие |
| --- | --- |
| NotSupportedException | Преобразование между указанными системами пространственных ссылок не поддерживается. |
| [TransformationException](../../transformationexception/) | Не удалось создать преобразование из‑за неверных параметров внутри SRS. |

### См. также

* class [SpatialReferenceSystem](../../spatialreferencesystem/)
* class [SpatialReferenceSystemTransformation](../)
* namespace [Aspose.Gis.SpatialReferencing](../../spatialreferencesystemtransformation/)
* assembly [Aspose.GIS](../../../)


