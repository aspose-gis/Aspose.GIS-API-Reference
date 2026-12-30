---
title: "ProjectedSpatialReferenceSystemParameters.AddProjectionParameter"
second_title: "Aspose.GIS för .NET API-referens"
description: "ProjectedSpatialReferenceSystemParameters metod. Lägger till projektionparameter till detta SRS. Om en parameter med sådant namn redan har lagts till, uppdatera den."
type: docs
weight: 100
url: /sv/net/aspose.gis.spatialreferencing/projectedspatialreferencesystemparameters/addprojectionparameter/
---
## ProjectedSpatialReferenceSystemParameters.AddProjectionParameter method

Lägger till en projektionparameter till detta SRS. Om en parameter med samma namn redan har lagts till – uppdatera den.

```csharp
public void AddProjectionParameter(string parameterName, double value)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| parameterName | String | Namn på projektionparameter. |
| value | Double | Värdet på parametern. Enheten för värdet bör vara i [`LinearUnit`](../linearunit/) eller [`AngularUnit`](../../geographicspatialreferencesystem/angularunit/) av [`Base`](../base/). |

### Undantag

| undantag | villkor |
| --- | --- |
| ArgumentNullException | *parameterName* är null. |

### Se även

* class [ProjectedSpatialReferenceSystemParameters](../)
* namespace [Aspose.Gis.SpatialReferencing](../../projectedspatialreferencesystemparameters/)
* assembly [Aspose.GIS](../../../)


