---
title: "SpatialReferenceSystem.CreateProjected"
second_title: "Aspose.GIS voor .NET API-referentie"
description: "SpatialReferenceSystem-methode. Maak een geprojecteerd SRS van aangepaste parameters"
type: docs
weight: 380
url: /nl/net/aspose.gis.spatialreferencing/spatialreferencesystem/createprojected/
---
## SpatialReferenceSystem.CreateProjected method

Maak een geprojecteerd SRS aan op basis van aangepaste parameters.

```csharp
public static ProjectedSpatialReferenceSystem CreateProjected(
    ProjectedSpatialReferenceSystemParameters parameters, Identifier identifier = null)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| parameters | ProjectedSpatialReferenceSystemParameters | Parameters om van te maken. |
| identificatie | Identificatie | Identifier die aan SRS wordt gekoppeld. Het koppelen van een Identifier wijzigt geen andere SRS‑parameters. Het is aan jou om de consistentie van de identifier en SRS‑parameters te waarborgen. |

### Retourwaarde

Nieuw geprojecteerd SRS.

### Uitzonderingen

| uitzondering | conditie |
| --- | --- |
| InvalidOperationException | Basis SRS in parameters is `null`. Projectiemethode in parameters is `null`. |

### Zie ook

* class [ProjectedSpatialReferenceSystem](../../projectedspatialreferencesystem/)
* class [ProjectedSpatialReferenceSystemParameters](../../projectedspatialreferencesystemparameters/)
* class [Identifier](../../identifier/)
* class [SpatialReferenceSystem](../)
* namespace [Aspose.Gis.SpatialReferencing](../../spatialreferencesystem/)
* assembly [Aspose.GIS](../../../)


