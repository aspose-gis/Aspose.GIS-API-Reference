---
title: "Geometry.Within"
second_title: "Aspose.GIS für .NET API-Referenz"
description: "Geometry-Methode. Bestimmt, ob diese Geometrie innerhalb eines angegebenen Ausdehnungsbereichs liegt."
type: docs
weight: 450
url: /de/net/aspose.gis.geometries/geometry/within/
---
## Within(Extent) {#within}

Bestimmt, ob diese Geometrie innerhalb einer angegebenen Ausdehnung liegt.

```csharp
public bool Within(Extent extent)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Ausdehnung | Ausdehnung | Die Ausdehnung. |

### Rückgabewert

`true`, wenn diese Geometrie innerhalb des Ausdehnungsbereichs liegt; `false` sonst.

### Ausnahmen

| Ausnahme | Bedingung |
| --- | --- |
| ArgumentNullException | Argument ist `null`. |

### Siehe auch

* method [Contains](../../../aspose.gis/extent/contains/)
* class [Extent](../../../aspose.gis/extent/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)

---

## Within(IGeometry) {#within_1}

Bestimmt, ob diese Geometrie innerhalb einer angegebenen Geometrie liegt.

```csharp
public bool Within(IGeometry other)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| andere | IGeometry | Eine Geometrie. |

### Rückgabewert

`true`, wenn diese Geometrie "räumlich innerhalb" einer anderen Geometrie liegt. `false` sonst.

### Ausnahmen

| Ausnahme | Bedingung |
| --- | --- |
| ArgumentNullException | Argument ist `null`. |
| ArgumentException | Eine der Geometrien ist in einer Weise ungültig, dass der Vorgang nicht abgeschlossen werden kann. |
| ArgumentException | [`SpatialReferenceSystem`](../../igeometry/spatialreferencesystem/) der Geometrien sind nicht äquivalent. Sie können [`SpatialReferenceSystemTransformation`](../../../aspose.gis.spatialreferencing/spatialreferencesystemtransformation/) verwenden, um die Geometrien in dasselbe räumliche Referenzsystem zu konvertieren. |

## Bemerkungen

Diese Methode prüft, ob eine Geometrie innerhalb einer anderen liegt, basierend auf der DE-9IM-Schnittmatrix. Eine Geometrie liegt innerhalb einer anderen, wenn die andere Geometrie jeden Punkt der Geometrie enthält und die Innenräume der Geometrien sich überschneiden. Diese Methode ist äquivalent zu:

```csharp
this.Relate(other, "T*F**F***");
```

Siehe die OpenGIS Simple Features Specification für weitere Details zu DE-9IM und der "räumlich innerhalb"-Relation.

### Siehe auch

* method [SpatiallyContains](../../igeometry/spatiallycontains/)
* method [CoveredBy](../../igeometry/coveredby/)
* interface [IGeometry](../../igeometry/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)


