---
title: "MarkerLine.FeatureBasedConfiguration"
second_title: "Aspose.GIS per .NET Riferimento API"
description: "Proprietà MarkerLine. Una callback utilizzata per configurare questo simbolizzatore prima del rendering di una feature"
type: docs
weight: 20
url: /it/net/aspose.gis.rendering.symbolizers/markerline/featurebasedconfiguration/
---
## MarkerLine.FeatureBasedConfiguration property

Una callback che viene usata per configurare questo simbolizzatore prima di renderizzare una feature.

```csharp
public Action<Feature, MarkerLine> FeatureBasedConfiguration { get; set; }
```

## Osservazioni

Questo callback viene invocato prima del rendering di ogni feature. Accetta una feature che sta per essere renderizzata e una copia di questo simbolizzatore. Modificando le proprietà della copia, è possibile aggiornare il comportamento del simbolizzatore in base agli attributi della feature.

### Vedi anche

* class [Feature](../../../aspose.gis/feature/)
* class [MarkerLine](../)
* namespace [Aspose.Gis.Rendering.Symbolizers](../../markerline/)
* assembly [Aspose.GIS](../../../)


