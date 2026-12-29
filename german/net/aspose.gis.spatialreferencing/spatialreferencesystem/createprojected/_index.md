---
title: "SpatialReferenceSystem.CreateProjected"
second_title: "Aspose.GIS für .NET API-Referenz"
description: "SpatialReferenceSystem-Methode. Erstellt ein projiziertes SRS aus benutzerdefinierten Parametern"
type: docs
weight: 380
url: /de/net/aspose.gis.spatialreferencing/spatialreferencesystem/createprojected/
---
## SpatialReferenceSystem.CreateProjected method

Erstellt ein projiziertes SRS aus benutzerdefinierten Parametern.

```csharp
public static ProjectedSpatialReferenceSystem CreateProjected(
    ProjectedSpatialReferenceSystemParameters parameters, Identifier identifier = null)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Parameter | ProjectedSpatialReferenceSystemParameters | Parameter zum Erstellen. |
| Bezeichner | Bezeichner | Bezeichner, der dem SRS angehängt wird. Das Anhängen eines Bezeichners ändert keine anderen SRS‑Parameter. Es liegt an Ihnen, die Konsistenz von Bezeichner und SRS‑Parametern sicherzustellen. |

### Rückgabewert

Neues projiziertes SRS.

### Ausnahmen

| Ausnahme | Bedingung |
| --- | --- |
| InvalidOperationException | Basis‑SRS in den Parametern ist `null`. Projektionsmethode in den Parametern ist `null`. |

### Siehe auch

* class [ProjectedSpatialReferenceSystem](../../projectedspatialreferencesystem/)
* class [ProjectedSpatialReferenceSystemParameters](../../projectedspatialreferencesystemparameters/)
* class [Identifier](../../identifier/)
* class [SpatialReferenceSystem](../)
* namespace [Aspose.Gis.SpatialReferencing](../../spatialreferencesystem/)
* assembly [Aspose.GIS](../../../)


