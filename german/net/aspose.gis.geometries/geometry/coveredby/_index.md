---
title: "Geometry.CoveredBy"
second_title: "Aspose.GIS für .NET API-Referenz"
description: "Geometry-Methode. Bestimmt, ob diese Geometrie von einer angegebenen Geometrie bedeckt wird."
type: docs
weight: 150
url: /de/net/aspose.gis.geometries/geometry/coveredby/
---
## Geometry.CoveredBy method

Bestimmt, ob diese Geometrie von einer angegebenen Geometrie überdeckt wird.

```csharp
public bool CoveredBy(IGeometry other)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| andere | IGeometry | Eine Geometrie. |

### Rückgabewert

`true` wenn diese Geometrie "spatially covered by" eine andere Geometrie ist. `false` sonst.

### Ausnahmen

| Ausnahme | Bedingung |
| --- | --- |
| ArgumentNullException | Argument ist `null`. |
| ArgumentException | Eine der Geometrien ist in einer Weise ungültig, dass der Vorgang nicht abgeschlossen werden kann. |
| ArgumentException | [`SpatialReferenceSystem`](../../igeometry/spatialreferencesystem/) der Geometrien sind nicht äquivalent. Sie können [`SpatialReferenceSystemTransformation`](../../../aspose.gis.spatialreferencing/spatialreferencesystemtransformation/) verwenden, um die Geometrien in dasselbe räumliche Referenzsystem zu konvertieren. |

## Bemerkungen

Diese Methode prüft, ob eine Geometrie von einer anderen im Hinblick auf die DE-9IM-Schnittmatrix bedeckt wird. Diese Methode ist äquivalent zu:

```csharp
other.Covers(this);
```

### Siehe auch

* method [SpatiallyContains](../../igeometry/spatiallycontains/)
* method [Covers](../../igeometry/covers/)
* interface [IGeometry](../../igeometry/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)


