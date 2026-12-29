---
title: "IGeometry.Touches"
second_title: "Aspose.GIS für .NET API-Referenz"
description: "IGeometry-Methode. Bestimmt, ob diese Geometrie und eine angegebene Geometrie sich berühren"
type: docs
weight: 360
url: /de/net/aspose.gis.geometries/igeometry/touches/
---
## IGeometry.Touches method

Bestimmt, ob diese Geometrie und eine angegebene Geometrie sich berühren.

```csharp
public bool Touches(IGeometry other)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| andere | IGeometry | Eine Geometrie. |

### Rückgabewert

`true` wenn diese Geometry "räumlich berührt" eine andere Geometry. `false` sonst.

### Ausnahmen

| Ausnahme | Bedingung |
| --- | --- |
| ArgumentNullException | Argument ist `null`. |
| ArgumentException | Eine der Geometrien ist in einer Weise ungültig, dass der Vorgang nicht abgeschlossen werden kann. |
| ArgumentException | [`SpatialReferenceSystem`](../spatialreferencesystem/) der Geometrien sind nicht äquivalent. Sie können [`SpatialReferenceSystemTransformation`](../../../aspose.gis.spatialreferencing/spatialreferencesystemtransformation/) verwenden, um Geometrien in dasselbe räumliche Referenzsystem zu konvertieren. |

## Bemerkungen

Diese Methode prüft, ob Geometrien sich gemäß der DE-9IM-Schnittmatrix berühren. Zwei Geometrien berühren sich, wenn sie mindestens einen gemeinsamen Randpunkt haben, aber keine Innenpunkte. Das heißt: Zwei [`LineString`](../../linestring/)s berühren sich, wenn sie einen Endpunkt teilen, aber kein Segment, zwei Polygone berühren sich, wenn sie einen Teil des äußeren oder inneren Rings teilen, aber ihre Innenbereiche nicht überlappen. Diese Methode ist äquivalent zu:

```csharp
this.Relate(other, "FT*******") || this.Relate(other, "F**T*****") || this.Relate(other, "F***T****");
```

Siehe die OpenGIS Simple Features Specification für weitere Details zur DE-9IM und der "räumlich berührt"-Relation.

### Siehe auch

* interface [IGeometry](../)
* namespace [Aspose.Gis.Geometries](../../igeometry/)
* assembly [Aspose.GIS](../../../)


