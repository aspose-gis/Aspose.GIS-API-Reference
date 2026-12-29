---
title: "Geometry.ToLinearGeometry"
second_title: "Aspose.GIS für .NET API-Referenz"
description: "Geometry-Methode. Gibt eine approximative oder äquivalente nicht gekrümmte Version dieser Geometrie zurück, wobei die Standardtoleranz verwendet wird"
type: docs
weight: 400
url: /de/net/aspose.gis.geometries/geometry/tolineargeometry/
---
## ToLinearGeometry() {#tolineargeometry}

Ermittelt die approximative oder äquivalente nicht‑kurvige Version dieser Geometrie unter Verwendung der Standard‑`tolerance`.

```csharp
public IGeometry ToLinearGeometry()
```

### Rückgabewert

Eine Geometrie, die keine Kurvengeometrien enthält. Dies ist das Äquivalent zu [`ToLinearGeometry`](../../igeometry/tolineargeometry/) mit der Standard-`tolerance`. Die Standard-`tolerance` wird durch das [`SpatialReferenceSystem`](../../igeometry/spatialreferencesystem/) dieser Geometrie definiert:  Für projizierte SRS beträgt die Toleranz 0,001 Meter (in SRS-Einheiten)  Für geografische SRS beträgt die Toleranz `1e-5` Grad (in SRS-Einheiten)  Für unbekannte SRS beträgt die Toleranz `1e-5`  Weitere Details zu den angewendeten Transformationen finden Sie in der Spezifikation von [`ToLinearGeometry`](../../igeometry/tolineargeometry/).

### Ausnahmen

| Ausnahme | Bedingung |
| --- | --- |
| InvalidOperationException | Diese Geometrie ist in einer Weise ungültig, dass der Vorgang nicht abgeschlossen werden kann. |

### Siehe auch

* interface [IGeometry](../../igeometry/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)

---

## ToLinearGeometry(double) {#tolineargeometry_1}

Ermittelt die approximative oder äquivalente nicht‑kurvige Version dieser Geometrie unter Verwendung der angegebenen `tolerance`.

```csharp
public IGeometry ToLinearGeometry(double tolerance)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Toleranz | Double | Die zu verwendende `tolerance`. Das Ergebnis ist garantiert weniger als `tolerance` von der gekrümmten Geometrie entfernt, es sei denn, die für die Lineariserung der Geometrie benötigte Punktzahl überschreitet das pro Quadrant maximal zulässige Limit, das derzeit 10000 Punkte beträgt. |

### Rückgabewert

Eine Geometrie, die keine Kurvengeometrien enthält. Die folgenden Transformationen werden angewendet: CircularStrings werden linearisiert (in LineStrings mit angegebenem *tolerance* umgewandelt) CompoundCurves werden zu `LineString`s zusammengeführt CurvePolygons werden in Polygone umgewandelt MultiCurves werden in MultiLineStrings umgewandelt MultiSurfaces werden in MultiPolygons umgewandelt  Als Ergebnis ist [`HasCurveGeometry`](../../igeometry/hascurvegeometry/) der Ausgabegometrie `false`.

### Ausnahmen

| Ausnahme | Bedingung |
| --- | --- |
| ArgumentOutOfRangeException | `tolerance` ist kleiner oder gleich `0`. |
| InvalidOperationException | Diese Geometrie ist in einer Weise ungültig, dass der Vorgang nicht abgeschlossen werden kann. |

### Siehe auch

* interface [IGeometry](../../igeometry/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)


