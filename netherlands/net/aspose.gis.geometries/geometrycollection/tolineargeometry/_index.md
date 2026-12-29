---
title: "GeometryCollection.ToLinearGeometry"
second_title: "Aspose.GIS voor .NET API-referentie"
description: "GeometryCollection-methode. Haalt een benaderende of equivalente niet-curve versie van deze geometrie op met behulp van de standaardtolerantie"
type: docs
weight: 220
url: /nl/net/aspose.gis.geometries/geometrycollection/tolineargeometry/
---
## ToLinearGeometry() {#tolineargeometry_2}

Haalt een benaderde of equivalente niet-curve versie van deze geometrie op met de standaard `tolerance`.

```csharp
public IGeometryCollection ToLinearGeometry()
```

### Retourwaarde

Een geometrie die geen curve-geometrieën bevat. Dit is het equivalent van [`ToLinearGeometry`](../../igeometrycollection/tolineargeometry/) met de standaard `tolerance`. De waarde van de standaard `tolerance` is afhankelijk van de [`SpatialReferenceSystem`](../../../aspose.gis.spatialreferencing/spatialreferencesystem/) van deze geometrie:  Voor een geprojecteerd SRS is de tolerantie 0,001 meter (in SRS-eenheden)  Voor een geografisch SRS is de tolerantie `1e-5` graden (in SRS-eenheden)  Voor een onbekend SRS is de tolerantie `1e-5`  Voor meer details over welke transformaties worden toegepast, zie de specificatie van [`ToLinearGeometry`](../../igeometrycollection/tolineargeometry/).

### Uitzonderingen

| uitzondering | conditie |
| --- | --- |
| InvalidOperationException | Deze geometrie is op een dergelijke manier ongeldig, dat de bewerking niet kan worden voltooid. |

### Zie ook

* interface [IGeometryCollection](../../igeometrycollection/)
* class [GeometryCollection](../)
* namespace [Aspose.Gis.Geometries](../../geometrycollection/)
* assembly [Aspose.GIS](../../../)

---

## ToLinearGeometry(double) {#tolineargeometry_3}

Haalt een benaderde of equivalente niet-curve versie van deze geometrie op met de opgegeven `tolerance`.

```csharp
public IGeometryCollection ToLinearGeometry(double tolerance)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| tolerantie | Double | De `tolerance` die moet worden gebruikt. Het resultaat is gegarandeerd minder dan `tolerance` verwijderd van de gebogen geometrie. |

### Retourwaarde

Een geometrie die geen curve-geometrieën bevat. De volgende transformaties worden toegepast: CircularStrings worden gelineariseerd (omgezet in LineStrings met de opgegeven *tolerance*) CompoundCurves worden samengevoegd tot `LineString`s CurvePolygons worden omgezet in Polygonen MultiCurves worden omgezet in MultiCurves MultiSurfaces worden omgezet in MultiPolygonen  Als gevolg hiervan is [`HasCurveGeometry`](../../igeometry/hascurvegeometry/) van de uitvoergeometrie `false`.

### Uitzonderingen

| uitzondering | conditie |
| --- | --- |
| ArgumentOutOfRangeException | `tolerance` is kleiner dan of gelijk aan `0`. |
| InvalidOperationException | Deze geometrie is op een dergelijke manier ongeldig, dat de bewerking niet kan worden voltooid. |

### Zie ook

* interface [IGeometryCollection](../../igeometrycollection/)
* class [GeometryCollection](../)
* namespace [Aspose.Gis.Geometries](../../geometrycollection/)
* assembly [Aspose.GIS](../../../)


