---
title: "WarpOptions.CellHeight"
second_title: "Aspose.GIS för .NET API-referens"
description: "WarpOptions-egenskap. Anger en ny höjd på rastercellen i målgeorefererade enheter. Om värdet är satt till 0 beräknas CellHeight automatiskt. Standardvärdet är 0."
type: docs
weight: 20
url: /sv/net/aspose.gis.raster/warpoptions/cellheight/
---
## WarpOptions.CellHeight property

Anger en ny höjd på rastercellen (i målgeorefererade enheter). Om värdet är satt till 0 beräknas `CellHeight` automatiskt. Standardvärdet är "0".

```csharp
public double CellHeight { get; set; }
```

## Anmärkningar

Om cellhöjden är satt till 0 tas värdet från den ursprungliga cellhöjden eller beräknas från [`Height`](../height/). Observera att `CellHeight` inte kan användas tillsammans med [`Height`](../height/).

### Se även

* class [WarpOptions](../)
* namespace [Aspose.Gis.Raster](../../warpoptions/)
* assembly [Aspose.GIS](../../../)


