---
title: "IGeometry.ToLinearGeometry"
second_title: "Aspose.GIS voor .NET API-referentie"
description: "IGeometry-methode. Geeft een benaderende of equivalente niet-curve versie van deze geometrie met behulp van de standaardtolerantie."
type: docs
weight: 350
url: /nl/net/aspose.gis.geometries/igeometry/tolineargeometry/
---
## ToLinearGeometry() {#tolineargeometry}

Haalt een benaderde of equivalente niet-curve versie van deze geometrie op met de standaard `tolerance`.

```csharp
public IGeometry ToLinearGeometry()
```

### Retourwaarde

Een geometrie zonder curve-geometrieën. Dit is het equivalent van `ToLinearGeometry` met de standaard `tolerance`. De standaard `tolerance` wordt gedefinieerd door de [`SpatialReferenceSystem`](../spatialreferencesystem/) van deze geometrie:  Voor een geprojecteerd SRS is de tolerantie 0,001 meter (in SRS-eenheden)  Voor een geografisch SRS is de tolerantie `1e-5` graden (in SRS-eenheden)  Voor een onbekend SRS is de tolerantie `1e-5`  Voor meer details over welke transformaties worden toegepast, zie de specificatie van `ToLinearGeometry`.

### Uitzonderingen

| uitzondering | conditie |
| --- | --- |
| InvalidOperationException | Deze geometrie is op een dergelijke manier ongeldig, dat de bewerking niet kan worden voltooid. |

### Zie ook

* interface [IGeometry](../)
* namespace [Aspose.Gis.Geometries](../../igeometry/)
* assembly [Aspose.GIS](../../../)

---

## ToLinearGeometry(double) {#tolineargeometry_1}

Haalt een benaderde of equivalente niet-curve versie van deze geometrie op met de opgegeven `tolerance`.

```csharp
public IGeometry ToLinearGeometry(double tolerance)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| tolerantie | Double | De `tolerance` die gebruikt moet worden. Het resultaat is gegarandeerd minder dan `tolerance` verwijderd van de gebogen geometrie, tenzij het aantal punten dat nodig is om de geometrie te lineariseren het per kwadrant maximale aantal overschrijdt, dat momenteel gelijk is aan 10000 punten. |

### Retourwaarde

Een geometrie die geen curve-geometrieën heeft. De volgende transformaties worden toegepast: CircularStrings worden gelineariseerd (omgezet in LineStrings met de opgegeven *tolerance*), CompoundCurves worden samengevoegd tot `LineString`s, CurvePolygons worden omgezet in Polygons, MultiCurves worden omgezet in MultiLineStrings, MultiSurfaces worden omgezet in MultiPolygons. Als gevolg hiervan is [`HasCurveGeometry`](../hascurvegeometry/) van de uitvoergeometrie `false`.

### Uitzonderingen

| uitzondering | conditie |
| --- | --- |
| ArgumentOutOfRangeException | `tolerance` is kleiner dan of gelijk aan `0`. |
| InvalidOperationException | Deze geometrie is op een dergelijke manier ongeldig, dat de bewerking niet kan worden voltooid. |

### Zie ook

* interface [IGeometry](../)
* namespace [Aspose.Gis.Geometries](../../igeometry/)
* assembly [Aspose.GIS](../../../)


