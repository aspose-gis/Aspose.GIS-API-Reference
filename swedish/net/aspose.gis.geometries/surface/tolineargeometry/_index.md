---
title: "Surface.ToLinearGeometry"
second_title: "Aspose.GIS för .NET API-referens"
description: "Surface-metod. Hämtar en ungefärlig eller motsvarande icke-kurv version av denna geometri med standardtoleransen"
type: docs
weight: 40
url: /sv/net/aspose.gis.geometries/surface/tolineargeometry/
---
## ToLinearGeometry() {#tolineargeometry_2}

Hämtar en ungefärlig eller ekvivalent icke-kurvversion av denna geometri med standard `tolerance`.

```csharp
public IPolygon ToLinearGeometry()
```

### Returvärde

En [`IPolygon`](../../ipolygon/) som approximerar eller motsvarar detta `ISurface`. Detta är motsvarigheten till [`ToLinearGeometry`](../../isurface/tolineargeometry/) med standard-`tolerance`. Standard-`tolerance`s värde beror på [`SpatialReferenceSystem`](../../../aspose.gis.spatialreferencing/spatialreferencesystem/) för denna geometri:  För projicerade SRS är toleransen 0,001 meter (i SRS-enheter)  För geografiska SRS är toleransen `1e-5` grader (i SRS-enheter)  För okända SRS är toleransen `1e-5`  För mer detaljer om vilka transformationer som tillämpas, se specifikationen för [`ToLinearGeometry`](../../isurface/tolineargeometry/).

### Undantag

| undantag | villkor |
| --- | --- |
| InvalidOperationException | Denna geometri är ogiltig på ett sådant sätt att operationen inte kan slutföras. |

### Se även

* interface [IPolygon](../../ipolygon/)
* class [Surface](../)
* namespace [Aspose.Gis.Geometries](../../surface/)
* assembly [Aspose.GIS](../../../)

---

## ToLinearGeometry(double) {#tolineargeometry_3}

Hämtar en ungefärlig eller ekvivalent icke-kurvversion av denna geometri med den angivna `tolerance`.

```csharp
public IPolygon ToLinearGeometry(double tolerance)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| tolerans | Double | Den `tolerans` som ska användas. Resultatet garanteras vara mindre än `tolerans` från den kurviga geometrin, såvida inte antalet punkter som behövs för att linjärisera geometrin överstiger per‑kvadrant‑maximaltalet, som för närvarande är 10000 punkter. |

### Returvärde

En [`IPolygon`](../../ipolygon/) som approximerar eller motsvarar detta `ISurface`:  Om detta objekt är [`IPolygon`](../../ipolygon/) själv är resultatet motsvarande detta objekt Om detta objekt inte är [`IPolygon`](../../ipolygon/) linjäriseras det och en [`IPolygon`](../../ipolygon/) skapas

### Undantag

| undantag | villkor |
| --- | --- |
| ArgumentOutOfRangeException | `tolerance` är mindre än eller lika med `0`. |
| InvalidOperationException | Denna geometri är ogiltig på ett sådant sätt att operationen inte kan slutföras. |

### Se även

* interface [IPolygon](../../ipolygon/)
* class [Surface](../)
* namespace [Aspose.Gis.Geometries](../../surface/)
* assembly [Aspose.GIS](../../../)


