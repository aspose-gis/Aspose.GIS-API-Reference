---
title: "Geometry.Covers"
second_title: "Aspose.GIS für .NET API-Referenz"
description: "Geometry‑Methode. Bestimmt, ob diese Geometrie eine angegebene Geometrie abdeckt"
type: docs
weight: 160
url: /de/net/aspose.gis.geometries/geometry/covers/
---
## Geometry.Covers method

Bestimmt, ob diese Geometrie eine angegebene Geometrie überdeckt.

```csharp
public bool Covers(IGeometry other)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| andere | IGeometry | Eine Geometrie. |

### Rückgabewert

`true`, wenn diese Geometrie eine andere Geometrie "räumlich abdeckt". `false` sonst.

### Ausnahmen

| Ausnahme | Bedingung |
| --- | --- |
| ArgumentNullException | Argument ist `null`. |
| ArgumentException | Eine der Geometrien ist in einer Weise ungültig, dass der Vorgang nicht abgeschlossen werden kann. |
| ArgumentException | [`SpatialReferenceSystem`](../../igeometry/spatialreferencesystem/) der Geometrien sind nicht äquivalent. Sie können [`SpatialReferenceSystemTransformation`](../../../aspose.gis.spatialreferencing/spatialreferencesystemtransformation/) verwenden, um die Geometrien in dasselbe räumliche Referenzsystem zu konvertieren. |

## Bemerkungen

Diese Methode prüft, ob eine Geometrie eine andere im Sinne der DE-9IM‑Schnittmatrix abdeckt. Eine Geometrie deckt eine andere ab, wenn sie jeden Punkt der anderen Geometrie enthält. Diese Methode ist ähnlich zu [`SpatiallyContains`](../../igeometry/spatiallycontains/), gibt jedoch häufiger `true` zurück, da sie nicht zwischen Innen- und Randpunkten unterscheidet. Wenn also Geometrie A auf dem Rand von Geometrie B liegt, gibt [`SpatiallyContains`](../../igeometry/spatiallycontains/) `false` zurück, während diese Methode `true` liefert. Diese Methode ist äquivalent zu:

```csharp
this.Relate(other, "T*****FF*") || this.Relate(other, "*T****FF*") || this.Relate(other, "***T**FF*) || this.Relate(other, "***T*FF*");
```

### Siehe auch

* method [SpatiallyContains](../../igeometry/spatiallycontains/)
* method [CoveredBy](../../igeometry/coveredby/)
* interface [IGeometry](../../igeometry/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)


