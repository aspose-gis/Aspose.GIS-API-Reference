---
title: "IGeometry.GetBuffer"
second_title: "Aspose.GIS für .NET API-Referenz"
description: "IGeometry-Methode. Berechnet einen Pufferbereich um diese Geometrie"
type: docs
weight: 200
url: /de/net/aspose.gis.geometries/igeometry/getbuffer/
---
## IGeometry.GetBuffer method

Berechnet einen Pufferbereich um diese Geometrie.

```csharp
public IGeometry GetBuffer(double distance, int quadrantSegments = 30)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| distance | Double | Die Breite des Pufferbereichs (in Einheiten des Spatial Reference). |
| quadrantSegments | Int32 | Anzahl der Segmente, die verwendet werden, um einen 90‑Grad‑Bogen zu approximieren. Je größer diese Zahl ist, desto besser wird die Annäherung an Kurven erzeugt. Standardwert ist 30. |

### Rückgabewert

Eine Geometrie, die alle Punkte darstellt, die sich innerhalb einer angegebenen Entfernung von dieser Geometrie befinden. Der Ergebnis‑Typ ist entweder [`Null`](../../geometry/null/), [`IPolygon`](../../ipolygon/) oder [`IMultiPolygon`](../../imultipolygon/).

### Ausnahmen

| Ausnahme | Bedingung |
| --- | --- |
| InvalidOperationException | Diese Geometrie ist in einer Weise ungültig, dass der Vorgang nicht abgeschlossen werden kann. |
| ArgumentOutOfRangeException | Quadrant‑Segmente sind kleiner oder gleich 0. |

### Siehe auch

* interface [IGeometry](../)
* namespace [Aspose.Gis.Geometries](../../igeometry/)
* assembly [Aspose.GIS](../../../)


