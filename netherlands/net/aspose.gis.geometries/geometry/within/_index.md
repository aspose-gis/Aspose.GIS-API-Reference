---
title: "Geometry.Within"
second_title: "Aspose.GIS voor .NET API-referentie"
description: "Geometry-methode. Bepaalt of deze geometrie zich binnen een gespecificeerde omvang bevindt"
type: docs
weight: 450
url: /nl/net/aspose.gis.geometries/geometry/within/
---
## Within(Extent) {#within}

Bepaalt of deze geometrie zich binnen een opgegeven extent bevindt.

```csharp
public bool Within(Extent extent)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| extent | Extent | De extent. |

### Retourwaarde

`true` als deze geometrie zich binnen de omvang bevindt; `false` anders.

### Uitzonderingen

| uitzondering | conditie |
| --- | --- |
| ArgumentNullException | Argument is `null`. |

### Zie ook

* method [Contains](../../../aspose.gis/extent/contains/)
* class [Extent](../../../aspose.gis/extent/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)

---

## Within(IGeometry) {#within_1}

Bepaalt of deze geometrie zich binnen een opgegeven geometrie bevindt.

```csharp
public bool Within(IGeometry other)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| andere | IGeometry | Een geometrie. |

### Retourwaarde

`true` als deze geometrie "ruimtelijk binnen" een andere geometrie ligt. `false` anders.

### Uitzonderingen

| uitzondering | conditie |
| --- | --- |
| ArgumentNullException | Argument is `null`. |
| ArgumentException | Een van de geometrieën is ongeldig op een manier waardoor de bewerking niet kan worden voltooid. |
| ArgumentException | [`SpatialReferenceSystem`](../../igeometry/spatialreferencesystem/) van geometrieën is niet gelijk. Je kunt [`SpatialReferenceSystemTransformation`](../../../aspose.gis.spatialreferencing/spatialreferencesystemtransformation/) gebruiken om geometrieën naar hetzelfde ruimtelijk referentiesysteem te converteren. |

## Opmerkingen

Deze methode test of een geometrie zich binnen een andere bevindt volgens de DE-9IM intersectiematrix. Een geometrie bevindt zich binnen een andere als die andere geometrie elk punt van de eerste bevat en de interieurs van de geometrieën elkaar kruisen. Deze methode is gelijk aan:

```csharp
this.Relate(other, "T*F**F***");
```

Zie de OpenGIS Simple Features Specification voor meer details over DE-9IM en de "ruimtelijk binnen" relatie.

### Zie ook

* method [SpatiallyContains](../../igeometry/spatiallycontains/)
* method [CoveredBy](../../igeometry/coveredby/)
* interface [IGeometry](../../igeometry/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)


