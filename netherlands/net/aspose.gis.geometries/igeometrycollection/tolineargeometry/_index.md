---
title: "IGeometryCollection.ToLinearGeometry"
second_title: "Aspose.GIS voor .NET API-referentie"
description: "IGeometryCollection-methode. Geeft een benaderde of gelijkwaardige niet-curve versie van deze geometrie terug met de standaard tolerantie."
type: docs
weight: 60
url: /nl/net/aspose.gis.geometries/igeometrycollection/tolineargeometry/
---
## ToLinearGeometry() {#tolineargeometry}

Haalt een benaderde of equivalente niet-curve versie van deze geometrie op met de standaard `tolerance`.

```csharp
public IGeometryCollection ToLinearGeometry()
```

### Retourwaarde

Een geometrie die geen curve-geometrieën bevat. Dit is het equivalent van `ToLinearGeometry` met de standaard `tolerance`. De waarde van de standaard `tolerance` is afhankelijk van de [`SpatialReferenceSystem`](../../../aspose.gis.spatialreferencing/spatialreferencesystem/) van deze geometrie:  Voor een geprojecteerd SRS is de tolerantie 0,001 meter (in SRS-eenheden)  Voor een geografisch SRS is de tolerantie `1e-5` graden (in SRS-eenheden)  Voor een onbekend SRS is de tolerantie `1e-5` Voor meer details over welke transformaties worden toegepast, zie de specificatie van `ToLinearGeometry`.

### Uitzonderingen

| uitzondering | conditie |
| --- | --- |
| InvalidOperationException | Deze geometrie is op een dergelijke manier ongeldig, dat de bewerking niet kan worden voltooid. |

### Zie ook

* interface [IGeometryCollection](../)
* namespace [Aspose.Gis.Geometries](../../igeometrycollection/)
* assembly [Aspose.GIS](../../../)

---

## ToLinearGeometry(double) {#tolineargeometry_1}

Haalt een benaderde of equivalente niet-curve versie van deze geometrie op met de opgegeven `tolerance`.

```csharp
public IGeometryCollection ToLinearGeometry(double tolerance)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| tolerantie | Double | De `tolerance` die moet worden gebruikt. Het resultaat is gegarandeerd minder dan `tolerance` verwijderd van de gebogen geometrie, tenzij het aantal punten dat nodig is om de geometrie te lineariseren het per kwadrant maximum overschrijdt, momenteel gelijk aan 10000 punten. |

### Retourwaarde

Een geometrie die geen curve-geometrieën bevat. De volgende transformaties worden toegepast: CircularStrings worden gelineariseerd (omgezet in LineStrings met de opgegeven *tolerance*) CompoundCurves worden samengevoegd tot `LineString`s CurvePolygons worden omgezet in Polygonen MultiCurves worden omgezet in MultiCurves MultiSurfaces worden omgezet in MultiPolygonen  Als gevolg hiervan is [`HasCurveGeometry`](../../igeometry/hascurvegeometry/) van de uitvoergeometrie `false`.

### Uitzonderingen

| uitzondering | conditie |
| --- | --- |
| ArgumentOutOfRangeException | `tolerance` is kleiner dan of gelijk aan `0`. |
| InvalidOperationException | Deze geometrie is op een dergelijke manier ongeldig, dat de bewerking niet kan worden voltooid. |

### Zie ook

* interface [IGeometryCollection](../)
* namespace [Aspose.Gis.Geometries](../../igeometrycollection/)
* assembly [Aspose.GIS](../../../)


