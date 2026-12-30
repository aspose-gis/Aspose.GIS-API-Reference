---
title: "IMultiSurface.ToLinearGeometry"
second_title: "Aspose.GIS för .NET API-referens"
description: "IMultiSurface-metod. Hämtar en approximativ eller motsvarande icke-kurv version av denna geometri med standardtoleransen"
type: docs
weight: 20
url: /sv/net/aspose.gis.geometries/imultisurface/tolineargeometry/
---
## ToLinearGeometry() {#tolineargeometry}

Hämtar en ungefärlig eller ekvivalent icke-kurvversion av denna geometri med standard `tolerance`.

```csharp
public IMultiPolygon ToLinearGeometry()
```

### Returvärde

En [`IMultiPolygon`](../../imultipolygon/) som approximerar eller är ekvivalent till detta [`IMultiSurface`](../). Detta är motsvarigheten till `ToLinearGeometry` med standard `tolerance`. Standardvärdet för `tolerance` beror på [`SpatialReferenceSystem`](../../../aspose.gis.spatialreferencing/spatialreferencesystem/) för denna geometri:  För projicerat SRS är toleransen 0.001 meter (i SRS-enheter)  För geografiskt SRS är toleransen `1e-5` grader (i SRS-enheter)  För okänt SRS är toleransen `1e-5`  För mer detaljer om vilka transformationer som tillämpas, se specifikationen för `ToLinearGeometry`.

### Undantag

| undantag | villkor |
| --- | --- |
| InvalidOperationException | Denna geometri är ogiltig på ett sådant sätt att operationen inte kan slutföras. |

### Se även

* interface [IMultiPolygon](../../imultipolygon/)
* interface [IMultiSurface](../)
* namespace [Aspose.Gis.Geometries](../../imultisurface/)
* assembly [Aspose.GIS](../../../)

---

## ToLinearGeometry(double) {#tolineargeometry_1}

Hämtar en ungefärlig eller ekvivalent icke-kurvversion av denna geometri med den angivna `tolerance`.

```csharp
public IMultiPolygon ToLinearGeometry(double tolerance)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| tolerans | Double | Den `tolerans` som ska användas. Resultatet garanteras vara mindre än `tolerans` från den kurviga geometrin, såvida inte antalet punkter som behövs för att linjärisera geometrin överstiger per‑kvadrant‑maximaltalet, som för närvarande är 10000 punkter. |

### Returvärde

En [`IMultiPolygon`](../../imultipolygon/) som approximerar eller är ekvivalent till detta [`IMultiSurface`](../):  Om detta objekt är [`IMultiPolygon`](../../imultipolygon/) självt är resultatet ekvivalent med detta objekt. Om detta objekt inte är [`IMultiPolygon`](../../imultipolygon/) - alla ytor linjäriseras och ett nytt `IMultiPolygon` skapas

### Undantag

| undantag | villkor |
| --- | --- |
| ArgumentOutOfRangeException | `tolerance` är mindre än eller lika med `0`. |
| InvalidOperationException | Denna geometri är ogiltig på ett sådant sätt att operationen inte kan slutföras. |

### Se även

* interface [IMultiPolygon](../../imultipolygon/)
* interface [IMultiSurface](../)
* namespace [Aspose.Gis.Geometries](../../imultisurface/)
* assembly [Aspose.GIS](../../../)


