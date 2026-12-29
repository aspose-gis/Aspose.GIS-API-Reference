---
title: "ProjectedSpatialReferenceSystemParameters.AddProjectionParameter"
second_title: "Справочник API Aspose.GIS для .NET"
description: "ProjectedSpatialReferenceSystemParameters method. Добавляет параметр проекции в эту SRS. Если параметр с таким именем уже был добавлен, обновите его."
type: docs
weight: 100
url: /ru/net/aspose.gis.spatialreferencing/projectedspatialreferencesystemparameters/addprojectionparameter/
---
## ProjectedSpatialReferenceSystemParameters.AddProjectionParameter method

Добавляет параметр проекции в эту СРС. Если параметр с таким именем уже был добавлен — обновите его.

```csharp
public void AddProjectionParameter(string parameterName, double value)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| parameterName | String | Название параметра проекции. |
| value | Double | Значение параметра. Единица значения должна быть в [`LinearUnit`](../linearunit/) или [`AngularUnit`](../../geographicspatialreferencesystem/angularunit/) из [`Base`](../base/). |

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentNullException | *parameterName* равен null. |

### См. также

* class [ProjectedSpatialReferenceSystemParameters](../)
* namespace [Aspose.Gis.SpatialReferencing](../../projectedspatialreferencesystemparameters/)
* assembly [Aspose.GIS](../../../)


