---
title: "WarpOptions.Width"
second_title: "Referencia de la API de Aspose.GIS para .NET"
description: "Propiedad WarpOptions. Especifica el ancho de salida del raster en píxeles y columnas. Si el valor se establece en 0, el ancho se calcula automáticamente. El valor predeterminado es 0."
type: docs
weight: 80
url: /es/net/aspose.gis.raster/warpoptions/width/
---
## WarpOptions.Width property

Especifica el ancho del raster de salida en píxeles y columnas. Si el valor se establece en 0, el ancho se calcula automáticamente. El valor predeterminado es "0".

```csharp
public int Width { get; set; }
```

## Observaciones

Si el ancho se establece en 0, el valor se tomará del ancho original o se calculará a partir de [`CellWidth`](../cellwidth/). Tenga en cuenta que `Width` no puede usarse con [`CellWidth`](../cellwidth/).

### Ver también

* class [WarpOptions](../)
* namespace [Aspose.Gis.Raster](../../warpoptions/)
* assembly [Aspose.GIS](../../../)


