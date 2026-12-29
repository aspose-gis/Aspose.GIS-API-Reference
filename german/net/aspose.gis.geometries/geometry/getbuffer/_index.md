---
title: "Geometry.GetBuffer"
second_title: "Aspose.GIS für .NET API-Referenz"
description: "Geometry‑Methode. Berechnet einen Pufferbereich um diese Geometrie"
type: docs
weight: 210
url: /de/net/aspose.gis.geometries/geometry/getbuffer/
---
## Geometry.GetBuffer method

Berechnet einen Pufferbereich um diese Geometrie.

```csharp
public IGeometry GetBuffer(double distance, int quadrantSegments = 30)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| distance | Double | Die Breite des Pufferbereichs. |
| quadrantSegments | Int32 | Anzahl der Segmente, die verwendet werden, um einen 90‑Grad‑Bogen zu approximieren. Je größer diese Zahl ist, desto besser wird die Annäherung an Kurven erzeugt. Standardwert ist 30. |

### Rückgabewert

Eine Geometrie, die alle Punkte darstellt, die innerhalb einer angegebenen Entfernung zu dieser Geometrie liegen. Der Ergebnis‑Typ ist entweder [`Null`](../null/), [`IPolygon`](../../ipolygon/) oder [`IMultiPolygon`](../../imultipolygon/).

### Ausnahmen

| Ausnahme | Bedingung |
| --- | --- |
| InvalidOperationException | Diese Geometrie ist in einer Weise ungültig, dass der Vorgang nicht abgeschlossen werden kann. |
| ArgumentOutOfRangeException | Quadrant‑Segmente sind kleiner oder gleich 0. |

### Siehe auch

* interface [IGeometry](../../igeometry/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)


