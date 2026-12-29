---
title: "Curve.ToLinearGeometry"
second_title: "Aspose.GIS voor .NET API-referentie"
description: "Curve methode. Haalt een benaderde of equivalente niet-curve versie van deze geometrie op met behulp van de standaardtolerantie"
type: docs
weight: 70
url: /nl/net/aspose.gis.geometries/curve/tolineargeometry/
---
## ToLinearGeometry() {#tolineargeometry_2}

Haalt een benaderde of equivalente niet-curve versie van deze geometrie op met de standaard `tolerance`.

```csharp
public ILineString ToLinearGeometry()
```

### Retourwaarde

Een [`ILineString`](../../ilinestring/) die benadert of gelijkwaardig is aan deze curve. Dit is het equivalent van [`ToLinearGeometry`](../../icurve/tolineargeometry/) met de standaard `tolerance`. De waarde van de standaard `tolerance` is afhankelijk van de [`SpatialReferenceSystem`](../../../aspose.gis.spatialreferencing/spatialreferencesystem/) van deze geometrie:  Voor een geprojecteerd SRS is de tolerantie 0,001 meter (in SRS-eenheden)  Voor een geografisch SRS is de tolerantie `1e-5` graden (in SRS-eenheden)  Voor een onbekend SRS is de tolerantie `1e-5` Voor meer details over welke transformaties worden toegepast, zie de specificatie van [`ToLinearGeometry`](../../icurve/tolineargeometry/).

### Uitzonderingen

| uitzondering | conditie |
| --- | --- |
| InvalidOperationException | Deze geometrie is op een dergelijke manier ongeldig, dat de bewerking niet kan worden voltooid. |

### Zie ook

* interface [ILineString](../../ilinestring/)
* class [Curve](../)
* namespace [Aspose.Gis.Geometries](../../curve/)
* assembly [Aspose.GIS](../../../)

---

## ToLinearGeometry(double) {#tolineargeometry_3}

Haalt een benaderde of equivalente niet-curve versie van deze geometrie op met de opgegeven `tolerance`.

```csharp
public ILineString ToLinearGeometry(double tolerance)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| tolerantie | Double | De `tolerance` die moet worden gebruikt. Het resultaat is gegarandeerd minder dan `tolerance` verwijderd van de gebogen geometrie, tenzij het aantal punten dat nodig is om de geometrie te lineariseren het per kwadrant maximum overschrijdt, momenteel gelijk aan 10000 punten. |

### Retourwaarde

Een [`ILineString`](../../ilinestring/) die benadert of gelijkwaardig is aan deze curve:  Als dit object zelf een [`ILineString`](../../ilinestring/) is, is het resultaat gelijk aan dit object. Als dit object een [`ICircularString`](../../icircularstring/) is, is het resultaat de cirkelstring gelineariseerd met de opgegeven *tolerance*. Als dit object een [`ICompoundCurve`](../../icompoundcurve/) is, worden alle curves ervan gelineariseerd en vervolgens samengevoegd tot een [`ILineString`](../../ilinestring/).

### Uitzonderingen

| uitzondering | conditie |
| --- | --- |
| ArgumentOutOfRangeException | `tolerance` is kleiner dan of gelijk aan `0`. |
| InvalidOperationException | Deze geometrie is op een dergelijke manier ongeldig, dat de bewerking niet kan worden voltooid. |

### Zie ook

* interface [ILineString](../../ilinestring/)
* class [Curve](../)
* namespace [Aspose.Gis.Geometries](../../curve/)
* assembly [Aspose.GIS](../../../)


