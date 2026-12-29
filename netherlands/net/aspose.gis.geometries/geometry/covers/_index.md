---
title: "Geometry.Covers"
second_title: "Aspose.GIS voor .NET API-referentie"
description: "Geometry-methode. Bepaalt of deze geometrie een opgegeven geometrie dekt"
type: docs
weight: 160
url: /nl/net/aspose.gis.geometries/geometry/covers/
---
## Geometry.Covers method

Bepaalt of deze geometrie een opgegeven geometrie dekt.

```csharp
public bool Covers(IGeometry other)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| andere | IGeometry | Een geometrie. |

### Retourwaarde

`true` als deze geometrie "spatially covers" een andere geometrie. `false` anders.

### Uitzonderingen

| uitzondering | conditie |
| --- | --- |
| ArgumentNullException | Argument is `null`. |
| ArgumentException | Een van de geometrieën is ongeldig op een manier waardoor de bewerking niet kan worden voltooid. |
| ArgumentException | [`SpatialReferenceSystem`](../../igeometry/spatialreferencesystem/) van geometrieën is niet gelijk. Je kunt [`SpatialReferenceSystemTransformation`](../../../aspose.gis.spatialreferencing/spatialreferencesystemtransformation/) gebruiken om geometrieën naar hetzelfde ruimtelijk referentiesysteem te converteren. |

## Opmerkingen

Deze methode test of een geometrie een andere geometrie dekt in termen van de DE-9IM intersectiematrix. Een geometrie dekt een andere, als de geometrie elk punt van de andere geometrie bevat. Deze methode is vergelijkbaar met [`SpatiallyContains`](../../igeometry/spatiallycontains/), maar geeft vaker `true` terug, omdat het geen onderscheid maakt tussen binnen- en grenspunten. Dus, als geometrie A op de grens van geometrie B ligt, geeft [`SpatiallyContains`](../../igeometry/spatiallycontains/) `false` terug, terwijl deze methode `true` teruggeeft. Deze methode is equivalent aan:

```csharp
this.Relate(other, "T*****FF*") || this.Relate(other, "*T****FF*") || this.Relate(other, "***T**FF*) || this.Relate(other, "***T*FF*");
```

### Zie ook

* method [SpatiallyContains](../../igeometry/spatiallycontains/)
* method [CoveredBy](../../igeometry/coveredby/)
* interface [IGeometry](../../igeometry/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)


