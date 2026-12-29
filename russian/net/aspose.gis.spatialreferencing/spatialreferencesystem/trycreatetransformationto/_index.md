---
title: "SpatialReferenceSystem.TryCreateTransformationTo"
second_title: "Справочник API Aspose.GIS для .NET"
description: "Метод SpatialReferenceSystem. Создаёт преобразование от этой SpatialReferenceSystem к другой SpatialReferenceSystem"
type: docs
weight: 230
url: /ru/net/aspose.gis.spatialreferencing/spatialreferencesystem/trycreatetransformationto/
---
## SpatialReferenceSystem.TryCreateTransformationTo method

Создаёт преобразование из этой `SpatialReferenceSystem` в другую `SpatialReferenceSystem`.

```csharp
public bool TryCreateTransformationTo(SpatialReferenceSystem targetSrs, 
    out SpatialReferenceSystemTransformation value)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| targetSrs | SpatialReferenceSystem | Другая `SpatialReferenceSystem`. |
| значение | SpatialReferenceSystemTransformation& | Когда этот метод возвращает `true`, содержит преобразование; в противном случае содержит `null`. |

### Возвращаемое значение

Преобразование от этой `SpatialReferenceSystem` к другой `SpatialReferenceSystem`.

`true`, если преобразование было успешно создано; `false` в противном случае.

### См. также

* method [CreateTransformationTo](../createtransformationto/)
* class [SpatialReferenceSystemTransformation](../../spatialreferencesystemtransformation/)
* class [SpatialReferenceSystem](../)
* namespace [Aspose.Gis.SpatialReferencing](../../spatialreferencesystem/)
* assembly [Aspose.GIS](../../../)


