---
title: "Geometry.SpatiallyEquals"
second_title: "Aspose.GIS für .NET API-Referenz"
description: "Geometry‑Methode. Bestimmt, ob diese Geometrie räumlich gleich einer angegebenen Geometrie ist"
type: docs
weight: 370
url: /de/net/aspose.gis.geometries/geometry/spatiallyequals/
---
## Geometry.SpatiallyEquals method

Bestimmt, ob diese Geometrie einer angegebenen Geometrie räumlich gleich ist.

```csharp
public bool SpatiallyEquals(IGeometry other)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| andere | IGeometry | Eine Geometrie. |

### Rückgabewert

`true`, wenn diese Geometrie "räumlich gleich" der angegebenen Geometrie ist. `false` sonst.

### Ausnahmen

| Ausnahme | Bedingung |
| --- | --- |
| ArgumentNullException | Argument ist `null`. |
| ArgumentException | Eine der Geometrien ist in einer Weise ungültig, dass der Vorgang nicht abgeschlossen werden kann. |
| ArgumentException | [`SpatialReferenceSystem`](../../igeometry/spatialreferencesystem/) der Geometrien sind nicht äquivalent. Sie können [`SpatialReferenceSystemTransformation`](../../../aspose.gis.spatialreferencing/spatialreferencesystemtransformation/) verwenden, um die Geometrien in dasselbe räumliche Referenzsystem zu konvertieren. |

## Bemerkungen

Diese Methode prüft die Gleichheit anhand der DE-9IM‑Schnittmatrix. Sie hängt nicht von der Reihenfolge der Komponenten ab (z. B. der Reihenfolge der Innenringe in einem Polygon), Z‑ und M‑Werten. Im Wesentlichen prüft sie, ob zwei Geometrien denselben "Raum" belegen, wenn sie auf einen zweidimensionalen Raum projiziert werden. Diese Methode ist äquivalent zu:

```csharp
this.Relate(other, "T*F**FFF*");
```

Siehe die OpenGIS Simple Features Specification für weitere Details zu DE-9IM.

### Siehe auch

* interface [IGeometry](../../igeometry/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)


