---
title: "DriverOptions.ValidateGeometriesOnWrite"
second_title: "Aspose.GIS för .NET API-referens"
description: "DriverOptions-egenskap. Bestämmer om geometrier ska valideras när de läggs till i lagret. Om den är satt till true anropas IsValid för varje geometri när den läggs till i lagret och om valideringen misslyckas är IsValid falskt och GisException kastas."
type: docs
weight: 90
url: /sv/net/aspose.gis/driveroptions/validategeometriesonwrite/
---
## DriverOptions.ValidateGeometriesOnWrite property

Bestämmer om geometrier ska valideras när de läggs till i lagret. Om den är satt till `true` anropas [`IsValid`](../../../aspose.gis.geometries/geometry/isvalid/) för varje geometri när den läggs till i lagret, och om valideringen misslyckas ([`IsValid`](../../../aspose.gis.geometries/geometry/isvalid/) är `false`), kastas [`GisException`](../../gisexception/).

```csharp
public bool ValidateGeometriesOnWrite { get; set; }
```

## Anmärkningar

Detta är ett skapandealternativ - det påverkar inte öppning.

### Se även

* class [DriverOptions](../)
* namespace [Aspose.Gis](../../driveroptions/)
* assembly [Aspose.GIS](../../../)


