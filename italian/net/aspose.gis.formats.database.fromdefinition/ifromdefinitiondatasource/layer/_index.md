---
title: "IFromDefinitionDataSource.Layer"
second_title: "Aspose.GIS per .NET Riferimento API"
description: "Proprietà IFromDefinitionDataSource. Proprietà che restituisce un oggetto che implementa IQueryable e consente di eseguire query LINQ su un database."
type: docs
weight: 10
url: /it/net/aspose.gis.formats.database.fromdefinition/ifromdefinitiondatasource/layer/
---
## IFromDefinitionDataSource.Layer property

Proprietà che restituisce un oggetto che implementa un IQueryable che consente di eseguire query LINQ su un database.

```csharp
public IQueryable<Feature> Layer { get; }
```

### Valore di ritorno

IQueryable

## Osservazioni

Inoltre la query può essere eseguita nel modo standard tramite ToArray() o ToList() in modo sincrono, oppure in modo asincrono con l'estrazione dell'intero layer [`ToVectorLayerAsync`](../../queryablelayerextension/tovectorlayerasync/) può essere utilizzata.

### Vedi anche

* class [Feature](../../../aspose.gis/feature/)
* interface [IFromDefinitionDataSource](../)
* namespace [Aspose.Gis.Formats.Database.FromDefinition](../../ifromdefinitiondatasource/)
* assembly [Aspose.GIS](../../../)


