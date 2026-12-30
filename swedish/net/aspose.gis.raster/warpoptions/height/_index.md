---
title: "WarpOptions.Height"
second_title: "Aspose.GIS för .NET API-referens"
description: "WarpOptions-egenskap. Anger utdata rasterhöjd i pixlar och kolumner. Om värdet är satt till 0 beräknas höjden automatiskt. Standardvärdet är 0."
type: docs
weight: 50
url: /sv/net/aspose.gis.raster/warpoptions/height/
---
## WarpOptions.Height property

Anger rasterhöjd för utdata i pixlar och kolumner. Om värdet är satt till 0 beräknas höjden automatiskt. Standardvärdet är "0".

```csharp
public int Height { get; set; }
```

## Anmärkningar

Om höjden är satt till 0 tas värdet från den ursprungliga höjden eller beräknas från [`CellHeight`](../cellheight/). Observera att `Height` inte kan användas tillsammans med [`CellHeight`](../cellheight/).

### Se även

* class [WarpOptions](../)
* namespace [Aspose.Gis.Raster](../../warpoptions/)
* assembly [Aspose.GIS](../../../)


