---
title: "IFromDefinitionDataSource.Layer"
second_title: "Aspose.GIS voor .NET API-referentie"
description: "IFromDefinitionDataSource property. Eigenschap die een object retourneert dat een IQueryable implementeert en waarmee LINQ‑query's tegen een database kunnen worden uitgevoerd."
type: docs
weight: 10
url: /nl/net/aspose.gis.formats.database.fromdefinition/ifromdefinitiondatasource/layer/
---
## IFromDefinitionDataSource.Layer property

Eigenschap die een object retourneert dat een IQueryable implementeert en waarmee LINQ-query's tegen een database kunnen worden uitgevoerd.

```csharp
public IQueryable<Feature> Layer { get; }
```

### Retourwaarde

IQueryable

## Opmerkingen

Verder kan de query op de standaard manier synchroon worden uitgevoerd via ToArray() of ToList(), of asynchroon met de extractie van de volledige laag via [`ToVectorLayerAsync`](../../queryablelayerextension/tovectorlayerasync/) kan worden gebruikt.

### Zie ook

* class [Feature](../../../aspose.gis/feature/)
* interface [IFromDefinitionDataSource](../)
* namespace [Aspose.Gis.Formats.Database.FromDefinition](../../ifromdefinitiondatasource/)
* assembly [Aspose.GIS](../../../)


