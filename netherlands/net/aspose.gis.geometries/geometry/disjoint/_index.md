---
title: "Geometry.Disjoint"
second_title: "Aspose.GIS voor .NET API-referentie"
description: "Geometry-methode. Bepaalt of deze geometrie losstaat van een opgegeven geometrie."
type: docs
weight: 190
url: /nl/net/aspose.gis.geometries/geometry/disjoint/
---
## Geometry.Disjoint method

Bepaalt of deze geometrie losstaat van een opgegeven geometrie.

```csharp
public bool Disjoint(IGeometry other)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| andere | IGeometry | Een geometrie. |

### Retourwaarde

`true` als deze geometrie "spatially disjoint" is ten opzichte van een andere geometrie. `false` anders.

### Uitzonderingen

| uitzondering | conditie |
| --- | --- |
| ArgumentNullException | Argument is `null`. |
| ArgumentException | Een van de geometrieën is ongeldig op een manier waardoor de bewerking niet kan worden voltooid. |
| ArgumentException | [`SpatialReferenceSystem`](../../igeometry/spatialreferencesystem/) van geometrieën is niet gelijk. Je kunt [`SpatialReferenceSystemTransformation`](../../../aspose.gis.spatialreferencing/spatialreferencesystemtransformation/) gebruiken om geometrieën naar hetzelfde ruimtelijk referentiesysteem te converteren. |

## Opmerkingen

Deze methode test of geometrieën losstaan volgens de DE-9IM intersectiematrix. In wezen test het of twee geometrieën geen gemeenschappelijke punten hebben. Deze methode is equivalent aan:

```csharp
this.Relate(other, "FF*FF****");
```

Zie de OpenGIS Simple Features Specification voor meer details over DE-9IM.

### Zie ook

* method [Intersects](../../igeometry/intersects/)
* interface [IGeometry](../../igeometry/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)


