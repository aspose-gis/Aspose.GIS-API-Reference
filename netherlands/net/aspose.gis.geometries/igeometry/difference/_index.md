---
title: "IGeometry.Difference"
second_title: "Aspose.GIS voor .NET API-referentie"
description: "IGeometry methode. Trekt een opgegeven geometrie af van deze geometrie"
type: docs
weight: 170
url: /nl/net/aspose.gis.geometries/igeometry/difference/
---
## IGeometry.Difference method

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
| ArgumentException | [`SpatialReferenceSystem`](../spatialreferencesystem/) van geometrieën zijn niet equivalent. Je kunt [`SpatialReferenceSystemTransformation`](../../../aspose.gis.spatialreferencing/spatialreferencesystemtransformation/) gebruiken om geometrieën naar hetzelfde ruimtelijk referentiesysteem te converteren. |

### Zie ook

* interface [IGeometry](../)
* namespace [Aspose.Gis.Geometries](../../igeometry/)
* assembly [Aspose.GIS](../../../)


