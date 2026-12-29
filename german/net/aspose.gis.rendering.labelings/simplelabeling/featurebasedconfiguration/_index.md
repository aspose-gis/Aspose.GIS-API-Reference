---
title: "SimpleLabeling.FeatureBasedConfiguration"
second_title: "Aspose.GIS für .NET API-Referenz"
description: "SimpleLabeling Eigenschaft. Ein Callback, der verwendet wird, um dieses Labeling vor der Verarbeitung eines Features zu konfigurieren"
type: docs
weight: 20
url: /de/net/aspose.gis.rendering.labelings/simplelabeling/featurebasedconfiguration/
---
## SimpleLabeling.FeatureBasedConfiguration property

Ein Callback, der verwendet wird, um diese Beschriftung vor der Verarbeitung eines Features zu konfigurieren.

```csharp
public Action<Feature, SimpleLabeling> FeatureBasedConfiguration { get; set; }
```

## Bemerkungen

Dieser Callback wird aufgerufen, bevor jedes Feature gelabelt wird. Er akzeptiert ein Feature, das gelabelt werden soll, und eine Kopie dieses Labelings. Durch Ändern der Eigenschaften der Kopie kann das Verhalten des Labelings basierend auf den Attributen des Features aktualisiert werden.

### Siehe auch

* class [Feature](../../../aspose.gis/feature/)
* class [SimpleLabeling](../)
* namespace [Aspose.Gis.Rendering.Labelings](../../simplelabeling/)
* assembly [Aspose.GIS](../../../)


