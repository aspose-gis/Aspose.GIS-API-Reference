---
title: "IGeometry.CoveredBy"
second_title: "Aspose.GIS voor .NET API-referentie"
description: "IGeometry method. Bepaalt of deze geometrie wordt gedekt door een opgegeven geometrie"
type: docs
weight: 140
url: /nl/net/aspose.gis.geometries/igeometry/coveredby/
---
## IGeometry.CoveredBy method

Bepaalt of deze geometrie wordt gedekt door een opgegeven geometrie.

```csharp
public bool CoveredBy(IGeometry other)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| andere | IGeometry | Een geometrie. |

### Retourwaarde

`true` als deze geometrie "ruimtelijk gedekt wordt door" een andere geometrie. `false` anders.

### Uitzonderingen

| uitzondering | conditie |
| --- | --- |
| ArgumentNullException | Argument is `null`. |
| ArgumentException | Een van de geometrieën is ongeldig op een manier waardoor de bewerking niet kan worden voltooid. |
| ArgumentException | [`SpatialReferenceSystem`](../spatialreferencesystem/) van geometrieën zijn niet equivalent. Je kunt [`SpatialReferenceSystemTransformation`](../../../aspose.gis.spatialreferencing/spatialreferencesystemtransformation/) gebruiken om geometrieën naar hetzelfde ruimtelijk referentiesysteem te converteren. |

## Opmerkingen

Deze methode test of een geometrie wordt gedekt door een andere volgens de DE-9IM intersectiematrix. Deze methode is equivalent aan:

```csharp
other.Covers(this);
```

### Zie ook

* method [SpatiallyContains](../spatiallycontains/)
* method [Covers](../covers/)
* interface [IGeometry](../)
* namespace [Aspose.Gis.Geometries](../../igeometry/)
* assembly [Aspose.GIS](../../../)


