---
title: "WarpOptions.CellWidth"
second_title: "Referencia de la API de Aspose.GIS para .NET"
description: "Propiedad WarpOptions. Especifica un nuevo ancho de la celda raster en unidades georreferenciadas objetivo. Si el valor se establece en 0, el CellWidth se calcula automáticamente. El valor predeterminado es 0."
type: docs
weight: 30
url: /es/net/aspose.gis.raster/warpoptions/cellwidth/
---
## WarpOptions.CellWidth property

Especifica un nuevo ancho de la celda raster (en unidades georreferenciadas objetivo). Si el valor se establece en 0, el `CellWidth` se calcula automáticamente. El valor predeterminado es "0".

```csharp
public double CellWidth { get; set; }
```

## Observaciones

Si el ancho de la celda se establece en 0, el valor se tomará del ancho de celda original o se calculará a partir de [`Width`](../width/). Tenga en cuenta que `CellWidth` no puede usarse con [`Width`](../width/).

### Ver también

* class [WarpOptions](../)
* namespace [Aspose.Gis.Raster](../../warpoptions/)
* assembly [Aspose.GIS](../../../)


