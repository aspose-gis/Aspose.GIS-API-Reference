---
title: "SimpleLabeling.GeometryExpression"
second_title: "Référence de l'API Aspose.GIS pour .NET"
description: "Propriété SimpleLabeling. Fournit un moyen de remplacer la géométrie de l'entité par une version modifiée pour l'étiquetage. Ce rappel est invoqué en premier après FeatureBasedConfiguration. La valeur par défaut est null, utilise la géométrie de l'entité telle quelle."
type: docs
weight: 70
url: /fr/net/aspose.gis.rendering.labelings/simplelabeling/geometryexpression/
---
## SimpleLabeling.GeometryExpression property

Fournit un moyen de remplacer la géométrie de l'entité par une version modifiée pour l'étiquetage. Ce rappel est invoqué en premier après [`FeatureBasedConfiguration`](../featurebasedconfiguration/). La valeur par défaut est `null` (utiliser la géométrie de l'entité telle quelle).

```csharp
public Func<Feature, IGeometry> GeometryExpression { get; set; }
```

### Voir aussi

* class [Feature](../../../aspose.gis/feature/)
* interface [IGeometry](../../../aspose.gis.geometries/igeometry/)
* class [SimpleLabeling](../)
* namespace [Aspose.Gis.Rendering.Labelings](../../simplelabeling/)
* assembly [Aspose.GIS](../../../)


