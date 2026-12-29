---
title: "IGeometry.Covers"
second_title: "Aspose.GIS voor .NET API-referentie"
description: "IGeometry-methode. Bepaalt of deze geometrie een opgegeven geometrie dekt"
type: docs
weight: 150
url: /nl/net/aspose.gis.geometries/igeometry/covers/
---
## IGeometry.Covers method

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
| ArgumentException | [`SpatialReferenceSystem`](../spatialreferencesystem/) van geometrieën zijn niet equivalent. Je kunt [`SpatialReferenceSystemTransformation`](../../../aspose.gis.spatialreferencing/spatialreferencesystemtransformation/) gebruiken om geometrieën naar hetzelfde ruimtelijk referentiesysteem te converteren. |

## Opmerkingen

Deze methode test of de ene geometrie de andere dekt volgens de DE-9IM-intersectiematrix. Een geometrie dekt een andere, als de geometrie elk punt van de andere geometrie bevat. Deze methode is vergelijkbaar met [`SpatiallyContains`](../spatiallycontains/), maar geeft vaker `true` terug, omdat er geen onderscheid wordt gemaakt tussen binnen- en randpunten. Dus, als geometrie A op de rand van geometrie B ligt, geeft [`SpatiallyContains`](../spatiallycontains/) `false` terug, terwijl deze methode `true` teruggeeft. Deze methode is equivalent aan:

```csharp
this.Relate(other, "T*****FF*") || this.Relate(other, "*T****FF*") || this.Relate(other, "***T**FF*) || this.Relate(other, "***T*FF*");
```

### Zie ook

* method [SpatiallyContains](../spatiallycontains/)
* method [CoveredBy](../coveredby/)
* interface [IGeometry](../)
* namespace [Aspose.Gis.Geometries](../../igeometry/)
* assembly [Aspose.GIS](../../../)


