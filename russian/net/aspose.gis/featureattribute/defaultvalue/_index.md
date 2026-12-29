---
title: "FeatureAttribute.DefaultValue"
second_title: "Справочник API Aspose.GIS для .NET"
description: "Свойство FeatureAttribute. Получает или задает значение атрибута, указывающее на отсутствие данных"
type: docs
weight: 50
url: /ru/net/aspose.gis/featureattribute/defaultvalue/
---
## FeatureAttribute.DefaultValue property

Получает или задает значение атрибута, указывающее на отсутствие данных.

```csharp
public object DefaultValue { get; set; }
```

### Исключения

| исключение | условие |
| --- | --- |
| InvalidOperationException | Атрибут заблокирован. |
| InvalidOperationException | Атрибут не допускает значения `null`. |

## Примечания

Это значение представляет отсутствующую информацию, когда атрибут не допускает значение `null`. Для атрибутов, которые допускают значение `null` ([`CanBeNull`](../canbenull/) == `true`), `DefaultValue` равно `null`, если явно не изменено.

### См. также

* class [FeatureAttribute](../)
* namespace [Aspose.Gis](../../featureattribute/)
* assembly [Aspose.GIS](../../../)


