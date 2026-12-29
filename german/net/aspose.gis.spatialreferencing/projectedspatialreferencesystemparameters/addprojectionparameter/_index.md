---
title: "ProjectedSpatialReferenceSystemParameters.AddProjectionParameter"
second_title: "Aspose.GIS für .NET API-Referenz"
description: "ProjectedSpatialReferenceSystemParameters Methode. Fügt diesem SRS einen Projektionsparameter hinzu. Wenn ein Parameter mit diesem Namen bereits hinzugefügt wurde, aktualisieren Sie ihn."
type: docs
weight: 100
url: /de/net/aspose.gis.spatialreferencing/projectedspatialreferencesystemparameters/addprojectionparameter/
---
## ProjectedSpatialReferenceSystemParameters.AddProjectionParameter method

Fügt diesem SRS einen Projektionsparameter hinzu. Wenn bereits ein Parameter mit diesem Namen hinzugefügt wurde, wird er aktualisiert.

```csharp
public void AddProjectionParameter(string parameterName, double value)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| parameterName | String | Name des Projektionsparameters. |
| value | Double | Wert des Parameters. Die Einheit des Wertes sollte in [`LinearUnit`](../linearunit/) oder [`AngularUnit`](../../geographicspatialreferencesystem/angularunit/) von [`Base`](../base/) angegeben werden. |

### Ausnahmen

| Ausnahme | Bedingung |
| --- | --- |
| ArgumentNullException | *parameterName* ist null. |

### Siehe auch

* class [ProjectedSpatialReferenceSystemParameters](../)
* namespace [Aspose.Gis.SpatialReferencing](../../projectedspatialreferencesystemparameters/)
* assembly [Aspose.GIS](../../../)


