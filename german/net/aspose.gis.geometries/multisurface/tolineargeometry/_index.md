---
title: "MultiSurface.ToLinearGeometry"
second_title: "Aspose.GIS für .NET API-Referenz"
description: "MultiSurface Methode. Gibt eine ungefähre oder äquivalente nichtkurvige Version dieser Geometrie unter Verwendung der Standardtoleranz zurück"
type: docs
weight: 60
url: /de/net/aspose.gis.geometries/multisurface/tolineargeometry/
---
## ToLinearGeometry() {#tolineargeometry_4}

Ermittelt die approximative oder äquivalente nicht‑kurvige Version dieser Geometrie unter Verwendung der Standard‑`tolerance`.

```csharp
public IMultiPolygon ToLinearGeometry()
```

### Rückgabewert

Ein [`IMultiPolygon`](../../imultipolygon/), das diesem [`IMultiSurface`](../../imultisurface/) approximiert oder äquivalent ist. Dies ist das Äquivalent zu [`ToLinearGeometry`](../../imultisurface/tolineargeometry/) mit der Standard-`tolerance`. Der Wert der Standard-`tolerance` hängt vom [`SpatialReferenceSystem`](../../../aspose.gis.spatialreferencing/spatialreferencesystem/) dieser Geometrie ab:  Für projizierte SRS beträgt die Toleranz 0,001 Meter (in SRS-Einheiten)  Für geografische SRS beträgt die Toleranz `1e-5` Grad (in SRS-Einheiten)  Für unbekannte SRS beträgt die Toleranz `1e-5` Weitere Details zu den angewendeten Transformationen finden Sie in der Spezifikation von [`ToLinearGeometry`](../../imultisurface/tolineargeometry/).

### Ausnahmen

| Ausnahme | Bedingung |
| --- | --- |
| InvalidOperationException | Diese Geometrie ist in einer Weise ungültig, dass der Vorgang nicht abgeschlossen werden kann. |

### Siehe auch

* interface [IMultiPolygon](../../imultipolygon/)
* class [MultiSurface](../)
* namespace [Aspose.Gis.Geometries](../../multisurface/)
* assembly [Aspose.GIS](../../../)

---

## ToLinearGeometry(double) {#tolineargeometry_5}

Ermittelt die approximative oder äquivalente nicht‑kurvige Version dieser Geometrie unter Verwendung der angegebenen `tolerance`.

```csharp
public IMultiPolygon ToLinearGeometry(double tolerance)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Toleranz | Double | Die zu verwendende `tolerance`. Das Ergebnis ist garantiert weniger als `tolerance` von der gekrümmten Geometrie entfernt, es sei denn, die Anzahl der Punkte, die zur Lineariserung der Geometrie benötigt werden, überschreitet das pro Quadrant maximal zulässige Limit, das derzeit 10000 Punkte beträgt. |

### Rückgabewert

Ein [`IMultiPolygon`](../../imultipolygon/) das diesem [`IMultiSurface`](../../imultisurface/) approximiert oder äquivalent ist:  Wenn dieses Objekt selbst ein [`IMultiPolygon`](../../imultipolygon/) ist, ist das Ergebnis diesem Objekt äquivalent. Wenn dieses Objekt kein [`IMultiPolygon`](../../imultipolygon/) ist – werden alle Oberflächen linearisiert und ein neues `IMultiPolygon` wird erstellt.

### Ausnahmen

| Ausnahme | Bedingung |
| --- | --- |
| ArgumentOutOfRangeException | `tolerance` ist kleiner oder gleich `0`. |
| InvalidOperationException | Diese Geometrie ist in einer Weise ungültig, dass der Vorgang nicht abgeschlossen werden kann. |

### Siehe auch

* interface [IMultiPolygon](../../imultipolygon/)
* class [MultiSurface](../)
* namespace [Aspose.Gis.Geometries](../../multisurface/)
* assembly [Aspose.GIS](../../../)


