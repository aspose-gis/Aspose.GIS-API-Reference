---
title: "Geometry.Crosses"
second_title: "Aspose.GIS voor .NET API-referentie"
description: "Geometry-methode. Bepaalt of deze geometrie en een opgegeven geometrie elkaar kruisen"
type: docs
weight: 170
url: /nl/net/aspose.gis.geometries/geometry/crosses/
---
## Geometry.Crosses method

Bepaalt of deze geometrie en een opgegeven geometrie elkaar kruisen.

```csharp
public bool Crosses(IGeometry other)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| andere | IGeometry | Een geometrie. |

### Retourwaarde

`true` als deze geometrie "spatially crosses" een andere geometrie. `false` anders.

### Uitzonderingen

| uitzondering | conditie |
| --- | --- |
| ArgumentNullException | Argument is `null`. |
| ArgumentException | Een van de geometrieën is ongeldig op een manier waardoor de bewerking niet kan worden voltooid. |
| ArgumentException | [`SpatialReferenceSystem`](../../igeometry/spatialreferencesystem/) van geometrieën is niet gelijk. Je kunt [`SpatialReferenceSystemTransformation`](../../../aspose.gis.spatialreferencing/spatialreferencesystemtransformation/) gebruiken om geometrieën naar hetzelfde ruimtelijk referentiesysteem te converteren. |

## Opmerkingen

Deze methode test of geometrieën kruisen volgens de DE-9IM intersectiematrix. Twee geometrieën kruisen elkaar als ze enkele, maar niet alle, binnenpunten gemeen hebben en de dimensie van de intersectie kleiner is dan de dimensie van ten minste één van de geometrieën. Dat betekent: twee [`LineString`](../../linestring/)s kruisen als ze een 'X'-vorm vormen, een LineString en een [`Polygon`](../../polygon/) kruisen als de LineString door het binnenste van een Polygon gaat. Zie de OpenGIS Simple Features Specification voor meer details over DE-9IM en de relatie "spatially crosses".

### Zie ook

* interface [IGeometry](../../igeometry/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)


