---
title: "IGeometry.SymDifference"
second_title: "Aspose.GIS voor .NET API-referentie"
description: "IGeometry method. Bouwt een symmetrisch verschil tussen deze geometrie en een opgegeven geometrie"
type: docs
weight: 330
url: /nl/net/aspose.gis.geometries/igeometry/symdifference/
---
## IGeometry.SymDifference method

Bouwt een symmetrisch verschil tussen deze geometrie en een opgegeven geometrie.

```csharp
public IGeometry SymDifference(IGeometry other)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| andere | IGeometry | Een geometrie om een symmetrisch verschil mee te berekenen. |

### Retourwaarde

Een geometrie die een symmetrisch verschil van deze geometrie en een argument vertegenwoordigt. De resulterende geometrie bevat de puntenset die aanwezig is in één van de geometrieën maar niet in beide.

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


