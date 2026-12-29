---
title: "IGeometry.SpatiallyEquals"
second_title: "Aspose.GIS voor .NET API-referentie"
description: "IGeometry-methode. Bepaalt of deze geometrie ruimtelijk gelijk is aan een opgegeven geometrie"
type: docs
weight: 320
url: /nl/net/aspose.gis.geometries/igeometry/spatiallyequals/
---
## IGeometry.SpatiallyEquals method

Bepaalt of deze geometrie ruimtelijk gelijk is aan een opgegeven geometrie.

```csharp
public bool SpatiallyEquals(IGeometry other)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| andere | IGeometry | Een geometrie. |

### Retourwaarde

`true` als deze geometrie "spatially equals" is ten opzichte van de opgegeven geometrie. `false` anders.

### Uitzonderingen

| uitzondering | conditie |
| --- | --- |
| ArgumentNullException | Argument is `null`. |
| ArgumentException | Een van de geometrieën is ongeldig op een manier waardoor de bewerking niet kan worden voltooid. |
| ArgumentException | [`SpatialReferenceSystem`](../spatialreferencesystem/) van geometrieën zijn niet equivalent. Je kunt [`SpatialReferenceSystemTransformation`](../../../aspose.gis.spatialreferencing/spatialreferencesystemtransformation/) gebruiken om geometrieën naar hetzelfde ruimtelijk referentiesysteem te converteren. |

## Opmerkingen

Deze methode test gelijkheid in termen van de DE-9IM intersectiematrix. Het hangt niet af van de volgorde van componenten (bijv. de volgorde van binnenste ringen in een polygoon), Z- en M-waarden. In wezen test het of twee geometrieën dezelfde "ruimte" innemen wanneer ze worden geprojecteerd op een tweedimensionale ruimte. Deze methode is equivalent aan:

```csharp
this.Relate(other, "T*F**FFF*");
```

Zie de OpenGIS Simple Features Specification voor meer details over DE-9IM.

### Zie ook

* interface [IGeometry](../)
* namespace [Aspose.Gis.Geometries](../../igeometry/)
* assembly [Aspose.GIS](../../../)


