---
title: "IFromDefinitionDataSource.Layer"
second_title: "Справочник API Aspose.GIS для .NET"
description: "Свойство IFromDefinitionDataSource. Свойство, которое возвращает объект, реализующий IQueryable и позволяющий выполнять LINQ‑запросы к базе данных."
type: docs
weight: 10
url: /ru/net/aspose.gis.formats.database.fromdefinition/ifromdefinitiondatasource/layer/
---
## IFromDefinitionDataSource.Layer property

Свойство, возвращающее объект, реализующий IQueryable, позволяющий выполнять LINQ‑запросы к базе данных.

```csharp
public IQueryable<Feature> Layer { get; }
```

### Возвращаемое значение

IQueryable

## Примечания

Далее запрос можно выполнить стандартным способом через ToArray() или ToList() синхронно, либо асинхронно, используя извлечение всего слоя [`ToVectorLayerAsync`](../../queryablelayerextension/tovectorlayerasync/).

### См. также

* class [Feature](../../../aspose.gis/feature/)
* interface [IFromDefinitionDataSource](../)
* namespace [Aspose.Gis.Formats.Database.FromDefinition](../../ifromdefinitiondatasource/)
* assembly [Aspose.GIS](../../../)


