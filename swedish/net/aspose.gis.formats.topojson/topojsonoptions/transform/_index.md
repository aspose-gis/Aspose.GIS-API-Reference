---
title: "TopoJsonOptions.Transform"
second_title: "Aspose.GIS för .NET API-referens"
description: "TopoJsonOptions-egenskap. Anger transform-objektet som ska användas för att kvantisera koordinater och delta-koda bågar i utgående TopoJSON"
type: docs
weight: 60
url: /sv/net/aspose.gis.formats.topojson/topojsonoptions/transform/
---
## TopoJsonOptions.Transform property

Anger transform-objektet som ska användas för att kvantisera koordinater och delta-koda bågar i utdata-TopoJSON.

```csharp
public TopoJsonTransform Transform { get; set; }
```

## Anmärkningar

Detta är ett skrivalternativ – det påverkar inte läsning. Detta alternativ är ömsesidigt uteslutande med [`QuantizationNumber`](../quantizationnumber/) – endast ett av dessa två alternativ kan vara icke-`null`. Om detta inte är `null` – kvantiseras utgående TopoJSON-koordinater och bågar delta-kodas med det angivna transform-objektet. Se TopoJSON-specifikationen för mer detaljer om transform-objektet. Standardvärdet är `null`.

### Se även

* class [TopoJsonTransform](../../topojsontransform/)
* class [TopoJsonOptions](../)
* namespace [Aspose.Gis.Formats.TopoJson](../../topojsonoptions/)
* assembly [Aspose.GIS](../../../)


