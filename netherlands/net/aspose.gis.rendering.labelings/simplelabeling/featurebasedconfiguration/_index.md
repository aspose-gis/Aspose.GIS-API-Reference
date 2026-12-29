---
title: "SimpleLabeling.FeatureBasedConfiguration"
second_title: "Aspose.GIS voor .NET API-referentie"
description: "SimpleLabeling property. Een callback die wordt gebruikt om deze labeling te configureren vóór het verwerken van een feature."
type: docs
weight: 20
url: /nl/net/aspose.gis.rendering.labelings/simplelabeling/featurebasedconfiguration/
---
## SimpleLabeling.FeatureBasedConfiguration property

Een callback die wordt gebruikt om deze labeling te configureren voordat een object wordt verwerkt.

```csharp
public Action<Feature, SimpleLabeling> FeatureBasedConfiguration { get; set; }
```

## Opmerkingen

Deze callback wordt aangeroepen vóór het labelen van elk object. Het accepteert een object dat gelabeld gaat worden en een kloon van deze labeling. Door eigenschappen van de kloon te wijzigen, is het mogelijk het gedrag van de labeling bij te werken op basis van de attributen van het object.

### Zie ook

* class [Feature](../../../aspose.gis/feature/)
* class [SimpleLabeling](../)
* namespace [Aspose.Gis.Rendering.Labelings](../../simplelabeling/)
* assembly [Aspose.GIS](../../../)


