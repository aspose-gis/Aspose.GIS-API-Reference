---
title: "Geometry.Union"
second_title: "Aspose.GIS voor .NET API-referentie"
description: "Geometry-methode. Verenigt deze geometrie met een opgegeven geometrie"
type: docs
weight: 440
url: /nl/net/aspose.gis.geometries/geometry/union/
---
## Geometry.Union method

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
| ArgumentException | [`SpatialReferenceSystem`](../../igeometry/spatialreferencesystem/) van geometrieën is niet gelijk. Je kunt [`SpatialReferenceSystemTransformation`](../../../aspose.gis.spatialreferencing/spatialreferencesystemtransformation/) gebruiken om geometrieën naar hetzelfde ruimtelijk referentiesysteem te converteren. |

### Zie ook

* interface [IGeometry](../../igeometry/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)


