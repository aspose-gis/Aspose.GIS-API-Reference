---
title: "IGeometry.GetBuffer"
second_title: "Aspose.GIS voor .NET API-referentie"
description: "IGeometry-methode. Berekent een buffergebied rond deze geometrie"
type: docs
weight: 200
url: /nl/net/aspose.gis.geometries/igeometry/getbuffer/
---
## IGeometry.GetBuffer method

Berekent een buffergebied rond deze geometrie.

```csharp
public IGeometry GetBuffer(double distance, int quadrantSegments = 30)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| afstand | Double | De breedte van het buffergebied (in eenheden van de ruimtelijke referentie). |
| quadrantSegments | Int32 | Aantal segmenten dat wordt gebruikt om een kromming van 90 graden te benaderen. Hoe groter dit aantal, hoe beter de benadering van de krommen. Standaard is 30. |

### Retourwaarde

Een geometrie die alle punten weergeeft die zich binnen een opgegeven afstand van deze geometrie bevinden. Het type resultaat is ofwel [`Null`](../../geometry/null/), [`IPolygon`](../../ipolygon/) of [`IMultiPolygon`](../../imultipolygon/).

### Uitzonderingen

| uitzondering | conditie |
| --- | --- |
| InvalidOperationException | Deze geometrie is ongeldig op een zodanige manier dat de bewerking niet kan worden voltooid. |
| ArgumentOutOfRangeException | Quadrant segments is kleiner dan of gelijk aan 0. |

### Zie ook

* interface [IGeometry](../)
* namespace [Aspose.Gis.Geometries](../../igeometry/)
* assembly [Aspose.GIS](../../../)


