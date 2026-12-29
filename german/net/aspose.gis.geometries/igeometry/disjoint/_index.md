---
title: "IGeometry.Disjoint"
second_title: "Aspose.GIS für .NET API-Referenz"
description: "IGeometry-Methode. Bestimmt, ob diese Geometrie von einer angegebenen Geometrie disjunkt ist"
type: docs
weight: 180
url: /de/net/aspose.gis.geometries/igeometry/disjoint/
---
## IGeometry.Disjoint method

Bestimmt, ob diese Geometrie von einer angegebenen Geometrie disjunkt ist.

```csharp
public bool Disjoint(IGeometry other)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| andere | IGeometry | Eine Geometrie. |

### Rückgabewert

`true` wenn diese Geometrie "räumlich disjunkt" von einer anderen Geometrie ist. `false` sonst.

### Ausnahmen

| Ausnahme | Bedingung |
| --- | --- |
| ArgumentNullException | Argument ist `null`. |
| ArgumentException | Eine der Geometrien ist in einer Weise ungültig, dass der Vorgang nicht abgeschlossen werden kann. |
| ArgumentException | [`SpatialReferenceSystem`](../spatialreferencesystem/) der Geometrien sind nicht äquivalent. Sie können [`SpatialReferenceSystemTransformation`](../../../aspose.gis.spatialreferencing/spatialreferencesystemtransformation/) verwenden, um Geometrien in dasselbe räumliche Referenzsystem zu konvertieren. |

## Bemerkungen

Diese Methode prüft, ob Geometrien im Sinne der DE-9IM-Schnittmatrix disjunkt sind. Im Wesentlichen testet sie, ob zwei Geometrien keine gemeinsamen Punkte haben. Diese Methode ist äquivalent zu:

```csharp
this.Relate(other, "FF*FF****");
```

Siehe die OpenGIS Simple Features Specification für weitere Details zu DE-9IM.

### Siehe auch

* method [Intersects](../intersects/)
* interface [IGeometry](../)
* namespace [Aspose.Gis.Geometries](../../igeometry/)
* assembly [Aspose.GIS](../../../)


