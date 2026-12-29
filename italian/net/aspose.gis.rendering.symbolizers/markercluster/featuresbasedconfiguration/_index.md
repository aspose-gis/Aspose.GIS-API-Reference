---
title: "MarkerCluster.FeaturesBasedConfiguration"
second_title: "Aspose.GIS per .NET Riferimento API"
description: "Proprietà MarkerCluster. Un callback utilizzato per configurare questo symbolizer prima del rendering di un centro cluster"
type: docs
weight: 20
url: /it/net/aspose.gis.rendering.symbolizers/markercluster/featuresbasedconfiguration/
---
## MarkerCluster.FeaturesBasedConfiguration property

Una callback utilizzata per configurare questo simbolizzatore prima del rendering di un centro di cluster.

```csharp
public Action<IEnumerable<Feature>, MarkerCluster> FeaturesBasedConfiguration { get; set; }
```

## Osservazioni

Questo callback viene invocato prima del rendering di ogni centro cluster. Accetta una feature che sta per essere renderizzata e una copia di questo symbolizer. Modificando le proprietà della copia, è possibile aggiornare il comportamento del symbolizer in base agli attributi delle feature.

### Vedi anche

* class [Feature](../../../aspose.gis/feature/)
* class [MarkerCluster](../)
* namespace [Aspose.Gis.Rendering.Symbolizers](../../markercluster/)
* assembly [Aspose.GIS](../../../)


