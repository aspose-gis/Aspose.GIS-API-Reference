---
title: "ICurve.ToLinearGeometry"
second_title: "Aspose.GIS für .NET API-Referenz"
description: "ICurve-Methode. Gibt eine approximative oder äquivalente nichtkurvige Version dieser Geometrie zurück, die die Standardtoleranz verwendet."
type: docs
weight: 50
url: /de/net/aspose.gis.geometries/icurve/tolineargeometry/
---
## ToLinearGeometry() {#tolineargeometry}

Ermittelt die approximative oder äquivalente nicht‑kurvige Version dieser Geometrie unter Verwendung der Standard‑`tolerance`.

```csharp
public ILineString ToLinearGeometry()
```

### Rückgabewert

Ein [`ILineString`](../../ilinestring/), das diese Kurve annähert oder ihr äquivalent ist. Dies ist das Äquivalent zu `ToLinearGeometry` mit der Standard-`tolerance`. Der Wert der Standard-`tolerance` hängt vom [`SpatialReferenceSystem`](../../../aspose.gis.spatialreferencing/spatialreferencesystem/) dieser Geometrie ab:  Für projizierte SRS beträgt die Toleranz 0,001 Meter (in SRS‑Einheiten)  Für geografische SRS beträgt die Toleranz `1e-5` Grad (in SRS‑Einheiten)  Für unbekannte SRS beträgt die Toleranz `1e-5`  Weitere Details zu den angewendeten Transformationen finden Sie in der Spezifikation von `ToLinearGeometry`.

### Ausnahmen

| Ausnahme | Bedingung |
| --- | --- |
| InvalidOperationException | Diese Geometrie ist in einer Weise ungültig, dass der Vorgang nicht abgeschlossen werden kann. |

### Siehe auch

* interface [ILineString](../../ilinestring/)
* interface [ICurve](../)
* namespace [Aspose.Gis.Geometries](../../icurve/)
* assembly [Aspose.GIS](../../../)

---

## ToLinearGeometry(double) {#tolineargeometry_1}

Ermittelt die approximative oder äquivalente nicht‑kurvige Version dieser Geometrie unter Verwendung der angegebenen `tolerance`.

```csharp
public ILineString ToLinearGeometry(double tolerance)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Toleranz | Double | Die zu verwendende `tolerance`. Das Ergebnis ist garantiert weniger als `tolerance` von der gekrümmten Geometrie entfernt, es sei denn, die Anzahl der Punkte, die zur Lineariserung der Geometrie benötigt werden, überschreitet das pro Quadrant maximal zulässige Limit, das derzeit 10000 Punkte beträgt. |

### Rückgabewert

Ein [`ILineString`](../../ilinestring/), das diese Kurve annähert oder ihr äquivalent ist:  Wenn dieses Objekt selbst ein [`ILineString`](../../ilinestring/) ist, ist das Ergebnis diesem Objekt äquivalent. Wenn dieses Objekt ein [`ICircularString`](../../icircularstring/) ist, ist das Ergebnis die mit der angegebenen *tolerance* linearisierte Kreislinie. Wenn dieses Objekt ein [`ICompoundCurve`](../../icompoundcurve/) ist – werden alle Kurven daraus linearisiert und anschließend zu einem [`ILineString`](../../ilinestring/) zusammengeführt.

### Ausnahmen

| Ausnahme | Bedingung |
| --- | --- |
| ArgumentOutOfRangeException | `tolerance` ist kleiner oder gleich `0`. |
| InvalidOperationException | Diese Geometrie ist in einer Weise ungültig, dass der Vorgang nicht abgeschlossen werden kann. |

### Siehe auch

* interface [ILineString](../../ilinestring/)
* interface [ICurve](../)
* namespace [Aspose.Gis.Geometries](../../icurve/)
* assembly [Aspose.GIS](../../../)


