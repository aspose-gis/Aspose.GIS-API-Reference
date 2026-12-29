---
title: "IFromDefinitionDataSource.Layer"
second_title: "Aspose.GIS für .NET API-Referenz"
description: "IFromDefinitionDataSource-Eigenschaft. Eigenschaft, die ein Objekt zurückgibt, das ein IQueryable implementiert und LINQ-Abfragen gegen eine Datenbank ermöglicht"
type: docs
weight: 10
url: /de/net/aspose.gis.formats.database.fromdefinition/ifromdefinitiondatasource/layer/
---
## IFromDefinitionDataSource.Layer property

Eigenschaft, die ein Objekt zurückgibt, das ein IQueryable implementiert und LINQ‑Abfragen gegen eine Datenbank ermöglicht.

```csharp
public IQueryable<Feature> Layer { get; }
```

### Rückgabewert

IQueryable

## Bemerkungen

Weiter kann die Abfrage auf herkömmliche Weise synchron über `ToArray()` oder `ToList()` ausgeführt werden, oder es kann ein asynchroner Ansatz mit der Extraktion des gesamten Layers [`ToVectorLayerAsync`](../../queryablelayerextension/tovectorlayerasync/) verwendet werden.

### Siehe auch

* class [Feature](../../../aspose.gis/feature/)
* interface [IFromDefinitionDataSource](../)
* namespace [Aspose.Gis.Formats.Database.FromDefinition](../../ifromdefinitiondatasource/)
* assembly [Aspose.GIS](../../../)


