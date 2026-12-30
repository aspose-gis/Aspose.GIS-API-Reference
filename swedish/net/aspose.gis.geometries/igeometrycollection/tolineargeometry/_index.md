---
title: "IGeometryCollection.ToLinearGeometry"
second_title: "Aspose.GIS för .NET API-referens"
description: "IGeometryCollection‑metoden. Hämtar en ungefärlig eller motsvarande icke‑kurvversion av denna geometri med standardtoleransen"
type: docs
weight: 60
url: /sv/net/aspose.gis.geometries/igeometrycollection/tolineargeometry/
---
## ToLinearGeometry() {#tolineargeometry}

Hämtar en ungefärlig eller ekvivalent icke-kurvversion av denna geometri med standard `tolerance`.

```csharp
public IGeometryCollection ToLinearGeometry()
```

### Returvärde

En geometri som inte innehåller några kurvgeometrier. Detta är motsvarigheten till `ToLinearGeometry` med standard `tolerance`. Standardvärdet för `tolerance` beror på [`SpatialReferenceSystem`](../../../aspose.gis.spatialreferencing/spatialreferencesystem/) för denna geometri:  För projicerat SRS är toleransen 0,001 meter (i SRS‑enheter)  För geografiskt SRS är toleransen `1e-5` grader (i SRS‑enheter)  För okänt SRS är toleransen `1e-5`  För mer detaljer om vilka transformationer som tillämpas, se specifikationen för `ToLinearGeometry`.

### Undantag

| undantag | villkor |
| --- | --- |
| InvalidOperationException | Denna geometri är ogiltig på ett sådant sätt att operationen inte kan slutföras. |

### Se även

* interface [IGeometryCollection](../)
* namespace [Aspose.Gis.Geometries](../../igeometrycollection/)
* assembly [Aspose.GIS](../../../)

---

## ToLinearGeometry(double) {#tolineargeometry_1}

Hämtar en ungefärlig eller ekvivalent icke-kurvversion av denna geometri med den angivna `tolerance`.

```csharp
public IGeometryCollection ToLinearGeometry(double tolerance)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| tolerans | Double | Den `tolerans` som ska användas. Resultatet garanteras vara mindre än `tolerans` från den kurviga geometrin, såvida inte antalet punkter som behövs för att linjärisera geometrin överstiger per‑kvadrant‑maximaltalet, som för närvarande är 10000 punkter. |

### Returvärde

En geometri som saknar kurvgeometrier. Följande transformationer tillämpas: CircularStrings linjäriseras (omvandlas till LineStrings med angiven *tolerance*), CompoundCurves slås ihop till `LineString`s, CurvePolygons omvandlas till Polygons, MultiCurves omvandlas till MultiCurves, MultiSurfaces omvandlas till MultiPolygons. Som resultat är [`HasCurveGeometry`](../../igeometry/hascurvegeometry/) för utdata-geometrin `false`.

### Undantag

| undantag | villkor |
| --- | --- |
| ArgumentOutOfRangeException | `tolerance` är mindre än eller lika med `0`. |
| InvalidOperationException | Denna geometri är ogiltig på ett sådant sätt att operationen inte kan slutföras. |

### Se även

* interface [IGeometryCollection](../)
* namespace [Aspose.Gis.Geometries](../../igeometrycollection/)
* assembly [Aspose.GIS](../../../)


