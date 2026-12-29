---
title: "MarkerCluster.FeaturesBasedConfiguration"
second_title: "Справочник API Aspose.GIS для .NET"
description: "Свойство MarkerCluster. Обратный вызов, используемый для настройки этого символизатора перед отрисовкой центра кластера."
type: docs
weight: 20
url: /ru/net/aspose.gis.rendering.symbolizers/markercluster/featuresbasedconfiguration/
---
## MarkerCluster.FeaturesBasedConfiguration property

Обратный вызов, используемый для настройки этого символизатора перед рендерингом центра кластера.

```csharp
public Action<IEnumerable<Feature>, MarkerCluster> FeaturesBasedConfiguration { get; set; }
```

## Примечания

Этот обратный вызов вызывается перед отрисовкой каждого центра кластера. Он принимает объект features, который собирается отрисовываться, и клон этого символизатора. Изменяя свойства клона, можно обновлять поведение символизатора в зависимости от атрибутов features.

### См. также

* class [Feature](../../../aspose.gis/feature/)
* class [MarkerCluster](../)
* namespace [Aspose.Gis.Rendering.Symbolizers](../../markercluster/)
* assembly [Aspose.GIS](../../../)


