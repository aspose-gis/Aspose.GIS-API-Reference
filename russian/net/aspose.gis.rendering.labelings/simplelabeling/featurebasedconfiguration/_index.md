---
title: "SimpleLabeling.FeatureBasedConfiguration"
second_title: "Справочник API Aspose.GIS для .NET"
description: "Свойство SimpleLabeling. Обратный вызов, используемый для настройки этой разметки перед обработкой объекта"
type: docs
weight: 20
url: /ru/net/aspose.gis.rendering.labelings/simplelabeling/featurebasedconfiguration/
---
## SimpleLabeling.FeatureBasedConfiguration property

Обратный вызов, используемый для настройки этой разметки перед обработкой объекта.

```csharp
public Action<Feature, SimpleLabeling> FeatureBasedConfiguration { get; set; }
```

## Примечания

Этот обратный вызов вызывается перед маркировкой каждого объекта. Он принимает объект, который собирается быть маркирован, и клон этой маркировки. Изменяя свойства клона, можно обновить поведение маркировки на основе атрибутов объекта.

### См. также

* class [Feature](../../../aspose.gis/feature/)
* class [SimpleLabeling](../)
* namespace [Aspose.Gis.Rendering.Labelings](../../simplelabeling/)
* assembly [Aspose.GIS](../../../)


