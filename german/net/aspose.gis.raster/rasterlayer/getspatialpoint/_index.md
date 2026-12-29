---
title: "RasterLayer.GetSpatialPoint"
second_title: "Aspose.GIS für .NET API-Referenz"
description: "RasterLayer-Methode. Wandelt die angegebene Spalte und Zeile in die räumliche Koordinate um"
type: docs
weight: 150
url: /de/net/aspose.gis.raster/rasterlayer/getspatialpoint/
---
## RasterLayer.GetSpatialPoint method

Konvertiert die angegebene Spalte und Zeile in die räumliche Koordinate.

```csharp
public IPoint GetSpatialPoint(int cellX, int cellY)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| cellX | Int32 | Der Wert für die Spalte (x-Koordinate). Die Nummerierung beginnt bei 0. |
| cellY | Int32 | Der Wert für die Zeile (y-Koordinate). Die Nummerierung beginnt bei 0. |

### Rückgabewert

Gibt die x‑Koordinate der oberen linken Ecke zurück, basierend auf einer Spalte und Zeile.

## Bemerkungen

Wenn einer der Parameter außerhalb des gültigen Bereichs der jeweiligen Rasterdimension liegt, gibt die Methode Koordinaten außerhalb des Rasters zurück, vorausgesetzt, das Rastergitter ist auch außerhalb der Rastergrenzen anwendbar.

### Siehe auch

* interface [IPoint](../../../aspose.gis.geometries/ipoint/)
* class [RasterLayer](../)
* namespace [Aspose.Gis.Raster](../../rasterlayer/)
* assembly [Aspose.GIS](../../../)


