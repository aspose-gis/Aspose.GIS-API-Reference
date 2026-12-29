---
title: "Extent.Grow"
second_title: "Aspose.GIS für .NET API-Referenz"
description: "Extent-Methode. Vergrößert dieses Extent, sodass es das Argument einschließt."
type: docs
weight: 160
url: /de/net/aspose.gis/extent/grow/
---
## Grow(Extent) {#grow}

Erweitert diesen Ausdehnungsbereich, sodass er das Argument einschließt.

```csharp
public void Grow(Extent extent)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Ausdehnung | Ausdehnung | Anderes Extent. |

### Ausnahmen

| Ausnahme | Bedingung |
| --- | --- |
| ArgumentNullException | Argument ist `null`. |
| ArgumentException | [`SpatialReferenceSystem`](../spatialreferencesystem/) dieses Extents und des Arguments sind beide nicht `null` und nicht gleich. |

## Bemerkungen

Wenn das [`SpatialReferenceSystem`](../spatialreferencesystem/) dieses SRS `null` ist, wird es mit dem SRS des Arguments aktualisiert.

### Siehe auch

* class [Extent](../)
* namespace [Aspose.Gis](../../extent/)
* assembly [Aspose.GIS](../../../)

---

## Grow(double, double) {#grow_1}

Erweitert diesen Ausdehnungsbereich, sodass er den angegebenen Punkt einschließt.

```csharp
public void Grow(double x, double y)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| x | Double | X-Koordinate, die eingeschlossen werden soll. |
| y | Double | Y-Koordinate, die eingeschlossen werden soll. |

### Siehe auch

* class [Extent](../)
* namespace [Aspose.Gis](../../extent/)
* assembly [Aspose.GIS](../../../)


