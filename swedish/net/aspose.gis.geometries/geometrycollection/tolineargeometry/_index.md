---
title: "GeometryCollection.ToLinearGeometry"
second_title: "Aspose.GIS för .NET API-referens"
description: "GeometryCollection-metod. Hämtar en ungefärlig eller motsvarande icke-kurvversion av denna geometri med standardtoleransen"
type: docs
weight: 220
url: /sv/net/aspose.gis.geometries/geometrycollection/tolineargeometry/
---
## ToLinearGeometry() {#tolineargeometry_2}

Hämtar en ungefärlig eller ekvivalent icke-kurvversion av denna geometri med standard `tolerance`.

```csharp
public IGeometryCollection ToLinearGeometry()
```

### Returvärde

En geometri som saknar kurvgeometrier. Detta är motsvarigheten till [`ToLinearGeometry`](../../igeometrycollection/tolineargeometry/) med standard-`tolerance`. Standard-`tolerance`s värde beror på [`SpatialReferenceSystem`](../../../aspose.gis.spatialreferencing/spatialreferencesystem/) för denna geometri:  För projicerade SRS är toleransen 0,001 meter (i SRS-enheter)  För geografiska SRS är toleransen `1e-5` grader (i SRS-enheter)  För okända SRS är toleransen `1e-5`  För mer detaljer om vilka transformationer som tillämpas, se specifikationen för [`ToLinearGeometry`](../../igeometrycollection/tolineargeometry/).

### Undantag

| undantag | villkor |
| --- | --- |
| InvalidOperationException | Denna geometri är ogiltig på ett sådant sätt att operationen inte kan slutföras. |

### Se även

* interface [IGeometryCollection](../../igeometrycollection/)
* class [GeometryCollection](../)
* namespace [Aspose.Gis.Geometries](../../geometrycollection/)
* assembly [Aspose.GIS](../../../)

---

## ToLinearGeometry(double) {#tolineargeometry_3}

Hämtar en ungefärlig eller ekvivalent icke-kurvversion av denna geometri med den angivna `tolerance`.

```csharp
public IGeometryCollection ToLinearGeometry(double tolerance)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| tolerans | Double | Den `tolerance` som ska användas. Resultatet garanteras vara mindre än `tolerance` från den kurviga geometrin. |

### Returvärde

En geometri som saknar kurvgeometrier. Följande transformationer tillämpas: CircularStrings linjäriseras (omvandlas till LineStrings med angiven *tolerance*), CompoundCurves slås ihop till `LineString`s, CurvePolygons omvandlas till Polygons, MultiCurves omvandlas till MultiCurves, MultiSurfaces omvandlas till MultiPolygons. Som resultat är [`HasCurveGeometry`](../../igeometry/hascurvegeometry/) för utdata-geometrin `false`.

### Undantag

| undantag | villkor |
| --- | --- |
| ArgumentOutOfRangeException | `tolerance` är mindre än eller lika med `0`. |
| InvalidOperationException | Denna geometri är ogiltig på ett sådant sätt att operationen inte kan slutföras. |

### Se även

* interface [IGeometryCollection](../../igeometrycollection/)
* class [GeometryCollection](../)
* namespace [Aspose.Gis.Geometries](../../geometrycollection/)
* assembly [Aspose.GIS](../../../)


