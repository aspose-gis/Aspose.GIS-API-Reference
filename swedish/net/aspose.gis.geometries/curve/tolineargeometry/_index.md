---
title: "Curve.ToLinearGeometry"
second_title: "Aspose.GIS för .NET API-referens"
description: "Curve‑metoden. Hämtar en ungefärlig eller motsvarande icke‑kurvversion av denna geometri med standardtoleransen"
type: docs
weight: 70
url: /sv/net/aspose.gis.geometries/curve/tolineargeometry/
---
## ToLinearGeometry() {#tolineargeometry_2}

Hämtar en ungefärlig eller ekvivalent icke-kurvversion av denna geometri med standard `tolerance`.

```csharp
public ILineString ToLinearGeometry()
```

### Returvärde

En [`ILineString`](../../ilinestring/) som approximerar eller är motsvarande denna kurva. Detta är motsvarigheten till [`ToLinearGeometry`](../../icurve/tolineargeometry/) med standard `tolerance`. Standardvärdet för `tolerance` beror på [`SpatialReferenceSystem`](../../../aspose.gis.spatialreferencing/spatialreferencesystem/) för denna geometri:  För projicerat SRS är toleransen 0,001 meter (i SRS‑enheter)  För geografiskt SRS är toleransen `1e-5` grader (i SRS‑enheter)  För okänt SRS är toleransen `1e-5`  För mer detaljer om vilka transformationer som tillämpas, se specifikationen för [`ToLinearGeometry`](../../icurve/tolineargeometry/).

### Undantag

| undantag | villkor |
| --- | --- |
| InvalidOperationException | Denna geometri är ogiltig på ett sådant sätt att operationen inte kan slutföras. |

### Se även

* interface [ILineString](../../ilinestring/)
* class [Curve](../)
* namespace [Aspose.Gis.Geometries](../../curve/)
* assembly [Aspose.GIS](../../../)

---

## ToLinearGeometry(double) {#tolineargeometry_3}

Hämtar en ungefärlig eller ekvivalent icke-kurvversion av denna geometri med den angivna `tolerance`.

```csharp
public ILineString ToLinearGeometry(double tolerance)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| tolerans | Double | Den `tolerans` som ska användas. Resultatet garanteras vara mindre än `tolerans` från den kurviga geometrin, såvida inte antalet punkter som behövs för att linjärisera geometrin överstiger per‑kvadrant‑maximaltalet, som för närvarande är 10000 punkter. |

### Returvärde

En [`ILineString`](../../ilinestring/) som approximerar eller är motsvarande denna kurva:  Om detta objekt är [`ILineString`](../../ilinestring/) självt är resultatet motsvarande detta objekt. Om detta objekt är [`ICircularString`](../../icircularstring/) är resultatet den cirkulära strängen linjäriserad med den angivna *toleransen*. Om detta objekt är [`ICompoundCurve`](../../icompoundcurve/) – alla kurvor från den linjäriseras och sammanfogas sedan till en [`ILineString`](../../ilinestring/).

### Undantag

| undantag | villkor |
| --- | --- |
| ArgumentOutOfRangeException | `tolerance` är mindre än eller lika med `0`. |
| InvalidOperationException | Denna geometri är ogiltig på ett sådant sätt att operationen inte kan slutföras. |

### Se även

* interface [ILineString](../../ilinestring/)
* class [Curve](../)
* namespace [Aspose.Gis.Geometries](../../curve/)
* assembly [Aspose.GIS](../../../)


