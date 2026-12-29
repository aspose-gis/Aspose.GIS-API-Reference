---
title: "RasterLayer.GetSpatialPoint"
second_title: "Aspose.GIS voor .NET API-referentie"
description: "RasterLayer-methode. Converteert de opgegeven kolom en rij naar de ruimtelijke coördinaat"
type: docs
weight: 150
url: /nl/net/aspose.gis.raster/rasterlayer/getspatialpoint/
---
## RasterLayer.GetSpatialPoint method

Converteert de opgegeven kolom en rij naar de ruimtelijke coördinaat.

```csharp
public IPoint GetSpatialPoint(int cellX, int cellY)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| cellX | Int32 | De waarde voor kolom (x-coördinaat). Nummering begint bij 0. |
| cellY | Int32 | De waarde voor rij (y-coördinaat). Nummering begint bij 0. |

### Retourwaarde

Retourneert het x-coördinaat van de linkerbovenhoek gegeven een kolom en rij.

## Opmerkingen

Als een van de parameters buiten het bereik van de respectieve dimensie van het raster valt, zal het coördinaten buiten het raster retourneren, ervan uitgaande dat het rasterraster ook buiten de rastergrenzen geldig is.

### Zie ook

* interface [IPoint](../../../aspose.gis.geometries/ipoint/)
* class [RasterLayer](../)
* namespace [Aspose.Gis.Raster](../../rasterlayer/)
* assembly [Aspose.GIS](../../../)


