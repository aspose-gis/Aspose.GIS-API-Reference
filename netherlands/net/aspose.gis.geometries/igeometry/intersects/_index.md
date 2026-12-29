---
title: "IGeometry.Intersects"
second_title: "Aspose.GIS voor .NET API-referentie"
description: "IGeometry method. Bepaalt of deze geometrie een opgegeven extent kruist"
type: docs
weight: 270
url: /nl/net/aspose.gis.geometries/igeometry/intersects/
---
## Intersects(Extent) {#intersects}

Bepaalt of deze geometrie een opgegeven extent intersecteert.

```csharp
public bool Intersects(Extent extent)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| extent | Extent | De extent. |

### Retourwaarde

`true` als deze geometrie het extent kruist; `false` anders.

### Uitzonderingen

| uitzondering | conditie |
| --- | --- |
| ArgumentNullException | Argument is `null`. |

### Zie ook

* method [Intersects](../../../aspose.gis/extent/intersects/)
* class [Extent](../../../aspose.gis/extent/)
* interface [IGeometry](../)
* namespace [Aspose.Gis.Geometries](../../igeometry/)
* assembly [Aspose.GIS](../../../)

---

## Intersects(IGeometry) {#intersects_1}

Bepaalt of deze geometrie en een opgegeven geometrie intersecteren.

```csharp
public bool Intersects(IGeometry other)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| andere | IGeometry | Een geometrie. |

### Retourwaarde

`true` als deze geometrie "ruimtelijk snijdt" met een andere geometrie. `false` anders.

### Uitzonderingen

| uitzondering | conditie |
| --- | --- |
| ArgumentNullException | Argument is `null`. |
| ArgumentException | Een van de geometrieën is ongeldig op een manier waardoor de bewerking niet kan worden voltooid. |
| ArgumentException | [`SpatialReferenceSystem`](../spatialreferencesystem/) van geometrieën zijn niet equivalent. Je kunt [`SpatialReferenceSystemTransformation`](../../../aspose.gis.spatialreferencing/spatialreferencesystemtransformation/) gebruiken om geometrieën naar hetzelfde ruimtelijk referentiesysteem te converteren. |

## Opmerkingen

Deze methode is equivalent aan:

```csharp
!this.Disjoint(other);
```

Dit is de negatie van [`Disjoint`](../disjoint/). Zie [`Disjoint`](../disjoint/) voor meer details.

### Zie ook

* interface [IGeometry](../)
* namespace [Aspose.Gis.Geometries](../../igeometry/)
* assembly [Aspose.GIS](../../../)


