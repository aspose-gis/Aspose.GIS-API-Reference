---
title: "MultiCurve.ToLinearGeometry"
second_title: "Aspose.GIS voor .NET API-referentie"
description: "MultiCurve methode. Haalt een benaderende of equivalente niet-curve versie van deze geometrie op met de opgegeven tolerantie"
type: docs
weight: 70
url: /nl/net/aspose.gis.geometries/multicurve/tolineargeometry/
---
## ToLinearGeometry(double) {#tolineargeometry_5}

Haalt een benaderde of equivalente niet-curve versie van deze geometrie op met de opgegeven `tolerance`.

```csharp
public IMultiLineString ToLinearGeometry(double tolerance)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| tolerantie | Double | De `tolerance` die moet worden gebruikt. Het resultaat is gegarandeerd minder dan `tolerance` verwijderd van de gebogen geometrie, tenzij het aantal punten dat nodig is om de geometrie te lineariseren het per kwadrant maximum overschrijdt, momenteel gelijk aan 10000 punten. |

### Retourwaarde

Een [`IMultiLineString`](../../imultilinestring/) die benadert of equivalent is aan deze [`IMultiCurve`](../../imulticurve/):  Als dit object zelf een [`IMultiLineString`](../../imultilinestring/) is, is het resultaat equivalent aan dit object. Als dit object geen [`IMultiLineString`](../../imultilinestring/) is - worden alle curven gelineariseerd en wordt een nieuwe `IMultiLineString` aangemaakt

### Uitzonderingen

| uitzondering | conditie |
| --- | --- |
| ArgumentOutOfRangeException | `tolerance` is kleiner dan of gelijk aan `0`. |
| InvalidOperationException | Deze geometrie is op een dergelijke manier ongeldig, dat de bewerking niet kan worden voltooid. |

### Zie ook

* interface [IMultiLineString](../../imultilinestring/)
* class [MultiCurve](../)
* namespace [Aspose.Gis.Geometries](../../multicurve/)
* assembly [Aspose.GIS](../../../)

---

## ToLinearGeometry() {#tolineargeometry_4}

Haalt een benaderde of equivalente niet-curve versie van deze geometrie op met de standaard `tolerance`.

```csharp
public IMultiLineString ToLinearGeometry()
```

### Retourwaarde

Een [`IMultiLineString`](../../imultilinestring/) die benadert of equivalent is aan deze [`IMultiCurve`](../../imulticurve/). Dit is het equivalent van [`ToLinearGeometry`](../../imulticurve/tolineargeometry/) met de standaard `tolerance`. De waarde van de standaard `tolerance` is afhankelijk van [`SpatialReferenceSystem`](../../../aspose.gis.spatialreferencing/spatialreferencesystem/) van deze geometrie:  Voor een geprojecteerd SRS is de tolerantie 0.001 meter (in SRS-eenheden)  Voor een geografisch SRS is de tolerantie `1e-5` graden (in SRS-eenheden)  Voor een onbekend SRS is de tolerantie `1e-5` Voor meer details over welke transformaties worden toegepast, zie de specificatie van [`ToLinearGeometry`](../../imulticurve/tolineargeometry/).

### Uitzonderingen

| uitzondering | conditie |
| --- | --- |
| InvalidOperationException | Deze geometrie is op een dergelijke manier ongeldig, dat de bewerking niet kan worden voltooid. |

### Zie ook

* interface [IMultiLineString](../../imultilinestring/)
* class [MultiCurve](../)
* namespace [Aspose.Gis.Geometries](../../multicurve/)
* assembly [Aspose.GIS](../../../)


