---
title: "IFromDefinitionDataSource.Layer"
second_title: "Aspose.GIS för .NET API-referens"
description: "IFromDefinitionDataSource-egenskap. Egenskap som returnerar ett objekt som implementerar ett IQueryable som möjliggör LINQ-frågor mot en databas."
type: docs
weight: 10
url: /sv/net/aspose.gis.formats.database.fromdefinition/ifromdefinitiondatasource/layer/
---
## IFromDefinitionDataSource.Layer property

Egenskap som returnerar ett objekt som implementerar ett IQueryable och möjliggör LINQ‑frågor mot en databas.

```csharp
public IQueryable<Feature> Layer { get; }
```

### Returvärde

IQueryable

## Anmärkningar

Dessutom kan frågan köras på standard sätt via ToArray() eller ToList() synkront, eller på ett asynkront sätt med extraheringen av hela lagret [`ToVectorLayerAsync`](../../queryablelayerextension/tovectorlayerasync/) kan användas.

### Se även

* class [Feature](../../../aspose.gis/feature/)
* interface [IFromDefinitionDataSource](../)
* namespace [Aspose.Gis.Formats.Database.FromDefinition](../../ifromdefinitiondatasource/)
* assembly [Aspose.GIS](../../../)


