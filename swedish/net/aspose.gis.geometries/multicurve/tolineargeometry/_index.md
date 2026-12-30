---
title: "MultiCurve.ToLinearGeometry"
second_title: "Aspose.GIS för .NET API-referens"
description: "MultiCurve method. Hämtar en approximativ eller ekvivalent icke‑kurvversion av denna geometri med angiven tolerans"
type: docs
weight: 70
url: /sv/net/aspose.gis.geometries/multicurve/tolineargeometry/
---
## ToLinearGeometry(double) {#tolineargeometry_5}

Hämtar en ungefärlig eller ekvivalent icke-kurvversion av denna geometri med den angivna `tolerance`.

```csharp
public IMultiLineString ToLinearGeometry(double tolerance)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| tolerans | Double | Den `tolerans` som ska användas. Resultatet garanteras vara mindre än `tolerans` från den kurviga geometrin, såvida inte antalet punkter som behövs för att linjärisera geometrin överstiger per‑kvadrant‑maximaltalet, som för närvarande är 10000 punkter. |

### Returvärde

En [`IMultiLineString`](../../imultilinestring/) som approximerar eller är ekvivalent till detta [`IMultiCurve`](../../imulticurve/):  Om detta objekt är [`IMultiLineString`](../../imultilinestring/) självt är resultatet ekvivalent med detta objekt. Om detta objekt inte är [`IMultiLineString`](../../imultilinestring/) - alla kurvor linjäriseras och en ny `IMultiLineString` skapas

### Undantag

| undantag | villkor |
| --- | --- |
| ArgumentOutOfRangeException | `tolerance` är mindre än eller lika med `0`. |
| InvalidOperationException | Denna geometri är ogiltig på ett sådant sätt att operationen inte kan slutföras. |

### Se även

* interface [IMultiLineString](../../imultilinestring/)
* class [MultiCurve](../)
* namespace [Aspose.Gis.Geometries](../../multicurve/)
* assembly [Aspose.GIS](../../../)

---

## ToLinearGeometry() {#tolineargeometry_4}

Hämtar en ungefärlig eller ekvivalent icke-kurvversion av denna geometri med standard `tolerance`.

```csharp
public IMultiLineString ToLinearGeometry()
```

### Returvärde

En [`IMultiLineString`](../../imultilinestring/) som approximerar eller är ekvivalent till detta [`IMultiCurve`](../../imulticurve/). Detta är ekvivalent med [`ToLinearGeometry`](../../imulticurve/tolineargeometry/) med standard `tolerance`. Standardvärdet för `tolerance` beror på [`SpatialReferenceSystem`](../../../aspose.gis.spatialreferencing/spatialreferencesystem/) för denna geometri:  För projicerade SRS är toleransen 0,001 meter (i SRS‑enheter)  För geografiska SRS är toleransen `1e-5` grader (i SRS‑enheter)  För okända SRS är toleransen `1e-5`  För mer detaljer om vilka transformationer som tillämpas, se specifikationen för [`ToLinearGeometry`](../../imulticurve/tolineargeometry/).

### Undantag

| undantag | villkor |
| --- | --- |
| InvalidOperationException | Denna geometri är ogiltig på ett sådant sätt att operationen inte kan slutföras. |

### Se även

* interface [IMultiLineString](../../imultilinestring/)
* class [MultiCurve](../)
* namespace [Aspose.Gis.Geometries](../../multicurve/)
* assembly [Aspose.GIS](../../../)


