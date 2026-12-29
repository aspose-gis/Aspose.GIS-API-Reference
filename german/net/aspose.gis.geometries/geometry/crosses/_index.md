---
title: "Geometry.Crosses"
second_title: "Aspose.GIS für .NET API-Referenz"
description: "Geometry-Methode. Bestimmt, ob diese Geometrie und eine angegebene Geometrie sich kreuzen."
type: docs
weight: 170
url: /de/net/aspose.gis.geometries/geometry/crosses/
---
## Geometry.Crosses method

Bestimmt, ob diese Geometrie und eine angegebene Geometrie sich kreuzen.

```csharp
public bool Crosses(IGeometry other)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| andere | IGeometry | Eine Geometrie. |

### Rückgabewert

`true` wenn diese Geometrie eine "räumlich kreuzende" andere Geometrie ist. `false` sonst.

### Ausnahmen

| Ausnahme | Bedingung |
| --- | --- |
| ArgumentNullException | Argument ist `null`. |
| ArgumentException | Eine der Geometrien ist in einer Weise ungültig, dass der Vorgang nicht abgeschlossen werden kann. |
| ArgumentException | [`SpatialReferenceSystem`](../../igeometry/spatialreferencesystem/) der Geometrien sind nicht äquivalent. Sie können [`SpatialReferenceSystemTransformation`](../../../aspose.gis.spatialreferencing/spatialreferencesystemtransformation/) verwenden, um die Geometrien in dasselbe räumliche Referenzsystem zu konvertieren. |

## Bemerkungen

Diese Methode prüft, ob Geometrien sich im Sinne der DE-9IM-Schnittmatrix kreuzen. Zwei Geometrien kreuzen einander, wenn sie einige, aber nicht alle Innenpunkte gemeinsam haben und die Dimension der Schnittmenge kleiner ist als die Dimension mindestens einer der Geometrien. Das heißt: Zwei [`LineString`](../../linestring/) kreuzen sich, wenn sie ein 'X' bilden, ein LineString und ein [`Polygon`](../../polygon/) kreuzen sich, wenn der LineString durch das Innere eines Polygons verläuft. Siehe OpenGIS Simple Features Specification für weitere Details zu DE-9IM und der "räumlich kreuzenden" Relation.

### Siehe auch

* interface [IGeometry](../../igeometry/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)


