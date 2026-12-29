---
title: "ProjectedSpatialReferenceSystemParameters.AddProjectionParameter"
second_title: "Aspose.GIS voor .NET API-referentie"
description: "ProjectedSpatialReferenceSystemParameters methode. Voegt een projectieparameter toe aan dit SRS. Als een parameter met die naam al is toegevoegd, werk deze dan bij."
type: docs
weight: 100
url: /nl/net/aspose.gis.spatialreferencing/projectedspatialreferencesystemparameters/addprojectionparameter/
---
## ProjectedSpatialReferenceSystemParameters.AddProjectionParameter method

Voegt een projectieparameter toe aan dit SRS. Als een parameter met die naam al is toegevoegd, wordt deze bijgewerkt.

```csharp
public void AddProjectionParameter(string parameterName, double value)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| parameterName | String | Naam van de projectieparameter. |
| value | Double | Waarde van de parameter. Eenheid van de waarde moet zijn in [`LinearUnit`](../linearunit/) of [`AngularUnit`](../../geographicspatialreferencesystem/angularunit/) van [`Base`](../base/). |

### Uitzonderingen

| uitzondering | conditie |
| --- | --- |
| ArgumentNullException | *parameterName* is null. |

### Zie ook

* class [ProjectedSpatialReferenceSystemParameters](../)
* namespace [Aspose.Gis.SpatialReferencing](../../projectedspatialreferencesystemparameters/)
* assembly [Aspose.GIS](../../../)


