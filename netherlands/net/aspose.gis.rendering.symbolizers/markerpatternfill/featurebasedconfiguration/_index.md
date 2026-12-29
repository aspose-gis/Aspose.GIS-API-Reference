---
title: "MarkerPatternFill.FeatureBasedConfiguration"
second_title: "Aspose.GIS voor .NET API-referentie"
description: "MarkerPatternFill eigenschap. Een callback die wordt gebruikt om deze symbolizer te configureren vóór het renderen van een feature."
type: docs
weight: 20
url: /nl/net/aspose.gis.rendering.symbolizers/markerpatternfill/featurebasedconfiguration/
---
## MarkerPatternFill.FeatureBasedConfiguration property

Een callback die wordt gebruikt om deze symbolizer te configureren vóór het renderen van een feature.

```csharp
public Action<Feature, MarkerPatternFill> FeatureBasedConfiguration { get; set; }
```

## Opmerkingen

Deze callback wordt aangeroepen vóór het renderen van elke feature. Hij accepteert een feature die gaat worden gerenderd en een kloon van deze symbolizer. Door de eigenschappen van de kloon te wijzigen, is het mogelijk het gedrag van de symbolizer bij te werken op basis van de attributen van de feature.

### Zie ook

* class [Feature](../../../aspose.gis/feature/)
* class [MarkerPatternFill](../)
* namespace [Aspose.Gis.Rendering.Symbolizers](../../markerpatternfill/)
* assembly [Aspose.GIS](../../../)


