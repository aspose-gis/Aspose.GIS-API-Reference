---
title: "IGeometry.SpatiallyContains"
second_title: "Aspose.GIS voor .NET API-referentie"
description: "IGeometry methode. Bepaalt of deze geometrie ruimtelijk een opgegeven geometrie bevat"
type: docs
weight: 310
url: /nl/net/aspose.gis.geometries/igeometry/spatiallycontains/
---
## IGeometry.SpatiallyContains method

Bepaalt of deze geometrie ruimtelijk een opgegeven geometrie bevat.

```csharp
public bool SpatiallyContains(IGeometry other)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| andere | IGeometry | Een geometrie. |

### Retourwaarde

`true` als deze geometrie een andere geometrie "spatially contains". `false` anders.

### Uitzonderingen

| uitzondering | conditie |
| --- | --- |
| ArgumentNullException | Argument is `null`. |
| ArgumentException | Een van de geometrieën is ongeldig op een manier waardoor de bewerking niet kan worden voltooid. |
| ArgumentException | [`SpatialReferenceSystem`](../spatialreferencesystem/) van geometrieën zijn niet equivalent. Je kunt [`SpatialReferenceSystemTransformation`](../../../aspose.gis.spatialreferencing/spatialreferencesystemtransformation/) gebruiken om geometrieën naar hetzelfde ruimtelijk referentiesysteem te converteren. |

## Opmerkingen

Deze methode test of een geometrie een andere bevat volgens de DE-9IM intersectiematrix. Deze methode is equivalent aan:

```csharp
other.Within(this);
```

### Zie ook

* method [Within](../within/)
* method [Covers](../covers/)
* interface [IGeometry](../)
* namespace [Aspose.Gis.Geometries](../../igeometry/)
* assembly [Aspose.GIS](../../../)


