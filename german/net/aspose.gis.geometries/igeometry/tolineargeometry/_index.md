---
title: "IGeometry.ToLinearGeometry"
second_title: "Aspose.GIS für .NET API-Referenz"
description: "IGeometry-Methode. Gibt eine approximative oder äquivalente nicht-krümmende Version dieser Geometrie unter Verwendung der Standardtoleranz zurück"
type: docs
weight: 350
url: /de/net/aspose.gis.geometries/igeometry/tolineargeometry/
---
## ToLinearGeometry() {#tolineargeometry}

Ermittelt die approximative oder äquivalente nicht‑kurvige Version dieser Geometrie unter Verwendung der Standard‑`tolerance`.

```csharp
public IGeometry ToLinearGeometry()
```

### Rückgabewert

Eine Geometrie, die keine Kurvengeometrien enthält. Dies entspricht `ToLinearGeometry` mit der Standard-`tolerance`. Die Standard-`tolerance` wird durch das [`SpatialReferenceSystem`](../spatialreferencesystem/) dieser Geometrie definiert:  Für projizierte SRS beträgt die Toleranz 0,001 Meter (in SRS‑Einheiten)  Für geografische SRS beträgt die Toleranz `1e-5` Grad (in SRS‑Einheiten)  Für unbekannte SRS beträgt die Toleranz `1e-5` Weitere Details zu den angewendeten Transformationen finden Sie in der `ToLinearGeometry`‑Spezifikation.

### Ausnahmen

| Ausnahme | Bedingung |
| --- | --- |
| InvalidOperationException | Diese Geometrie ist in einer Weise ungültig, dass der Vorgang nicht abgeschlossen werden kann. |

### Siehe auch

* interface [IGeometry](../)
* namespace [Aspose.Gis.Geometries](../../igeometry/)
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

Eine Geometrie, die keine Kurvengeometrien enthält. Die folgenden Transformationen werden angewendet: CircularStrings werden linearisiert (in LineStrings mit angegebenem *tolerance* umgewandelt) CompoundCurves werden zu `LineString`s zusammengeführt CurvePolygons werden in Polygone umgewandelt MultiCurves werden in MultiLineStrings umgewandelt MultiSurfaces werden in MultiPolygons umgewandelt  Als Ergebnis ist [`HasCurveGeometry`](../hascurvegeometry/) der Ausgabegometrie `false`.

### Ausnahmen

| Ausnahme | Bedingung |
| --- | --- |
| ArgumentOutOfRangeException | `tolerance` ist kleiner oder gleich `0`. |
| InvalidOperationException | Diese Geometrie ist in einer Weise ungültig, dass der Vorgang nicht abgeschlossen werden kann. |

### Siehe auch

* interface [IGeometry](../)
* namespace [Aspose.Gis.Geometries](../../igeometry/)
* assembly [Aspose.GIS](../../../)


