---
title: "MarkerCluster.FeaturesBasedConfiguration"
second_title: "Aspose.GIS voor .NET API-referentie"
description: "MarkerCluster eigenschap. Een callback die wordt gebruikt om deze symbolizer te configureren vóór het renderen van een clustercentrum."
type: docs
weight: 20
url: /nl/net/aspose.gis.rendering.symbolizers/markercluster/featuresbasedconfiguration/
---
## MarkerCluster.FeaturesBasedConfiguration property

Een callback die wordt gebruikt om deze symbolizer te configureren vóór het renderen van een clustercentrum.

```csharp
public Action<IEnumerable<Feature>, MarkerCluster> FeaturesBasedConfiguration { get; set; }
```

## Opmerkingen

Deze callback wordt aangeroepen vóór het renderen van elk clustercentrum. Het accepteert een feature die gaat worden gerenderd en een kloon van deze symbolizer. Door de eigenschappen van de kloon te wijzigen, is het mogelijk het gedrag van de symbolizer bij te werken op basis van de attributen van de features.

### Zie ook

* class [Feature](../../../aspose.gis/feature/)
* class [MarkerCluster](../)
* namespace [Aspose.Gis.Rendering.Symbolizers](../../markercluster/)
* assembly [Aspose.GIS](../../../)


