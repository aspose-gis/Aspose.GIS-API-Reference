---
title: "MultiCurve.ToLinearGeometry"
second_title: "Aspose.GIS für .NET API-Referenz"
description: "MultiCurve-Methode. Gibt eine approximative oder äquivalente nichtkurvige Version dieser Geometrie zurück, die die angegebene Toleranz verwendet"
type: docs
weight: 70
url: /de/net/aspose.gis.geometries/multicurve/tolineargeometry/
---
## ToLinearGeometry(double) {#tolineargeometry_5}

Ermittelt die approximative oder äquivalente nicht‑kurvige Version dieser Geometrie unter Verwendung der angegebenen `tolerance`.

```csharp
public IMultiLineString ToLinearGeometry(double tolerance)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Toleranz | Double | Die zu verwendende `tolerance`. Das Ergebnis ist garantiert weniger als `tolerance` von der gekrümmten Geometrie entfernt, es sei denn, die Anzahl der Punkte, die zur Lineariserung der Geometrie benötigt werden, überschreitet das pro Quadrant maximal zulässige Limit, das derzeit 10000 Punkte beträgt. |

### Rückgabewert

Ein [`IMultiLineString`](../../imultilinestring/), das diesem [`IMultiCurve`](../../imulticurve/) approximiert oder äquivalent ist: Wenn dieses Objekt selbst ein [`IMultiLineString`](../../imultilinestring/) ist, ist das Ergebnis diesem Objekt äquivalent. Wenn dieses Objekt kein [`IMultiLineString`](../../imultilinestring/) ist – alle Kurven werden linearisiert und ein neues `IMultiLineString` wird erstellt

### Ausnahmen

| Ausnahme | Bedingung |
| --- | --- |
| ArgumentOutOfRangeException | `tolerance` ist kleiner oder gleich `0`. |
| InvalidOperationException | Diese Geometrie ist in einer Weise ungültig, dass der Vorgang nicht abgeschlossen werden kann. |

### Siehe auch

* interface [IMultiLineString](../../imultilinestring/)
* class [MultiCurve](../)
* namespace [Aspose.Gis.Geometries](../../multicurve/)
* assembly [Aspose.GIS](../../../)

---

## ToLinearGeometry() {#tolineargeometry_4}

Ermittelt die approximative oder äquivalente nicht‑kurvige Version dieser Geometrie unter Verwendung der Standard‑`tolerance`.

```csharp
public IMultiLineString ToLinearGeometry()
```

### Rückgabewert

Ein [`IMultiLineString`](../../imultilinestring/), das diesem [`IMultiCurve`](../../imulticurve/) approximiert oder äquivalent ist. Dies ist das Äquivalent zu [`ToLinearGeometry`](../../imulticurve/tolineargeometry/) mit der Standard-`tolerance`. Der Standardwert von `tolerance` hängt vom [`SpatialReferenceSystem`](../../../aspose.gis.spatialreferencing/spatialreferencesystem/) dieser Geometrie ab: Für projizierte SRS beträgt die Toleranz 0,001 Meter (in SRS-Einheiten) Für geografische SRS beträgt die Toleranz `1e-5` Grad (in SRS-Einheiten) Für unbekannte SRS beträgt die Toleranz `1e-5` Weitere Details zu den angewendeten Transformationen finden Sie in der Spezifikation von [`ToLinearGeometry`](../../imulticurve/tolineargeometry/).

### Ausnahmen

| Ausnahme | Bedingung |
| --- | --- |
| InvalidOperationException | Diese Geometrie ist in einer Weise ungültig, dass der Vorgang nicht abgeschlossen werden kann. |

### Siehe auch

* interface [IMultiLineString](../../imultilinestring/)
* class [MultiCurve](../)
* namespace [Aspose.Gis.Geometries](../../multicurve/)
* assembly [Aspose.GIS](../../../)


