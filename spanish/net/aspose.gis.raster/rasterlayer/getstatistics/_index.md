---
title: "RasterLayer.GetStatistics"
second_title: "Referencia de la API de Aspose.GIS para .NET"
description: "Método RasterLayer. Calcula estadísticas resumidas que consisten en recuento, suma, media, mínimo y máximo"
type: docs
weight: 160
url: /es/net/aspose.gis.raster/rasterlayer/getstatistics/
---
## RasterLayer.GetStatistics method

Calcula estadísticas resumidas que consisten en recuento, suma, media, mínimo, máximo.

```csharp
public RasterStatistics GetStatistics(int bandIndex = 0, bool excludeNodataValue = true)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| bandIndex | Int32 | El índice de la banda. La numeración comienza en 0. |
| excludeNodataValue | Booleano | Permite excluir valores 'nodata'. Si 'excludeNodataValue' está configurado a false, entonces se consideran todos los píxeles. |

### Valor devuelto

Las estadísticas resumidas.

### Ver también

* class [RasterStatistics](../../rasterstatistics/)
* class [RasterLayer](../)
* namespace [Aspose.Gis.Raster](../../rasterlayer/)
* assembly [Aspose.GIS](../../../)


