---
title: "Extent.Intersects"
second_title: "Aspose.GIS voor .NET API-referentie"
description: "Extent-methode. Bepaalt of dit extent intersecteert met het argument"
type: docs
weight: 190
url: /nl/net/aspose.gis/extent/intersects/
---
## Intersects(Extent) {#intersects}

Bepaalt of deze extent snijdt met het argument.

```csharp
public bool Intersects(Extent extent)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| extent | Extent | Een ander extent. |

### Retourwaarde

Waarde, die aangeeft of dit extent intersecteert met het argument.

### Uitzonderingen

| uitzondering | conditie |
| --- | --- |
| ArgumentNullException | Argument is `null`. |
| ArgumentException | [`SpatialReferenceSystem`](../spatialreferencesystem/) van dit extent en het argument zijn beide niet `null` en niet gelijk aan elkaar. |

### Zie ook

* class [Extent](../)
* namespace [Aspose.Gis](../../extent/)
* assembly [Aspose.GIS](../../../)

---

## Intersects(IGeometry) {#intersects_1}

Bepaalt of deze extent snijdt met het argument.

```csharp
public bool Intersects(IGeometry geometry)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| geometrie | IGeometry | Een geometrie om te testen op intersectie |

### Retourwaarde

Waarde, die aangeeft of dit extent intersecteert met het argument.

### Uitzonderingen

| uitzondering | conditie |
| --- | --- |
| ArgumentNullException | Argument is `null`. |
| ArgumentException | [`SpatialReferenceSystem`](../spatialreferencesystem/) van dit extent en het argument zijn beide niet `null` en niet gelijk aan elkaar. |

### Zie ook

* interface [IGeometry](../../../aspose.gis.geometries/igeometry/)
* class [Extent](../)
* namespace [Aspose.Gis](../../extent/)
* assembly [Aspose.GIS](../../../)


