---
title: "IGeometry.Union"
second_title: "Aspose.GIS voor .NET API-referentie"
description: "IGeometry method. Verenigt deze geometrie met een opgegeven geometrie"
type: docs
weight: 370
url: /nl/net/aspose.gis.geometries/igeometry/union/
---
## IGeometry.Union method

Voegt deze geometrie en een opgegeven geometrie samen.

```csharp
public IGeometry Union(IGeometry other)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| andere | IGeometry | Een geometrie om mee te verenigen. |

### Retourwaarde

Een geometrie die een unie van deze geometrie en een argument vertegenwoordigt. De resulterende geometrie bevat de puntenset die aanwezig is in deze geometrie of in een argument.

### Uitzonderingen

| uitzondering | conditie |
| --- | --- |
| ArgumentNullException | *other* is `null`. |
| ArgumentException | Een van de geometrieën is ongeldig op een manier waardoor de bewerking niet kan worden voltooid. |
| ArgumentException | [`SpatialReferenceSystem`](../spatialreferencesystem/) van geometrieën zijn niet equivalent. Je kunt [`SpatialReferenceSystemTransformation`](../../../aspose.gis.spatialreferencing/spatialreferencesystemtransformation/) gebruiken om geometrieën naar hetzelfde ruimtelijk referentiesysteem te converteren. |

### Zie ook

* interface [IGeometry](../)
* namespace [Aspose.Gis.Geometries](../../igeometry/)
* assembly [Aspose.GIS](../../../)


