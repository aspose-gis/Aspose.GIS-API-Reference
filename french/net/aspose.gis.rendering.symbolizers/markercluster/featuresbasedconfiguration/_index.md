---
title: "MarkerCluster.FeaturesBasedConfiguration"
second_title: "Référence de l'API Aspose.GIS pour .NET"
description: "Propriété MarkerCluster. Un rappel utilisé pour configurer ce symboliseur avant le rendu d'un centre de cluster."
type: docs
weight: 20
url: /fr/net/aspose.gis.rendering.symbolizers/markercluster/featuresbasedconfiguration/
---
## MarkerCluster.FeaturesBasedConfiguration property

Un rappel utilisé pour configurer ce symboliseur avant le rendu d'un centre de groupe.

```csharp
public Action<IEnumerable<Feature>, MarkerCluster> FeaturesBasedConfiguration { get; set; }
```

## Remarques

Ce rappel est invoqué avant le rendu de chaque centre de cluster. Il accepte une entité qui est sur le point d'être rendue et un clone de ce symboliseur. En modifiant les propriétés du clone, il est possible de mettre à jour le comportement du symboliseur en fonction des attributs des entités.

### Voir aussi

* class [Feature](../../../aspose.gis/feature/)
* class [MarkerCluster](../)
* namespace [Aspose.Gis.Rendering.Symbolizers](../../markercluster/)
* assembly [Aspose.GIS](../../../)


