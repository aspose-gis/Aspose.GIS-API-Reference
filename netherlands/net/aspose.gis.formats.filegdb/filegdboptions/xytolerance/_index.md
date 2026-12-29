---
title: "FileGdbOptions.XYTolerance"
second_title: "Aspose.GIS voor .NET API-referentie"
description: "FileGdbOptions eigenschap. X- en Y-snap-tolerantie"
type: docs
weight: 100
url: /nl/net/aspose.gis.formats.filegdb/filegdboptions/xytolerance/
---
## FileGdbOptions.XYTolerance property

X‑ en Y‑snap tolerantie.

```csharp
public double? XYTolerance { get; set; }
```

## Opmerkingen

Dit is een creatie‑optie en heeft geen invloed op lezen en bewerken. Deze parameter regelt een snap‑tolerantie die wordt gebruikt voor geavanceerde ArcGIS‑functies. Het heeft geen invloed op het gedrag van Aspose.GIS, maar kan door ArcGIS worden gebruikt. De eenheid van de parameter is dezelfde als die van het ruimtelijk referentiesysteem. Als deze is ingesteld op `null`, wordt de standaardwaarde gebruikt. De standaardwaarde hangt af van het ruimtelijk referentiesysteem en is gelijk aan 0.000000008983153 graden voor geografische systemen of 0.001 meter voor geprojecteerde systemen (waarden worden omgezet naar de eenheden van het ruimtelijk referentiesysteem). Als het ruimtelijk referentiesysteem onbekend is, is de standaard 0.001.

### Zie ook

* class [FileGdbOptions](../)
* namespace [Aspose.Gis.Formats.FileGdb](../../filegdboptions/)
* assembly [Aspose.GIS](../../../)


