---
title: "SimpleFill.FeatureBasedConfiguration"
second_title: "Справочник API Aspose.GIS для .NET"
description: "Свойство SimpleFill. Обратный вызов, который используется для настройки этого символизатора перед отрисовкой объекта"
type: docs
weight: 20
url: /ru/net/aspose.gis.rendering.symbolizers/simplefill/featurebasedconfiguration/
---
## SimpleFill.FeatureBasedConfiguration property

Обратный вызов, используемый для настройки этого символизатора перед отрисовкой объекта.

```csharp
public Action<Feature, SimpleFill> FeatureBasedConfiguration { get; set; }
```

## Примечания

Этот обратный вызов вызывается перед отрисовкой каждого объекта. Он принимает объект, который собирается быть отрисован, и клон этого символизатора. Изменяя свойства клона, можно обновить поведение символизатора на основе атрибутов объекта.

### См. также

* class [Feature](../../../aspose.gis/feature/)
* class [SimpleFill](../)
* namespace [Aspose.Gis.Rendering.Symbolizers](../../simplefill/)
* assembly [Aspose.GIS](../../../)


