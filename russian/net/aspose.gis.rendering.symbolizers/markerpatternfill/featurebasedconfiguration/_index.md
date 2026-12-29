---
title: "MarkerPatternFill.FeatureBasedConfiguration"
second_title: "Справочник API Aspose.GIS для .NET"
description: "Свойство MarkerPatternFill. Обратный вызов, используемый для настройки этого символизатора перед отрисовкой объекта."
type: docs
weight: 20
url: /ru/net/aspose.gis.rendering.symbolizers/markerpatternfill/featurebasedconfiguration/
---
## MarkerPatternFill.FeatureBasedConfiguration property

Обратный вызов, используемый для настройки этого символизатора перед отрисовкой объекта.

```csharp
public Action<Feature, MarkerPatternFill> FeatureBasedConfiguration { get; set; }
```

## Примечания

Этот обратный вызов вызывается перед отрисовкой каждого объекта. Он принимает объект, который собирается быть отрисован, и клон этого символизатора. Изменяя свойства клона, можно обновить поведение символизатора на основе атрибутов объекта.

### См. также

* class [Feature](../../../aspose.gis/feature/)
* class [MarkerPatternFill](../)
* namespace [Aspose.Gis.Rendering.Symbolizers](../../markerpatternfill/)
* assembly [Aspose.GIS](../../../)


