---
title: "Geometry.ToLinearGeometry"
second_title: "Aspose.GIS för .NET API-referens"
description: "Geometri‑metod. Hämtar en approximativ eller motsvarande icke‑kurv version av denna geometri med standardtoleransen"
type: docs
weight: 400
url: /sv/net/aspose.gis.geometries/geometry/tolineargeometry/
---
## ToLinearGeometry() {#tolineargeometry}

Hämtar en ungefärlig eller ekvivalent icke-kurvversion av denna geometri med standard `tolerance`.

```csharp
public IGeometry ToLinearGeometry()
```

### Returvärde

En geometri som inte har några kurvgeometrier. Detta är motsvarigheten till [`ToLinearGeometry`](../../igeometry/tolineargeometry/) med standard `tolerance`. Standard `tolerance` definieras av [`SpatialReferenceSystem`](../../igeometry/spatialreferencesystem/) för denna geometri:  För projicerade SRS är toleransen 0,001 meter (i SRS‑enheter)  För geografiska SRS är toleransen `1e-5` grader (i SRS‑enheter)  För okända SRS är toleransen `1e-5`  För mer detaljer om vilka transformationer som tillämpas, se specifikationen för [`ToLinearGeometry`](../../igeometry/tolineargeometry/).

### Undantag

| undantag | villkor |
| --- | --- |
| InvalidOperationException | Denna geometri är ogiltig på ett sådant sätt att operationen inte kan slutföras. |

### Se även

* interface [IGeometry](../../igeometry/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)

---

## ToLinearGeometry(double) {#tolineargeometry_1}

Hämtar en ungefärlig eller ekvivalent icke-kurvversion av denna geometri med den angivna `tolerance`.

```csharp
public IGeometry ToLinearGeometry(double tolerance)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| tolerans | Double | Den `tolerance` som ska användas. Resultatet garanteras vara mindre än `tolerance` från den kurviga geometrin, såvida inte antalet punkter som behövs för att linjärisera geometrin överstiger per‑kvadrant‑maximaltalet som för närvarande är 10000 punkter. |

### Returvärde

En geometri som inte har några kurvgeometrier. Följande transformationer tillämpas: CircularStrings linjäriseras (omvandlas till LineStrings med angiven *tolerance*) CompoundCurves slås samman till `LineString`s CurvePolygons omvandlas till Polygons MultiCurves omvandlas till MultiLineStrings MultiSurfaces omvandlas till MultiPolygons  Som resultat är [`HasCurveGeometry`](../../igeometry/hascurvegeometry/) för utdata‑geometrin `false`

### Undantag

| undantag | villkor |
| --- | --- |
| ArgumentOutOfRangeException | `tolerance` är mindre än eller lika med `0`. |
| InvalidOperationException | Denna geometri är ogiltig på ett sådant sätt att operationen inte kan slutföras. |

### Se även

* interface [IGeometry](../../igeometry/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)


