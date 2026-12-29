---
title: "Geometry.Touches"
second_title: "Aspose.GIS voor .NET API-referentie"
description: "Geometry-methode. Bepaalt of deze geometrie en een opgegeven geometrie elkaar raken"
type: docs
weight: 430
url: /nl/net/aspose.gis.geometries/geometry/touches/
---
## Geometry.Touches method

Bepaalt of deze geometrie en een opgegeven geometrie elkaar raken.

```csharp
public bool Touches(IGeometry other)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| andere | IGeometry | Een geometrie. |

### Retourwaarde

`true` als deze geometrie "spatially touches" een andere geometrie. `false` anders.

### Uitzonderingen

| uitzondering | conditie |
| --- | --- |
| ArgumentNullException | Argument is `null`. |
| ArgumentException | Een van de geometrieën is ongeldig op een manier waardoor de bewerking niet kan worden voltooid. |
| ArgumentException | [`SpatialReferenceSystem`](../../igeometry/spatialreferencesystem/) van geometrieën is niet gelijk. Je kunt [`SpatialReferenceSystemTransformation`](../../../aspose.gis.spatialreferencing/spatialreferencesystemtransformation/) gebruiken om geometrieën naar hetzelfde ruimtelijk referentiesysteem te converteren. |

## Opmerkingen

Deze methode test of geometrieën elkaar raken volgens de DE-9IM intersectiematrix. Twee geometrieën raken elkaar als ze minstens één grenspunt gemeen hebben, maar geen binnenpunten. Dat betekent: twee [`LineString`](../../linestring/)s raken elkaar als ze een eindpunt delen, maar geen segment delen, twee polygonen raken elkaar als ze een deel van de buiten- of binnenring delen, maar hun binnenste overlappen niet. Deze methode is gelijk aan:

```csharp
this.Relate(other, "FT*******") || this.Relate(other, "F**T*****") || this.Relate(other, "F***T****");
```

Zie de OpenGIS Simple Features Specification voor meer details over de DE-9IM en de "spatially touches" relatie.

### Zie ook

* interface [IGeometry](../../igeometry/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)


