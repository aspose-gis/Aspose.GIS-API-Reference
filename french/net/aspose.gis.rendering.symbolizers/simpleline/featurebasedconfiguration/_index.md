---
title: "SimpleLine.FeatureBasedConfiguration"
second_title: "Référence de l'API Aspose.GIS pour .NET"
description: "Propriété SimpleLine. Un rappel qui est utilisé pour configurer ce symboliseur avant le rendu d'une entité."
type: docs
weight: 60
url: /fr/net/aspose.gis.rendering.symbolizers/simpleline/featurebasedconfiguration/
---
## SimpleLine.FeatureBasedConfiguration property

Un rappel utilisé pour configurer ce symboleur avant le rendu d'une entité.

```csharp
public Action<Feature, SimpleLine> FeatureBasedConfiguration { get; set; }
```

## Remarques

Ce rappel est invoqué avant le rendu de chaque entité. Il accepte une entité qui est sur le point d'être rendue et un clone de ce symboliseur. En modifiant les propriétés du clone, il est possible de mettre à jour le comportement du symboliseur en fonction des attributs de l'entité.

### Voir aussi

* class [Feature](../../../aspose.gis/feature/)
* class [SimpleLine](../)
* namespace [Aspose.Gis.Rendering.Symbolizers](../../simpleline/)
* assembly [Aspose.GIS](../../../)


