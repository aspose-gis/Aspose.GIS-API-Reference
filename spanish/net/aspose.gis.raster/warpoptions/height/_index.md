---
title: "WarpOptions.Height"
second_title: "Referencia de la API de Aspose.GIS para .NET"
description: "Propiedad WarpOptions. Especifica la altura de salida del raster en píxeles y columnas. Si el valor se establece en 0, la altura se calcula automáticamente. El valor predeterminado es 0."
type: docs
weight: 50
url: /es/net/aspose.gis.raster/warpoptions/height/
---
## WarpOptions.Height property

Especifica la altura del raster de salida en píxeles y columnas. Si el valor se establece en 0, la altura se calcula automáticamente. El valor predeterminado es "0".

```csharp
public int Height { get; set; }
```

## Observaciones

Si la altura se establece en 0, el valor se tomará de la altura original o se calculará a partir de [`CellHeight`](../cellheight/). Tenga en cuenta que `Height` no puede usarse con [`CellHeight`](../cellheight/).

### Ver también

* class [WarpOptions](../)
* namespace [Aspose.Gis.Raster](../../warpoptions/)
* assembly [Aspose.GIS](../../../)


