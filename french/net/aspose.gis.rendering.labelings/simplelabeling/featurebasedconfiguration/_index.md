---
title: "SimpleLabeling.FeatureBasedConfiguration"
second_title: "Référence de l'API Aspose.GIS pour .NET"
description: "Propriété SimpleLabeling. Un rappel utilisé pour configurer ce libellage avant le traitement d'une entité"
type: docs
weight: 20
url: /fr/net/aspose.gis.rendering.labelings/simplelabeling/featurebasedconfiguration/
---
## SimpleLabeling.FeatureBasedConfiguration property

Un rappel utilisé pour configurer cet étiquetage avant le traitement d'une entité.

```csharp
public Action<Feature, SimpleLabeling> FeatureBasedConfiguration { get; set; }
```

## Remarques

Ce rappel est invoqué avant l'étiquetage de chaque entité. Il accepte une entité qui est sur le point d'être étiquetée ainsi qu'un clone de cet étiquetage. En modifiant les propriétés du clone, il est possible de mettre à jour le comportement de l'étiquetage en fonction des attributs de l'entité.

### Voir aussi

* class [Feature](../../../aspose.gis/feature/)
* class [SimpleLabeling](../)
* namespace [Aspose.Gis.Rendering.Labelings](../../simplelabeling/)
* assembly [Aspose.GIS](../../../)


