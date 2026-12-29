---
title: "IGeometry.Intersects"
second_title: "Aspose.GIS für .NET API-Referenz"
description: "IGeometry-Methode. Bestimmt, ob diese Geometrie einen angegebenen Ausdehnungsbereich schneidet"
type: docs
weight: 270
url: /de/net/aspose.gis.geometries/igeometry/intersects/
---
## Intersects(Extent) {#intersects}

Bestimmt, ob diese Geometrie eine angegebene Ausdehnung schneidet.

```csharp
public bool Intersects(Extent extent)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Ausdehnung | Ausdehnung | Die Ausdehnung. |

### Rückgabewert

`true` wenn diese Geometrie die Ausdehnung schneidet; `false` sonst.

### Ausnahmen

| Ausnahme | Bedingung |
| --- | --- |
| ArgumentNullException | Argument ist `null`. |

### Siehe auch

* method [Intersects](../../../aspose.gis/extent/intersects/)
* class [Extent](../../../aspose.gis/extent/)
* interface [IGeometry](../)
* namespace [Aspose.Gis.Geometries](../../igeometry/)
* assembly [Aspose.GIS](../../../)

---

## Intersects(IGeometry) {#intersects_1}

Bestimmt, ob diese Geometrie und eine angegebene Geometrie sich schneiden.

```csharp
public bool Intersects(IGeometry other)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| andere | IGeometry | Eine Geometrie. |

### Rückgabewert

`true` wenn diese Geometrie "spatially intersects" eine andere Geometrie schneidet. `false` sonst.

### Ausnahmen

| Ausnahme | Bedingung |
| --- | --- |
| ArgumentNullException | Argument ist `null`. |
| ArgumentException | Eine der Geometrien ist in einer Weise ungültig, dass der Vorgang nicht abgeschlossen werden kann. |
| ArgumentException | [`SpatialReferenceSystem`](../spatialreferencesystem/) der Geometrien sind nicht äquivalent. Sie können [`SpatialReferenceSystemTransformation`](../../../aspose.gis.spatialreferencing/spatialreferencesystemtransformation/) verwenden, um Geometrien in dasselbe räumliche Referenzsystem zu konvertieren. |

## Bemerkungen

Diese Methode ist äquivalent zu:

```csharp
!this.Disjoint(other);
```

Dies ist die Negation von [`Disjoint`](../disjoint/). Siehe [`Disjoint`](../disjoint/) für weitere Details.

### Siehe auch

* interface [IGeometry](../)
* namespace [Aspose.Gis.Geometries](../../igeometry/)
* assembly [Aspose.GIS](../../../)


