---
title: "Classe LayeredSymbolizer"
second_title: "Référence de l'API Aspose.GIS pour .NET"
description: "Classe Aspose.Gis.Rendering.Symbolizers.LayeredSymbolizer. Un symboliseur qui rend plusieurs autres symboliseurs"
type: docs
weight: 4280
url: /fr/net/aspose.gis.rendering.symbolizers/layeredsymbolizer/
---
## LayeredSymbolizer class

Un symboliseur qui rend plusieurs autres symboliseurs.

```csharp
public class LayeredSymbolizer : VectorSymbolizer, IReadOnlyList<VectorSymbolizer>
```

## Constructeurs

| Nom | Description |
| --- | --- |
| [LayeredSymbolizer](layeredsymbolizer/#constructor)() | Crée une nouvelle instance. |
| [LayeredSymbolizer](layeredsymbolizer/#constructor_1)(RenderingOrder) | Crée une nouvelle instance. |

## Propriétés

| Nom | Description |
| --- | --- |
| [Count](../../aspose.gis.rendering.symbolizers/layeredsymbolizer/count/) { get; } | Obtient le nombre de symboliseurs. |
| [Item](../../aspose.gis.rendering.symbolizers/layeredsymbolizer/item/) { get; } | Obtient le symboliseur à l'index spécifié. |
| [RenderingOrder](../../aspose.gis.rendering.symbolizers/layeredsymbolizer/renderingorder/) { get; set; } | Détermine l'ordre de rendu. ByFeatures - rend tous les symboliseurs pour le feature, puis passe au feature suivant. ByLayers - rend tous les features avec le symboliseur, puis passe au symboliseur suivant. |

## Méthodes

| Nom | Description |
| --- | --- |
| [Add](../../aspose.gis.rendering.symbolizers/layeredsymbolizer/add/)(VectorSymbolizer) | Ajoute le symboliseur spécifié. |
| [GetEnumerator](../../aspose.gis.rendering.symbolizers/layeredsymbolizer/getenumerator/)() | Renvoie un énumérateur qui parcourt la collection. |

### Voir aussi

* class [VectorSymbolizer](../vectorsymbolizer/)
* namespace [Aspose.Gis.Rendering.Symbolizers](../../aspose.gis.rendering.symbolizers/)
* assembly [Aspose.GIS](../../)


