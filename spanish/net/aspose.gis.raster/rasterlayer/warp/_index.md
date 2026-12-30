---
title: "RasterLayer.Warp"
second_title: "Referencia de la API de Aspose.GIS para .NET"
description: "Método RasterLayer. Deforma la capa raster a otra"
type: docs
weight: 210
url: /es/net/aspose.gis.raster/rasterlayer/warp/
---
## RasterLayer.Warp method

Deforma la capa raster a otra.

```csharp
public RasterLayer Warp(WarpOptions options)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| opciones | WarpOptions | Opciones para el procedimiento de reproyección. |

### Valor devuelto

La capa raster deformada.

### Excepciones

| excepción | condición |
| --- | --- |
| ArgumentNullException | El argumento no puede ser nulo. Nombre del parámetro: options. |
| ArgumentException | Sistema de referencia espacial de origen desconocido. |
| InvalidOperationException | La capa original no puede ser otro WarpRasterLayer. |

### Ver también

* class [WarpOptions](../../warpoptions/)
* class [RasterLayer](../)
* namespace [Aspose.Gis.Raster](../../rasterlayer/)
* assembly [Aspose.GIS](../../../)


