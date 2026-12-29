---
title: "Geometry.Difference"
second_title: "Aspose.GIS voor .NET API-referentie"
description: "Geometry-methode. Trekt een opgegeven geometrie af van deze geometrie"
type: docs
weight: 180
url: /nl/net/aspose.gis.geometries/geometry/difference/
---
## Geometry.Difference method

Trekt een opgegeven geometrie af van deze geometrie.

```csharp
public IGeometry Difference(IGeometry other)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| andere | IGeometry | Een geometrie om af te trekken. |

### Retourwaarde

Een geometrie die het verschil tussen deze geometrie en een argument weergeeft. De resulterende geometrie bevat een puntenset die aanwezig is in deze geometrie maar niet in het argument.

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


