---
title: "IGeometry.Intersection"
second_title: "Aspose.GIS voor .NET API-referentie"
description: "IGeometry methode. Bouwt een intersectie tussen deze geometrie en een opgegeven geometrie"
type: docs
weight: 260
url: /nl/net/aspose.gis.geometries/igeometry/intersection/
---
## IGeometry.Intersection method

Bouwt een intersectie tussen deze geometrie en een opgegeven geometrie.

```csharp
public IGeometry Intersection(IGeometry other)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| andere | IGeometry | Een geometrie om intersectie mee te berekenen. |

### Retourwaarde

Een geometrie die een intersectie van deze geometrie en een argument weergeeft. De resulterende geometrie bevat een puntenset die aanwezig is in zowel deze geometrie als het argument.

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


