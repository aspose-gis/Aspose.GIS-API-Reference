---
title: "IFromDefinitionDataSource.Layer"
second_title: "Référence de l'API Aspose.GIS pour .NET"
description: "Propriété IFromDefinitionDataSource. Propriété qui renvoie un objet implémentant IQueryable, permettant d'effectuer des requêtes LINQ sur une base de données."
type: docs
weight: 10
url: /fr/net/aspose.gis.formats.database.fromdefinition/ifromdefinitiondatasource/layer/
---
## IFromDefinitionDataSource.Layer property

Propriété qui renvoie un objet implémentant IQueryable et permettant d'effectuer des requêtes LINQ contre une base de données.

```csharp
public IQueryable<Feature> Layer { get; }
```

### Valeur de retour

IQueryable

## Remarques

De plus, la requête peut être exécutée de manière standard via ToArray() ou ToList() de façon synchrone, ou de façon asynchrone en utilisant l'extraction de toute la couche [`ToVectorLayerAsync`](../../queryablelayerextension/tovectorlayerasync/).

### Voir aussi

* class [Feature](../../../aspose.gis/feature/)
* interface [IFromDefinitionDataSource](../)
* namespace [Aspose.Gis.Formats.Database.FromDefinition](../../ifromdefinitiondatasource/)
* assembly [Aspose.GIS](../../../)


