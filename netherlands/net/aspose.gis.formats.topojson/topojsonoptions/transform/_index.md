---
title: "TopoJsonOptions.Transform"
second_title: "Aspose.GIS voor .NET API-referentie"
description: "TopoJsonOptions eigenschap. Specificeert het transformatie‑object dat moet worden gebruikt om coördinaten te kwantiseren en arcs te delta‑encoderen in de uitvoer‑TopoJSON"
type: docs
weight: 60
url: /nl/net/aspose.gis.formats.topojson/topojsonoptions/transform/
---
## TopoJsonOptions.Transform property

Specificeert het transformatie‑object dat gebruikt wordt om coördinaten te kwantiseren en boogsegmenten delta‑gecodeerd in de uitvoer‑TopoJSON.

```csharp
public TopoJsonTransform Transform { get; set; }
```

## Opmerkingen

Dit is een schrijfoptie - het heeft geen invloed op het lezen. Deze optie is onderling exclusief met [`QuantizationNumber`](../quantizationnumber/) - slechts één van deze twee opties mag niet `null` zijn. Als dit niet `null` is - worden de uitvoer‑TopoJSON‑coördinaten gekwantiseerd en worden arcs delta‑gecodeerd met het opgegeven transformatie‑object. Raadpleeg de TopoJSON-specificatie voor meer details over het transformatie‑object. Standaard is `null`.

### Zie ook

* class [TopoJsonTransform](../../topojsontransform/)
* class [TopoJsonOptions](../)
* namespace [Aspose.Gis.Formats.TopoJson](../../topojsonoptions/)
* assembly [Aspose.GIS](../../../)


