---
title: "IGeometry.GetDistanceTo"
second_title: "Aspose.GIS voor .NET API-referentie"
description: "IGeometry methode. Berekent de minimale afstand tussen deze geometrie en een opgegeven geometrie"
type: docs
weight: 230
url: /nl/net/aspose.gis.geometries/igeometry/getdistanceto/
---
## IGeometry.GetDistanceTo method

Berekent de minimale afstand tussen deze geometrie en een opgegeven geometrie.

```csharp
public double GetDistanceTo(IGeometry other)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| andere | IGeometry | Een geometrie om de afstand tot te bepalen. |

### Retourwaarde

Als beide geometrieën niet [`IsEmpty`](../isempty/) zijn, wordt de afstand tussen de dichtstbijzijnde punten van de geometrieën geretourneerd. Als ten minste één geometrie leeg is, wordt -1 geretourneerd.

### Uitzonderingen

| uitzondering | conditie |
| --- | --- |
| ArgumentNullException | Argument is `null`. |
| ArgumentException | [`SpatialReferenceSystem`](../spatialreferencesystem/) van geometrieën zijn niet equivalent. Je kunt [`SpatialReferenceSystemTransformation`](../../../aspose.gis.spatialreferencing/spatialreferencesystemtransformation/) gebruiken om geometrieën naar hetzelfde ruimtelijk referentiesysteem te converteren. |

### Zie ook

* interface [IGeometry](../)
* namespace [Aspose.Gis.Geometries](../../igeometry/)
* assembly [Aspose.GIS](../../../)


