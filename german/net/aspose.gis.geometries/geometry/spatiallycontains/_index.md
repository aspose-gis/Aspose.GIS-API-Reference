---
title: "Geometry.SpatiallyContains"
second_title: "Aspose.GIS für .NET API-Referenz"
description: "Geometry-Methode. Bestimmt, ob diese Geometrie eine angegebene Geometrie räumlich enthält."
type: docs
weight: 360
url: /de/net/aspose.gis.geometries/geometry/spatiallycontains/
---
## Geometry.SpatiallyContains method

Bestimmt, ob diese Geometrie eine angegebene Geometrie räumlich enthält.

```csharp
public bool SpatiallyContains(IGeometry other)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| andere | IGeometry | Eine Geometrie. |

### Rückgabewert

`true` wenn diese Geometrie "räumlich enthält" eine andere Geometrie. `false` sonst.

### Ausnahmen

| Ausnahme | Bedingung |
| --- | --- |
| ArgumentNullException | Argument ist `null`. |
| ArgumentException | Eine der Geometrien ist in einer Weise ungültig, dass der Vorgang nicht abgeschlossen werden kann. |
| ArgumentException | [`SpatialReferenceSystem`](../../igeometry/spatialreferencesystem/) der Geometrien sind nicht äquivalent. Sie können [`SpatialReferenceSystemTransformation`](../../../aspose.gis.spatialreferencing/spatialreferencesystemtransformation/) verwenden, um die Geometrien in dasselbe räumliche Referenzsystem zu konvertieren. |

## Bemerkungen

Diese Methode prüft, ob eine Geometrie eine andere im Sinne der DE-9IM-Schnittmatrix enthält. Diese Methode ist äquivalent zu:

```csharp
other.Within(this);
```

### Siehe auch

* method [Within](../../igeometry/within/)
* method [Covers](../../igeometry/covers/)
* interface [IGeometry](../../igeometry/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)


