---
title: "IMMultiSurface.ToLinearGeometry"
second_title: "Aspose.GIS voor .NET API-referentie"
description: "IMMultiSurface-methode. Haalt een benaderende of equivalente niet-curve versie van deze geometrie op met de standaardtolerantie"
type: docs
weight: 20
url: /nl/net/aspose.gis.geometries/imultisurface/tolineargeometry/
---
## ToLinearGeometry() {#tolineargeometry}

Haalt een benaderde of equivalente niet-curve versie van deze geometrie op met de standaard `tolerance`.

```csharp
public IMultiPolygon ToLinearGeometry()
```

### Retourwaarde

Een [`IMultiPolygon`](../../imultipolygon/) dat benadert of equivalent is aan dit [`IMultiSurface`](../). Dit is het equivalent van `ToLinearGeometry` met de standaard `tolerance`. De standaardwaarde van `tolerance` is afhankelijk van de [`SpatialReferenceSystem`](../../../aspose.gis.spatialreferencing/spatialreferencesystem/) van deze geometrie:  Voor een geprojecteerd SRS is de tolerantie 0,001 meter (in SRS-eenheden)  Voor een geografisch SRS is de tolerantie `1e-5` graden (in SRS-eenheden)  Voor een onbekend SRS is de tolerantie `1e-5`  Voor meer details over welke transformaties worden toegepast, zie de specificatie van `ToLinearGeometry`.

### Uitzonderingen

| uitzondering | conditie |
| --- | --- |
| InvalidOperationException | Deze geometrie is op een dergelijke manier ongeldig, dat de bewerking niet kan worden voltooid. |

### Zie ook

* interface [IMultiPolygon](../../imultipolygon/)
* interface [IMultiSurface](../)
* namespace [Aspose.Gis.Geometries](../../imultisurface/)
* assembly [Aspose.GIS](../../../)

---

## ToLinearGeometry(double) {#tolineargeometry_1}

Haalt een benaderde of equivalente niet-curve versie van deze geometrie op met de opgegeven `tolerance`.

```csharp
public IMultiPolygon ToLinearGeometry(double tolerance)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| tolerantie | Double | De `tolerance` die moet worden gebruikt. Het resultaat is gegarandeerd minder dan `tolerance` verwijderd van de gebogen geometrie, tenzij het aantal punten dat nodig is om de geometrie te lineariseren het per kwadrant maximum overschrijdt, momenteel gelijk aan 10000 punten. |

### Retourwaarde

Een [`IMultiPolygon`](../../imultipolygon/) die benadert of gelijkwaardig is aan deze [`IMultiSurface`](../): Als dit object zelf een [`IMultiPolygon`](../../imultipolygon/) is, is het resultaat gelijk aan dit object. Als dit object geen [`IMultiPolygon`](../../imultipolygon/) is - worden alle oppervlakken gelineariseerd en wordt een nieuw `IMultiPolygon` aangemaakt

### Uitzonderingen

| uitzondering | conditie |
| --- | --- |
| ArgumentOutOfRangeException | `tolerance` is kleiner dan of gelijk aan `0`. |
| InvalidOperationException | Deze geometrie is op een dergelijke manier ongeldig, dat de bewerking niet kan worden voltooid. |

### Zie ook

* interface [IMultiPolygon](../../imultipolygon/)
* interface [IMultiSurface](../)
* namespace [Aspose.Gis.Geometries](../../imultisurface/)
* assembly [Aspose.GIS](../../../)


