---
title: "IGeometry.Covers"
second_title: "Aspose.GIS für .NET API-Referenz"
description: "IGeometry-Methode. Bestimmt, ob diese Geometrie eine angegebene Geometrie abdeckt"
type: docs
weight: 150
url: /de/net/aspose.gis.geometries/igeometry/covers/
---
## IGeometry.Covers method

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
| ArgumentException | [`SpatialReferenceSystem`](../spatialreferencesystem/) der Geometrien sind nicht äquivalent. Sie können [`SpatialReferenceSystemTransformation`](../../../aspose.gis.spatialreferencing/spatialreferencesystemtransformation/) verwenden, um Geometrien in dasselbe räumliche Referenzsystem zu konvertieren. |

## Bemerkungen

Diese Methode prüft, ob eine Geometrie eine andere im Hinblick auf die DE-9IM-Intersecti­onsmatrix abdeckt. Eine Geometrie deckt eine andere ab, wenn sie jeden Punkt der anderen Geometrie enthält. Diese Methode ist ähnlich zu [`SpatiallyContains`](../spatiallycontains/), gibt jedoch `true` häufiger zurück, da sie nicht zwischen Innen‑ und Randpunkten unterscheidet. Wenn also Geometrie A auf dem Rand von Geometrie B liegt, gibt [`SpatiallyContains`](../spatiallycontains/) `false` zurück, während diese Methode `true` zurückgibt. Diese Methode ist äquivalent zu:

```csharp
this.Relate(other, "T*****FF*") || this.Relate(other, "*T****FF*") || this.Relate(other, "***T**FF*) || this.Relate(other, "***T*FF*");
```

### Siehe auch

* method [SpatiallyContains](../spatiallycontains/)
* method [CoveredBy](../coveredby/)
* interface [IGeometry](../)
* namespace [Aspose.Gis.Geometries](../../igeometry/)
* assembly [Aspose.GIS](../../../)


