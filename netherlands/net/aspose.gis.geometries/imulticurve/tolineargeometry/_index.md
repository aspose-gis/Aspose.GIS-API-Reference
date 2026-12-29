---
title: "IMultiCurve.ToLinearGeometry"
second_title: "Aspose.GIS voor .NET API-referentie"
description: "IMultiCurve-methode. Haalt een benaderde of equivalente niet-curve versie van deze geometrie op met de standaard tolerantie"
type: docs
weight: 20
url: /nl/net/aspose.gis.geometries/imulticurve/tolineargeometry/
---
## ToLinearGeometry() {#tolineargeometry}

Haalt een benaderde of equivalente niet-curve versie van deze geometrie op met de standaard `tolerance`.

```csharp
public IMultiLineString ToLinearGeometry()
```

### Retourwaarde

Een [`IMultiLineString`](../../imultilinestring/) die benadert of equivalent is aan deze [`IMultiCurve`](../). Dit is het equivalent van `ToLinearGeometry` met de standaard `tolerance`. De standaardwaarde van `tolerance` is afhankelijk van de [`SpatialReferenceSystem`](../../../aspose.gis.spatialreferencing/spatialreferencesystem/) van deze geometrie:  Voor een geprojecteerd SRS is de tolerantie 0.001 meter (in SRS-eenheden)  Voor een geografisch SRS is de tolerantie `1e-5` graden (in SRS-eenheden)  Voor een onbekend SRS is de tolerantie `1e-5`  Voor meer details over welke transformaties worden toegepast, zie de specificatie van `ToLinearGeometry`.

### Uitzonderingen

| uitzondering | conditie |
| --- | --- |
| InvalidOperationException | Deze geometrie is op een dergelijke manier ongeldig, dat de bewerking niet kan worden voltooid. |

### Zie ook

* interface [IMultiLineString](../../imultilinestring/)
* interface [IMultiCurve](../)
* namespace [Aspose.Gis.Geometries](../../imulticurve/)
* assembly [Aspose.GIS](../../../)

---

## ToLinearGeometry(double) {#tolineargeometry_1}

Haalt een benaderde of equivalente niet-curve versie van deze geometrie op met de opgegeven `tolerance`.

```csharp
public IMultiLineString ToLinearGeometry(double tolerance)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| tolerantie | Double | De `tolerance` die moet worden gebruikt. Het resultaat is gegarandeerd minder dan `tolerance` verwijderd van de gebogen geometrie, tenzij het aantal punten dat nodig is om de geometrie te lineariseren het per kwadrant maximum overschrijdt, momenteel gelijk aan 10000 punten. |

### Retourwaarde

Een [`IMultiLineString`](../../imultilinestring/) die benaderd of gelijkwaardig is aan deze [`IMultiCurve`](../):  Als dit object zelf een [`IMultiLineString`](../../imultilinestring/) is, is het resultaat gelijk aan dit object. Als dit object geen [`IMultiLineString`](../../imultilinestring/) is - worden alle curven gelineariseerd en wordt een nieuw `IMultiLineString` aangemaakt

### Uitzonderingen

| uitzondering | conditie |
| --- | --- |
| ArgumentOutOfRangeException | `tolerance` is kleiner dan of gelijk aan `0`. |
| InvalidOperationException | Deze geometrie is op een dergelijke manier ongeldig, dat de bewerking niet kan worden voltooid. |

### Zie ook

* interface [IMultiLineString](../../imultilinestring/)
* interface [IMultiCurve](../)
* namespace [Aspose.Gis.Geometries](../../imulticurve/)
* assembly [Aspose.GIS](../../../)


