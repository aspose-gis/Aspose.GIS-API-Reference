---
title: "MultiStreamPath.Location"
second_title: "Справочник API Aspose.GIS для .NET"
description: "Свойство MultiStreamPath. Возвращает строковое представление расположения этого AbstractPath."
type: docs
weight: 20
url: /ru/net/aspose.gis/multistreampath/location/
---
## MultiStreamPath.Location property

Получает строковое представление местоположения этого `AbstractPath`.

```csharp
public override string Location { get; }
```

## Примечания

Любые два [`AbstractPath`](../../abstractpath/), у которых одинаковые `Location`, указывают на один и тот же файл или каталог. Строковое представление должно использовать [`Separator`](../separator/) для разделения уровней каталогов. Например, для локальной файловой системы расположение представляет собой путь в файловой системе, а для Azure Blob — путь к блобу внутри контейнера.

### См. также

* class [MultiStreamPath](../)
* namespace [Aspose.Gis](../../multistreampath/)
* assembly [Aspose.GIS](../../../)


