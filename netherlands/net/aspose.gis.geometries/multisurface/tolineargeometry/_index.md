---
title: "MultiSurface.ToLinearGeometry"
second_title: "Aspose.GIS voor .NET API-referentie"
description: "MultiSurface-methode. Haalt een benaderende of equivalente niet-curve versie van deze geometrie op met de standaardtolerantie"
type: docs
weight: 60
url: /nl/net/aspose.gis.geometries/multisurface/tolineargeometry/
---
## ToLinearGeometry() {#tolineargeometry_4}

Haalt een benaderde of equivalente niet-curve versie van deze geometrie op met de standaard `tolerance`.

```csharp
public IMultiPolygon ToLinearGeometry()
```

### Retourwaarde

A [`IMultiPolygon`](../../imultipolygon/) die benaderend of equivalent is aan dit [`IMultiSurface`](../../imultisurface/). Dit is het equivalent van [`ToLinearGeometry`](../../imultisurface/tolineargeometry/) met de standaard `tolerance`. De waarde van de standaard `tolerance` is afhankelijk van de [`SpatialReferenceSystem`](../../../aspose.gis.spatialreferencing/spatialreferencesystem/) van deze geometrie:  Voor een geprojecteerd SRS is de tolerantie 0.001 meter (in SRS-eenheden)  Voor een geografisch SRS is de tolerantie `1e-5` graden (in SRS-eenheden)  Voor een onbekend SRS is de tolerantie `1e-5`  Voor meer details over welke transformaties worden toegepast, zie de specificatie van [`ToLinearGeometry`](../../imultisurface/tolineargeometry/).

### Uitzonderingen

| uitzondering | conditie |
| --- | --- |
| InvalidOperationException | Deze geometrie is op een dergelijke manier ongeldig, dat de bewerking niet kan worden voltooid. |

### Zie ook

* interface [IMultiPolygon](../../imultipolygon/)
* class [MultiSurface](../)
* namespace [Aspose.Gis.Geometries](../../multisurface/)
* assembly [Aspose.GIS](../../../)

---

## ToLinearGeometry(double) {#tolineargeometry_5}

Haalt een benaderde of equivalente niet-curve versie van deze geometrie op met de opgegeven `tolerance`.

```csharp
public IMultiPolygon ToLinearGeometry(double tolerance)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| tolerantie | Double | De `tolerance` die moet worden gebruikt. Het resultaat is gegarandeerd minder dan `tolerance` verwijderd van de gebogen geometrie, tenzij het aantal punten dat nodig is om de geometrie te lineariseren het per kwadrant maximum overschrijdt, momenteel gelijk aan 10000 punten. |

### Retourwaarde

A [`IMultiPolygon`](../../imultipolygon/) die benaderend of equivalent is aan dit [`IMultiSurface`](../../imultisurface/):  Als dit object zelf een [`IMultiPolygon`](../../imultipolygon/) is, is het resultaat equivalent aan dit object. Als dit object geen [`IMultiPolygon`](../../imultipolygon/) is, worden alle oppervlakken gelineariseerd en wordt een nieuw `IMultiPolygon` aangemaakt.

### Uitzonderingen

| uitzondering | conditie |
| --- | --- |
| ArgumentOutOfRangeException | `tolerance` is kleiner dan of gelijk aan `0`. |
| InvalidOperationException | Deze geometrie is op een dergelijke manier ongeldig, dat de bewerking niet kan worden voltooid. |

### Zie ook

* interface [IMultiPolygon](../../imultipolygon/)
* class [MultiSurface](../)
* namespace [Aspose.Gis.Geometries](../../multisurface/)
* assembly [Aspose.GIS](../../../)


