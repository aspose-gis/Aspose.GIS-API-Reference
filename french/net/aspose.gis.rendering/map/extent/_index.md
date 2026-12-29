---
title: "Map.Extent"
second_title: "Référence de l'API Aspose.GIS pour .NET"
description: "Propriété Map. Spécifie les limites de la carte à rendre. Si elle est définie sur null, l'étendue est calculée pendant le rendu pour inclure toutes les géométries dans toutes les couches"
type: docs
weight: 40
url: /fr/net/aspose.gis.rendering/map/extent/
---
## Map.Extent property

Spécifie les limites de la carte à rendre. Si réglé sur `null`, l'étendue est calculée pendant le rendu pour inclure toutes les géométries dans toutes les couches.

```csharp
public Extent Extent { get; set; }
```

### Exceptions

| exception | condition |
| --- | --- |
| ArgumentException | [`IsValid`](../../../aspose.gis/extent/isvalid/) est `false`.[`Width`](../../../aspose.gis/extent/width/) est inférieur ou égal à zéro.[`Height`](../../../aspose.gis/extent/height/) est inférieur ou égal à zéro.[`SpatialReferenceSystem`](../../../aspose.gis/extent/spatialreferencesystem/) est `null`. |

## Remarques

Si le système de référence spatiale de l'étendue n'est pas égal au système de référence spatiale de la carte, l'étendue est transformée vers le système de référence spatiale cible pendant le rendu.

### Voir aussi

* class [Extent](../../../aspose.gis/extent/)
* class [Map](../)
* namespace [Aspose.Gis.Rendering](../../map/)
* assembly [Aspose.GIS](../../../)


