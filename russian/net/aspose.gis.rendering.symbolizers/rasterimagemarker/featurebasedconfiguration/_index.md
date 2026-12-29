---
title: "RasterImageMarker.FeatureBasedConfiguration"
second_title: "Справочник API Aspose.GIS для .NET"
description: "Свойство RasterImageMarker. Обратный вызов, используемый для настройки этого символизатора перед отрисовкой объекта."
type: docs
weight: 20
url: /ru/net/aspose.gis.rendering.symbolizers/rasterimagemarker/featurebasedconfiguration/
---
## RasterImageMarker.FeatureBasedConfiguration property

Обратный вызов, используемый для настройки этого символизатора перед отрисовкой объекта.

```csharp
public Action<Feature, RasterImageMarker> FeatureBasedConfiguration { get; set; }
```

## Примечания

Этот обратный вызов вызывается перед отрисовкой каждого объекта. Он принимает объект, который собирается быть отрисован, и клон этого символизатора. Изменяя свойства клона, можно обновить поведение символизатора на основе атрибутов объекта.

### См. также

* class [Feature](../../../aspose.gis/feature/)
* class [RasterImageMarker](../)
* namespace [Aspose.Gis.Rendering.Symbolizers](../../rasterimagemarker/)
* assembly [Aspose.GIS](../../../)


