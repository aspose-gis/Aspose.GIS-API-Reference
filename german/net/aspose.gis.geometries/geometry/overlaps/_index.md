---
title: "Geometry.Overlaps"
second_title: "Aspose.GIS für .NET API-Referenz"
description: "Geometry-Methode. Bestimmt, ob diese Geometrie mit einer angegebenen Geometrie überlappt."
type: docs
weight: 290
url: /de/net/aspose.gis.geometries/geometry/overlaps/
---
## Geometry.Overlaps method

Bestimmt, ob diese Geometrie mit einer angegebenen Geometrie überlappt.

```csharp
public bool Overlaps(IGeometry other)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| andere | IGeometry | Eine Geometrie. |

### Rückgabewert

`true` wenn diese Geometrie eine "räumliche Überlappung" mit einer anderen Geometrie hat. `false` sonst.

### Ausnahmen

| Ausnahme | Bedingung |
| --- | --- |
| ArgumentNullException | Argument ist `null`. |
| ArgumentException | Eine der Geometrien ist in einer Weise ungültig, dass der Vorgang nicht abgeschlossen werden kann. |
| ArgumentException | [`SpatialReferenceSystem`](../../igeometry/spatialreferencesystem/) der Geometrien sind nicht äquivalent. Sie können [`SpatialReferenceSystemTransformation`](../../../aspose.gis.spatialreferencing/spatialreferencesystemtransformation/) verwenden, um die Geometrien in dasselbe räumliche Referenzsystem zu konvertieren. |

## Bemerkungen

Diese Methode prüft, ob Geometrien im Sinne der DE-9IM-Schnittmatrix überlappen. Zwei Geometrien überlappen, wenn sie einige, aber nicht alle inneren Punkte gemeinsam haben und die Schnittmenge der Geometrien die gleiche Dimension wie die Geometrien selbst hat. Für zwei Punkt-Geometrien oder zwei Oberflächen-Geometrien ist diese Methode äquivalent zu:

```csharp
this.Relate(other, "T*T***T**");
```

Für zwei Linien-Geometrien ist diese Methode äquivalent zu:

```csharp
this.Relate(other, "1*T***T**");
```

Für zwei Geometrien mit ungleicher [`Dimension`](../../igeometry/dimension/) gibt diese Methode immer `false` zurück. Siehe die OpenGIS Simple Features Specification für weitere Details zum DE-9IM und zur Beziehung "spatially overlaps".

### Siehe auch

* interface [IGeometry](../../igeometry/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)


