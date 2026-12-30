---
title: "RasterLayer.GetSpatialPoint"
second_title: "Referencia de la API de Aspose.GIS para .NET"
description: "Método RasterLayer. Convierte la columna y fila especificadas a la coordenada espacial"
type: docs
weight: 150
url: /es/net/aspose.gis.raster/rasterlayer/getspatialpoint/
---
## RasterLayer.GetSpatialPoint method

Convierte la columna y fila especificadas a la coordenada espacial.

```csharp
public IPoint GetSpatialPoint(int cellX, int cellY)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| cellX | Int32 | El valor para la columna (coordenada x). La numeración comienza en 0. |
| cellY | Int32 | El valor para la fila (coordenada y). La numeración comienza en 0. |

### Valor devuelto

Devuelve la coordenada x de la esquina superior izquierda dada una columna y fila.

## Observaciones

Si alguno de los parámetros se pasa fuera del rango de la dimensión respectiva del ráster, devolverá coordenadas fuera del ráster asumiendo que la cuadrícula del ráster es aplicable fuera de sus límites.

### Ver también

* interface [IPoint](../../../aspose.gis.geometries/ipoint/)
* class [RasterLayer](../)
* namespace [Aspose.Gis.Raster](../../rasterlayer/)
* assembly [Aspose.GIS](../../../)


