---
title: "Geometry.Overlaps"
second_title: "Aspose.GIS voor .NET API-referentie"
description: "Geometry-methode. Bepaalt of deze geometrie overlapt met een opgegeven geometrie"
type: docs
weight: 290
url: /nl/net/aspose.gis.geometries/geometry/overlaps/
---
## Geometry.Overlaps method

Bepaalt of deze geometrie overlapt met een opgegeven geometrie.

```csharp
public bool Overlaps(IGeometry other)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| andere | IGeometry | Een geometrie. |

### Retourwaarde

`true` als deze geometrie "spatially overlaps" een andere geometrie. `false` anders.

### Uitzonderingen

| uitzondering | conditie |
| --- | --- |
| ArgumentNullException | Argument is `null`. |
| ArgumentException | Een van de geometrieën is ongeldig op een manier waardoor de bewerking niet kan worden voltooid. |
| ArgumentException | [`SpatialReferenceSystem`](../../igeometry/spatialreferencesystem/) van geometrieën is niet gelijk. Je kunt [`SpatialReferenceSystemTransformation`](../../../aspose.gis.spatialreferencing/spatialreferencesystemtransformation/) gebruiken om geometrieën naar hetzelfde ruimtelijk referentiesysteem te converteren. |

## Opmerkingen

Deze methode test of geometrieën overlappen volgens de DE-9IM-intersectiematrix. Twee geometrieën overlappen als ze enkele, maar niet alle, binnenpunten gemeen hebben en de intersectie van de geometrieën dezelfde dimensie heeft als de geometrieën zelf. Voor twee Punt-geometrieën of twee Oppervlakte-geometrieën is deze methode gelijk aan:

```csharp
this.Relate(other, "T*T***T**");
```

Voor twee Lijn-geometrieën is deze methode gelijk aan:

```csharp
this.Relate(other, "1*T***T**");
```

Voor twee geometrieën met ongelijke [`Dimension`](../../igeometry/dimension/) retourneert deze methode altijd `false`. Zie de OpenGIS Simple Features Specification voor meer details over DE-9IM en de "spatially overlaps"-relatie.

### Zie ook

* interface [IGeometry](../../igeometry/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)


