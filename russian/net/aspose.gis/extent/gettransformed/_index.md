---
title: "Extent.GetTransformed"
second_title: "Справочник API Aspose.GIS для .NET"
description: "Метод Extent. Возвращает новый экстент в указанной SpatialReferenceSystem, содержащий этот экстент."
type: docs
weight: 150
url: /ru/net/aspose.gis/extent/gettransformed/
---
## Extent.GetTransformed method

Возвращает новый экстент в указанной [`SpatialReferenceSystem`](../../../aspose.gis.spatialreferencing/spatialreferencesystem/), содержащий этот экстент.

```csharp
public Extent GetTransformed(SpatialReferenceSystem targetSrs)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| targetSrs | SpatialReferenceSystem | [`SpatialReferenceSystem`](../../../aspose.gis.spatialreferencing/spatialreferencesystem/) для преобразования. |

### Возвращаемое значение

Результат преобразования этого экстента в указанную SRS.

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentNullException | Аргумент равен `null`. |
| NotSupportedException | Преобразование в предоставленную SRS не поддерживается. |
| [TransformationException](../../../aspose.gis.spatialreferencing/transformationexception/) | Преобразование не удалось. |
| InvalidOperationException | [`SpatialReferenceSystem`](../spatialreferencesystem/) данного экстента имеет значение `null`. |

### См. также

* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [Extent](../)
* namespace [Aspose.Gis](../../extent/)
* assembly [Aspose.GIS](../../../)


