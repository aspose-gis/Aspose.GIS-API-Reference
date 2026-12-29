---
title: "SimpleLabeling.FeatureBasedConfiguration"
second_title: "Aspose.GIS per .NET Riferimento API"
description: "Proprietà SimpleLabeling. Un callback utilizzato per configurare questa etichettatura prima di gestire una feature"
type: docs
weight: 20
url: /it/net/aspose.gis.rendering.labelings/simplelabeling/featurebasedconfiguration/
---
## SimpleLabeling.FeatureBasedConfiguration property

Una callback utilizzata per configurare questa etichettatura prima di gestire una feature.

```csharp
public Action<Feature, SimpleLabeling> FeatureBasedConfiguration { get; set; }
```

## Osservazioni

Questa callback viene invocata prima di etichettare ogni feature. Accetta una feature che sta per essere etichettata e una copia di questa etichettatura. Modificando le proprietà della copia, è possibile aggiornare il comportamento dell'etichettatura in base agli attributi della feature.

### Vedi anche

* class [Feature](../../../aspose.gis/feature/)
* class [SimpleLabeling](../)
* namespace [Aspose.Gis.Rendering.Labelings](../../simplelabeling/)
* assembly [Aspose.GIS](../../../)


