---
title: "TopoJsonOptions.QuantizationNumber"
second_title: "Aspose.GIS voor .NET API-referentie"
description: "TopoJsonOptions eigenschap. Specificeert het kwantisatienummer dat moet worden gebruikt om coördinaten te kwantiseren en arcs te delta‑encoderen in de uitvoer‑TopoJSON"
type: docs
weight: 50
url: /nl/net/aspose.gis.formats.topojson/topojsonoptions/quantizationnumber/
---
## TopoJsonOptions.QuantizationNumber property

Specificeert het kwantisatienummer dat gebruikt wordt om coördinaten te kwantiseren en boogsegmenten delta‑gecodeerd in de uitvoer‑TopoJSON.

```csharp
public int? QuantizationNumber { get; set; }
```

### Uitzonderingen

| uitzondering | conditie |
| --- | --- |
| ArgumentOutOfRangeException | Argument is kleiner dan twee. |

## Opmerkingen

Dit is een schrijfoptie - het heeft geen invloed op het lezen. Deze optie is onderling exclusief met [`Transform`](../transform/) - slechts één van deze twee opties mag niet `null` zijn. Als dit niet `null` is - worden de uitvoer‑TopoJSON‑coördinaten gekwantiseerd en worden arcs delta‑gecodeerd met het opgegeven kwantisatienummer. Het kwantisatienummer bepaalt het maximale aantal uitdrukbare waarden per dimensie in de resulterende gekwantiseerde coördinaten; doorgaans wordt een macht van tien gekozen. Standaard is `null`.

### Zie ook

* class [TopoJsonOptions](../)
* namespace [Aspose.Gis.Formats.TopoJson](../../topojsonoptions/)
* assembly [Aspose.GIS](../../../)


