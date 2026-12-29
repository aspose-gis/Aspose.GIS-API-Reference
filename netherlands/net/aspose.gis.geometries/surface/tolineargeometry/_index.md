---
title: "Surface.ToLinearGeometry"
second_title: "Aspose.GIS voor .NET API-referentie"
description: "Surface-methode. Haalt een benaderende of equivalente niet-curve versie van deze geometrie op met de standaardtolerantie"
type: docs
weight: 40
url: /nl/net/aspose.gis.geometries/surface/tolineargeometry/
---
## ToLinearGeometry() {#tolineargeometry_2}

Haalt een benaderde of equivalente niet-curve versie van deze geometrie op met de standaard `tolerance`.

```csharp
public IPolygon ToLinearGeometry()
```

### Retourwaarde

Een [`IPolygon`](../../ipolygon/) dat benadert of gelijkwaardig is aan deze `ISurface`. Dit is het equivalent van [`ToLinearGeometry`](../../isurface/tolineargeometry/) met de standaard `tolerance`. De waarde van de standaard `tolerance` is afhankelijk van [`SpatialReferenceSystem`](../../../aspose.gis.spatialreferencing/spatialreferencesystem/) van deze geometrie:  Voor geprojecteerde SRS is de tolerantie 0,001 meter (in SRS-eenheden)  Voor geografische SRS is de tolerantie `1e-5` graden (in SRS-eenheden)  Voor onbekende SRS is de tolerantie `1e-5`  Voor meer details over welke transformaties worden toegepast, zie de specificatie van [`ToLinearGeometry`](../../isurface/tolineargeometry/).

### Uitzonderingen

| uitzondering | conditie |
| --- | --- |
| InvalidOperationException | Deze geometrie is op een dergelijke manier ongeldig, dat de bewerking niet kan worden voltooid. |

### Zie ook

* interface [IPolygon](../../ipolygon/)
* class [Surface](../)
* namespace [Aspose.Gis.Geometries](../../surface/)
* assembly [Aspose.GIS](../../../)

---

## ToLinearGeometry(double) {#tolineargeometry_3}

Haalt een benaderde of equivalente niet-curve versie van deze geometrie op met de opgegeven `tolerance`.

```csharp
public IPolygon ToLinearGeometry(double tolerance)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| tolerantie | Double | De `tolerance` die moet worden gebruikt. Het resultaat is gegarandeerd minder dan `tolerance` verwijderd van de gebogen geometrie, tenzij het aantal punten dat nodig is om de geometrie te lineariseren het per kwadrant maximum overschrijdt, momenteel gelijk aan 10000 punten. |

### Retourwaarde

Een [`IPolygon`](../../ipolygon/) dat benadert of gelijkwaardig is aan deze `ISurface`:  Als dit object zelf een [`IPolygon`](../../ipolygon/) is, is het resultaat gelijk aan dit object. Als dit object geen [`IPolygon`](../../ipolygon/) is, wordt het gelinieariseerd en wordt er een [`IPolygon`](../../ipolygon/) gecreëerd.

### Uitzonderingen

| uitzondering | conditie |
| --- | --- |
| ArgumentOutOfRangeException | `tolerance` is kleiner dan of gelijk aan `0`. |
| InvalidOperationException | Deze geometrie is op een dergelijke manier ongeldig, dat de bewerking niet kan worden voltooid. |

### Zie ook

* interface [IPolygon](../../ipolygon/)
* class [Surface](../)
* namespace [Aspose.Gis.Geometries](../../surface/)
* assembly [Aspose.GIS](../../../)


