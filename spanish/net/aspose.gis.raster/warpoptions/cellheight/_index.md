---
title: "WarpOptions.CellHeight"
second_title: "Referencia de la API de Aspose.GIS para .NET"
description: "Propiedad WarpOptions. Especifica una nueva altura de la celda raster en unidades georreferenciadas objetivo. Si el valor se establece en 0, el CellHeight se calcula automáticamente. El valor predeterminado es 0."
type: docs
weight: 20
url: /es/net/aspose.gis.raster/warpoptions/cellheight/
---
## WarpOptions.CellHeight property

Especifica una nueva altura de la celda raster (en unidades georreferenciadas objetivo). Si el valor se establece en 0, el `CellHeight` se calcula automáticamente. El valor predeterminado es "0".

```csharp
public double CellHeight { get; set; }
```

## Observaciones

Si la altura se establece en 0, el valor se tomará de la altura de celda original o se calculará a partir de [`Height`](../height/). Tenga en cuenta que `CellHeight` no puede usarse con [`Height`](../height/).

### Ver también

* class [WarpOptions](../)
* namespace [Aspose.Gis.Raster](../../warpoptions/)
* assembly [Aspose.GIS](../../../)


