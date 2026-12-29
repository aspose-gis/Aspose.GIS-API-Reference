---
title: "SimpleLine.FeatureBasedConfiguration"
second_title: "Aspose.GIS für .NET API-Referenz"
description: "SimpleLine-Eigenschaft. Ein Rückruf, der verwendet wird, um diesen Symbolisierer vor dem Rendern eines Features zu konfigurieren"
type: docs
weight: 60
url: /de/net/aspose.gis.rendering.symbolizers/simpleline/featurebasedconfiguration/
---
## SimpleLine.FeatureBasedConfiguration property

Ein Rückruf, der verwendet wird, um diesen Symbolisierer vor dem Rendern eines Features zu konfigurieren.

```csharp
public Action<Feature, SimpleLine> FeatureBasedConfiguration { get; set; }
```

## Bemerkungen

Dieser Rückruf wird vor dem Rendern jedes Features aufgerufen. Er akzeptiert ein Feature, das gerade gerendert werden soll, und eine Kopie dieses Symbolisierers. Durch Ändern der Eigenschaften der Kopie ist es möglich, das Verhalten des Symbolisierers basierend auf den Attributen des Features zu aktualisieren.

### Siehe auch

* class [Feature](../../../aspose.gis/feature/)
* class [SimpleLine](../)
* namespace [Aspose.Gis.Rendering.Symbolizers](../../simpleline/)
* assembly [Aspose.GIS](../../../)


