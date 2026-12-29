---
title: "RasterImageMarker.FeatureBasedConfiguration"
second_title: "Référence de l'API Aspose.GIS pour .NET"
description: "Propriété RasterImageMarker. Un rappel utilisé pour configurer ce symboliseur avant le rendu d'une entité."
type: docs
weight: 20
url: /fr/net/aspose.gis.rendering.symbolizers/rasterimagemarker/featurebasedconfiguration/
---
## RasterImageMarker.FeatureBasedConfiguration property

Un rappel utilisé pour configurer ce symboleur avant le rendu d'une entité.

```csharp
public Action<Feature, RasterImageMarker> FeatureBasedConfiguration { get; set; }
```

## Remarques

Ce rappel est invoqué avant le rendu de chaque entité. Il accepte une entité qui est sur le point d'être rendue et un clone de ce symboliseur. En modifiant les propriétés du clone, il est possible de mettre à jour le comportement du symboliseur en fonction des attributs de l'entité.

### Voir aussi

* class [Feature](../../../aspose.gis/feature/)
* class [RasterImageMarker](../)
* namespace [Aspose.Gis.Rendering.Symbolizers](../../rasterimagemarker/)
* assembly [Aspose.GIS](../../../)


