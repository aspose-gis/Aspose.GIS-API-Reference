---
title: "MultiSurface.ToLinearGeometry"
second_title: "Aspose.GIS för .NET API-referens"
description: "MultiSurface-metod. Hämtar en ungefärlig eller motsvarande icke-kurv version av denna geometri med standardtoleransen"
type: docs
weight: 60
url: /sv/net/aspose.gis.geometries/multisurface/tolineargeometry/
---
## ToLinearGeometry() {#tolineargeometry_4}

Hämtar en ungefärlig eller ekvivalent icke-kurvversion av denna geometri med standard `tolerance`.

```csharp
public IMultiPolygon ToLinearGeometry()
```

### Returvärde

En [`IMultiPolygon`](../../imultipolygon/) som approximerar eller är motsvarande detta [`IMultiSurface`](../../imultisurface/). Detta är motsvarande [`ToLinearGeometry`](../../imultisurface/tolineargeometry/) med standard `tolerance`. Standard `tolerance`s värde beror på [`SpatialReferenceSystem`](../../../aspose.gis.spatialreferencing/spatialreferencesystem/) för denna geometri:  För projicerat SRS är toleransen 0.001 meter (i SRS-enheter)  För geografiskt SRS är toleransen `1e-5` grader (i SRS-enheter)  För okänt SRS är toleransen `1e-5`  För mer detaljer om vilka transformationer som tillämpas, se [`ToLinearGeometry`](../../imultisurface/tolineargeometry/) specifikationen.

### Undantag

| undantag | villkor |
| --- | --- |
| InvalidOperationException | Denna geometri är ogiltig på ett sådant sätt att operationen inte kan slutföras. |

### Se även

* interface [IMultiPolygon](../../imultipolygon/)
* class [MultiSurface](../)
* namespace [Aspose.Gis.Geometries](../../multisurface/)
* assembly [Aspose.GIS](../../../)

---

## ToLinearGeometry(double) {#tolineargeometry_5}

Hämtar en ungefärlig eller ekvivalent icke-kurvversion av denna geometri med den angivna `tolerance`.

```csharp
public IMultiPolygon ToLinearGeometry(double tolerance)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| tolerans | Double | Den `tolerans` som ska användas. Resultatet garanteras vara mindre än `tolerans` från den kurviga geometrin, såvida inte antalet punkter som behövs för att linjärisera geometrin överstiger per‑kvadrant‑maximaltalet, som för närvarande är 10000 punkter. |

### Returvärde

En [`IMultiPolygon`](../../imultipolygon/) som approximerar eller är motsvarande detta [`IMultiSurface`](../../imultisurface/):  Om detta objekt själv är [`IMultiPolygon`](../../imultipolygon/) är resultatet motsvarande detta objekt. Om detta objekt inte är [`IMultiPolygon`](../../imultipolygon/) - alla ytor linjäriseras och ett nytt `IMultiPolygon` skapas

### Undantag

| undantag | villkor |
| --- | --- |
| ArgumentOutOfRangeException | `tolerance` är mindre än eller lika med `0`. |
| InvalidOperationException | Denna geometri är ogiltig på ett sådant sätt att operationen inte kan slutföras. |

### Se även

* interface [IMultiPolygon](../../imultipolygon/)
* class [MultiSurface](../)
* namespace [Aspose.Gis.Geometries](../../multisurface/)
* assembly [Aspose.GIS](../../../)


