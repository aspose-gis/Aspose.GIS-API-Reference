---
title: "IGeometry.Overlaps"
second_title: "Aspose.GIS für .NET API-Referenz"
description: "IGeometry-Methode. Bestimmt, ob diese Geometrie mit einer angegebenen Geometrie überlappt"
type: docs
weight: 280
url: /de/net/aspose.gis.geometries/igeometry/overlaps/
---
## IGeometry.Overlaps method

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
| ArgumentException | [`SpatialReferenceSystem`](../spatialreferencesystem/) der Geometrien sind nicht äquivalent. Sie können [`SpatialReferenceSystemTransformation`](../../../aspose.gis.spatialreferencing/spatialreferencesystemtransformation/) verwenden, um Geometrien in dasselbe räumliche Referenzsystem zu konvertieren. |

## Bemerkungen

Diese Methode prüft, ob Geometrien im Sinne der DE-9IM-Schnittmatrix überlappen. Zwei Geometrien überlappen, wenn sie einige, aber nicht alle inneren Punkte gemeinsam haben und die Schnittmenge der Geometrien die gleiche Dimension wie die Geometrien selbst hat. Für zwei Punkt-Geometrien oder zwei Oberflächen-Geometrien ist diese Methode äquivalent zu:

```csharp
this.Relate(other, "T*T***T**");
```

Für zwei Linien-Geometrien ist diese Methode äquivalent zu:

```csharp
this.Relate(other, "1*T***T**");
```

Für zwei Geometrien mit ungleicher [`Dimension`](../dimension/) gibt diese Methode stets `false` zurück. Siehe die OpenGIS Simple Features Specification für weitere Details zu DE-9IM und der Beziehung \"spatially overlaps\".

### Siehe auch

* interface [IGeometry](../)
* namespace [Aspose.Gis.Geometries](../../igeometry/)
* assembly [Aspose.GIS](../../../)


