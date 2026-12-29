---
title: "GeometryCollection.ToLinearGeometry"
second_title: "Aspose.GIS für .NET API-Referenz"
description: "GeometryCollection-Methode. Gibt eine approximative oder äquivalente nicht-krümmende Version dieser Geometrie zurück, die die Standardtoleranz verwendet"
type: docs
weight: 220
url: /de/net/aspose.gis.geometries/geometrycollection/tolineargeometry/
---
## ToLinearGeometry() {#tolineargeometry_2}

Ermittelt die approximative oder äquivalente nicht‑kurvige Version dieser Geometrie unter Verwendung der Standard‑`tolerance`.

```csharp
public IGeometryCollection ToLinearGeometry()
```

### Rückgabewert

Eine Geometrie, die keine Kurvengeometrien enthält. Dies ist das Äquivalent zu [`ToLinearGeometry`](../../igeometrycollection/tolineargeometry/) mit der Standard-`tolerance`. Der Wert der Standard-`tolerance` hängt vom [`SpatialReferenceSystem`](../../../aspose.gis.spatialreferencing/spatialreferencesystem/) dieser Geometrie ab:  Für projizierte SRS beträgt die Toleranz 0,001 Meter (in SRS‑Einheiten)  Für geografische SRS beträgt die Toleranz `1e-5` Grad (in SRS‑Einheiten)  Für unbekannte SRS beträgt die Toleranz `1e-5`  Weitere Details zu den angewendeten Transformationen finden Sie in der Spezifikation von [`ToLinearGeometry`](../../igeometrycollection/tolineargeometry/).

### Ausnahmen

| Ausnahme | Bedingung |
| --- | --- |
| InvalidOperationException | Diese Geometrie ist in einer Weise ungültig, dass der Vorgang nicht abgeschlossen werden kann. |

### Siehe auch

* interface [IGeometryCollection](../../igeometrycollection/)
* class [GeometryCollection](../)
* namespace [Aspose.Gis.Geometries](../../geometrycollection/)
* assembly [Aspose.GIS](../../../)

---

## ToLinearGeometry(double) {#tolineargeometry_3}

Ermittelt die approximative oder äquivalente nicht‑kurvige Version dieser Geometrie unter Verwendung der angegebenen `tolerance`.

```csharp
public IGeometryCollection ToLinearGeometry(double tolerance)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Toleranz | Double | Die zu verwendende `tolerance`. Das Ergebnis ist garantiert weniger als `tolerance` von der gekrümmten Geometrie entfernt. |

### Rückgabewert

Eine Geometrie, die keine Kurvengeometrien enthält. Die folgenden Transformationen werden angewendet: CircularStrings werden linearisiert (in LineStrings mit angegebenem *tolerance* umgewandelt) CompoundCurves werden zu `LineString`s zusammengeführt CurvePolygons werden in Polygone umgewandelt MultiCurves werden in MultiCurves umgewandelt MultiSurfaces werden in MultiPolygons umgewandelt Als Ergebnis ist [`HasCurveGeometry`](../../igeometry/hascurvegeometry/) der Ausgabegeometrie `false`.

### Ausnahmen

| Ausnahme | Bedingung |
| --- | --- |
| ArgumentOutOfRangeException | `tolerance` ist kleiner oder gleich `0`. |
| InvalidOperationException | Diese Geometrie ist in einer Weise ungültig, dass der Vorgang nicht abgeschlossen werden kann. |

### Siehe auch

* interface [IGeometryCollection](../../igeometrycollection/)
* class [GeometryCollection](../)
* namespace [Aspose.Gis.Geometries](../../geometrycollection/)
* assembly [Aspose.GIS](../../../)


