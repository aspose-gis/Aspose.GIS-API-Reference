---
title: "Extent.Intersects"
second_title: "Aspose.GIS für .NET API-Referenz"
description: "Extent-Methode. Bestimmt, ob dieser Extent mit dem Argument schneidet."
type: docs
weight: 190
url: /de/net/aspose.gis/extent/intersects/
---
## Intersects(Extent) {#intersects}

Bestimmt, ob dieser Ausdehnungsbereich mit dem Argument schneidet.

```csharp
public bool Intersects(Extent extent)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Ausdehnung | Ausdehnung | Ein anderer Extent. |

### Rückgabewert

Wert, der angibt, ob dieser Extent mit dem Argument schneidet.

### Ausnahmen

| Ausnahme | Bedingung |
| --- | --- |
| ArgumentNullException | Argument ist `null`. |
| ArgumentException | [`SpatialReferenceSystem`](../spatialreferencesystem/) dieses Extents und des Arguments sind beide nicht `null` und nicht gleich. |

### Siehe auch

* class [Extent](../)
* namespace [Aspose.Gis](../../extent/)
* assembly [Aspose.GIS](../../../)

---

## Intersects(IGeometry) {#intersects_1}

Bestimmt, ob dieser Ausdehnungsbereich mit dem Argument schneidet.

```csharp
public bool Intersects(IGeometry geometry)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Geometrie | IGeometry | Eine Geometrie zum Testen auf Schnitt |

### Rückgabewert

Wert, der angibt, ob dieser Extent mit dem Argument schneidet.

### Ausnahmen

| Ausnahme | Bedingung |
| --- | --- |
| ArgumentNullException | Argument ist `null`. |
| ArgumentException | [`SpatialReferenceSystem`](../spatialreferencesystem/) dieses Extents und des Arguments sind beide nicht `null` und nicht gleich. |

### Siehe auch

* interface [IGeometry](../../../aspose.gis.geometries/igeometry/)
* class [Extent](../)
* namespace [Aspose.Gis](../../extent/)
* assembly [Aspose.GIS](../../../)


