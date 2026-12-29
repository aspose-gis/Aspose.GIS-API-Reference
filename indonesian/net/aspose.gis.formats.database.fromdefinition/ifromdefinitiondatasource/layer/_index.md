---
title: "IFromDefinitionDataSource.Layer"
second_title: "Referensi API Aspose.GIS untuk .NET"
description: "Properti IFromDefinitionDataSource. Properti yang mengembalikan objek yang mengimplementasikan IQueryable yang memungkinkan kueri LINQ dilakukan terhadap basis data."
type: docs
weight: 10
url: /id/net/aspose.gis.formats.database.fromdefinition/ifromdefinitiondatasource/layer/
---
## IFromDefinitionDataSource.Layer property

Properti yang mengembalikan objek yang mengimplementasikan IQueryable yang memungkinkan kueri LINQ dilakukan terhadap basis data.

```csharp
public IQueryable<Feature> Layer { get; }
```

### Nilai Kembali

IQueryable

## Catatan

Selanjutnya kueri dapat dijalankan dengan cara standar melalui ToArray() atau ToList() secara sinkron, atau secara asinkron dengan mengekstrak seluruh lapisan menggunakan [`ToVectorLayerAsync`](../../queryablelayerextension/tovectorlayerasync/).

### Lihat Juga

* class [Feature](../../../aspose.gis/feature/)
* interface [IFromDefinitionDataSource](../)
* namespace [Aspose.Gis.Formats.Database.FromDefinition](../../ifromdefinitiondatasource/)
* assembly [Aspose.GIS](../../../)


