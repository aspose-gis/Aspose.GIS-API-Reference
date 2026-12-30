---
title: "FileGdbOptions.EnsureValidCoordinatesRange"
second_title: "Aspose.GIS för .NET API-referens"
description: "FileGdbOptions egenskap. Huruvida koordinater ska ligga inom giltigt intervall"
type: docs
weight: 30
url: /sv/net/aspose.gis.formats.filegdb/filegdboptions/ensurevalidcoordinatesrange/
---
## FileGdbOptions.EnsureValidCoordinatesRange property

Om koordinaterna ska ligga inom giltigt intervall.

```csharp
public bool EnsureValidCoordinatesRange { get; set; }
```

## Anmärkningar

Detta är ett skapandealternativ och påverkar inte läsning och redigering. Om den är inställd på `true` kastas ett undantag vid försök att skriva en koordinat med värden utanför det giltiga intervallet. Om den är inställd på `false` skrivs en sådan koordinat tyst. Giltigt intervall definieras av [`CoordinatePrecisionGrid`](../coordinateprecisiongrid/). Se dokumentationen för [`CoordinatePrecisionGrid`](../coordinateprecisiongrid/) för att läsa hur det giltiga intervallet bestäms från koordinatprecisionnätet. Standard är `false`.

### Se även

* class [FileGdbOptions](../)
* namespace [Aspose.Gis.Formats.FileGdb](../../filegdboptions/)
* assembly [Aspose.GIS](../../../)


