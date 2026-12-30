---
title: "IMultiCurve.ToLinearGeometry"
second_title: "Aspose.GIS för .NET API-referens"
description: "IMultiCurve‑metoden. Hämtar en approximativ eller motsvarande icke‑kurv version av denna geometri med standardtoleransen"
type: docs
weight: 20
url: /sv/net/aspose.gis.geometries/imulticurve/tolineargeometry/
---
## ToLinearGeometry() {#tolineargeometry}

Hämtar en ungefärlig eller ekvivalent icke-kurvversion av denna geometri med standard `tolerance`.

```csharp
public IMultiLineString ToLinearGeometry()
```

### Returvärde

En [`IMultiLineString`](../../imultilinestring/) som approximerar eller är motsvarande detta [`IMultiCurve`](../). Detta är motsvarigheten till `ToLinearGeometry` med standard‑`tolerance`. Standardvärdet för `tolerance` beror på [`SpatialReferenceSystem`](../../../aspose.gis.spatialreferencing/spatialreferencesystem/) för denna geometri:  För projicerat SRS är toleransen 0,001 meter (i SRS‑enheter)  För geografiskt SRS är toleransen `1e-5` grader (i SRS‑enheter)  För okänt SRS är toleransen `1e-5`  För mer detaljer om vilka transformationer som tillämpas, se specifikationen för `ToLinearGeometry`.

### Undantag

| undantag | villkor |
| --- | --- |
| InvalidOperationException | Denna geometri är ogiltig på ett sådant sätt att operationen inte kan slutföras. |

### Se även

* interface [IMultiLineString](../../imultilinestring/)
* interface [IMultiCurve](../)
* namespace [Aspose.Gis.Geometries](../../imulticurve/)
* assembly [Aspose.GIS](../../../)

---

## ToLinearGeometry(double) {#tolineargeometry_1}

Hämtar en ungefärlig eller ekvivalent icke-kurvversion av denna geometri med den angivna `tolerance`.

```csharp
public IMultiLineString ToLinearGeometry(double tolerance)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| tolerans | Double | Den `tolerans` som ska användas. Resultatet garanteras vara mindre än `tolerans` från den kurviga geometrin, såvida inte antalet punkter som behövs för att linjärisera geometrin överstiger per‑kvadrant‑maximaltalet, som för närvarande är 10000 punkter. |

### Returvärde

En [`IMultiLineString`](../../imultilinestring/) som approximerar eller är motsvarande detta [`IMultiCurve`](../):  Om detta objekt är [`IMultiLineString`](../../imultilinestring/) självt är resultatet motsvarande detta objekt. Om detta objekt inte är [`IMultiLineString`](../../imultilinestring/) – alla kurvor linjäriseras och en ny `IMultiLineString` skapas.

### Undantag

| undantag | villkor |
| --- | --- |
| ArgumentOutOfRangeException | `tolerance` är mindre än eller lika med `0`. |
| InvalidOperationException | Denna geometri är ogiltig på ett sådant sätt att operationen inte kan slutföras. |

### Se även

* interface [IMultiLineString](../../imultilinestring/)
* interface [IMultiCurve](../)
* namespace [Aspose.Gis.Geometries](../../imulticurve/)
* assembly [Aspose.GIS](../../../)


