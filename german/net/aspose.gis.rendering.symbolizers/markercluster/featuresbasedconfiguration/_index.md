---
title: "MarkerCluster.FeaturesBasedConfiguration"
second_title: "Aspose.GIS für .NET API-Referenz"
description: "MarkerCluster-Eigenschaft. Ein Rückruf, der verwendet wird, um diesen Symbolisierer vor dem Rendern eines Clusterzentrums zu konfigurieren."
type: docs
weight: 20
url: /de/net/aspose.gis.rendering.symbolizers/markercluster/featuresbasedconfiguration/
---
## MarkerCluster.FeaturesBasedConfiguration property

Ein Callback, der verwendet wird, um diesen Symbolisierer vor dem Rendern eines Clusterzentrums zu konfigurieren.

```csharp
public Action<IEnumerable<Feature>, MarkerCluster> FeaturesBasedConfiguration { get; set; }
```

## Bemerkungen

Dieser Rückruf wird aufgerufen, bevor jedes Clusterzentrum gerendert wird. Er akzeptiert ein Feature, das gerendert werden soll, und eine Kopie dieses Symbolisierers. Durch Ändern der Eigenschaften der Kopie kann das Verhalten des Symbolisierers basierend auf den Attributen der Features aktualisiert werden.

### Siehe auch

* class [Feature](../../../aspose.gis/feature/)
* class [MarkerCluster](../)
* namespace [Aspose.Gis.Rendering.Symbolizers](../../markercluster/)
* assembly [Aspose.GIS](../../../)


