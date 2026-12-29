---
title: "Classe SimpleLabeling"
second_title: "Référence de l'API Aspose.GIS pour .NET"
description: "Classe Aspose.Gis.Rendering.Labelings.SimpleLabeling. Un étiquetage simple place une étiquette sur chaque entité"
type: docs
weight: 4150
url: /fr/net/aspose.gis.rendering.labelings/simplelabeling/
---
## SimpleLabeling class

Un libellé simple place un libellé sur chaque entité.

```csharp
public class SimpleLabeling : Labeling
```

## Constructeurs

| Nom | Description |
| --- | --- |
| [SimpleLabeling](simplelabeling/#constructor)() | Initialise une nouvelle instance de la classe `SimpleLabeling`. |
| [SimpleLabeling](simplelabeling/#constructor_1)(SimpleLabeling) | Initialise une nouvelle instance de la classe `SimpleLabeling`. |
| [SimpleLabeling](simplelabeling/#constructor_2)(string) | Initialise une nouvelle instance de la classe `SimpleLabeling`. |

## Propriétés

| Nom | Description |
| --- | --- |
| [FeatureBasedConfiguration](../../aspose.gis.rendering.labelings/simplelabeling/featurebasedconfiguration/) { get; set; } | Un rappel utilisé pour configurer cet étiquetage avant le traitement d'une entité. |
| [FontColor](../../aspose.gis.rendering.labelings/simplelabeling/fontcolor/) { get; set; } | Détermine la couleur du texte. |
| [FontFamily](../../aspose.gis.rendering.labelings/simplelabeling/fontfamily/) { get; set; } | Famille de police à utiliser pour rendre le texte. La valeur par défaut dépend du système. |
| [FontSize](../../aspose.gis.rendering.labelings/simplelabeling/fontsize/) { get; set; } | Taille du texte. |
| [FontStyle](../../aspose.gis.rendering.labelings/simplelabeling/fontstyle/) { get; set; } | Style à appliquer au texte. |
| [GeometryExpression](../../aspose.gis.rendering.labelings/simplelabeling/geometryexpression/) { get; set; } | Fournit un moyen de remplacer la géométrie de l'entité par une version modifiée pour l'étiquetage. Ce rappel est invoqué en premier après [`FeatureBasedConfiguration`](./featurebasedconfiguration/). La valeur par défaut est `null` (utiliser la géométrie de l'entité telle quelle). |
| [HaloColor](../../aspose.gis.rendering.labelings/simplelabeling/halocolor/) { get; set; } | Couleur de l'auréole (trait) autour du texte. |
| [HaloSize](../../aspose.gis.rendering.labelings/simplelabeling/halosize/) { get; set; } | Taille de l'auréole (trait) autour du texte. |
| [LabelAttribute](../../aspose.gis.rendering.labelings/simplelabeling/labelattribute/) { get; set; } | Nom de l'attribut à utiliser comme source d'étiquettes. Ignoré si [`LabelExpression`](./labelexpression/) est définie. Soit [`LabelAttribute`](./labelattribute/), soit [`LabelExpression`](./labelexpression/) doit être définie avant le rendu ; une InvalidOperationException est levée sinon. |
| [LabelExpression](../../aspose.gis.rendering.labelings/simplelabeling/labelexpression/) { get; set; } | Fournit un moyen de personnaliser et formater le texte de l'étiquette. Si défini, remplace [`LabelAttribute`](./labelattribute/). Soit [`LabelAttribute`](./labelattribute/), soit [`LabelExpression`](./labelexpression/) doit être définie avant le rendu ; une InvalidOperationException est levée sinon. |
| [MultipartMode](../../aspose.gis.rendering.labelings/simplelabeling/multipartmode/) { get; set; } | Spécifie le comportement de rendu pour les géométries multiparties. La valeur par défaut est All. |
| [Placement](../../aspose.gis.rendering.labelings/simplelabeling/placement/) { get; set; } | Le placement des étiquettes spécifie comment les étiquettes sont positionnées par rapport aux géométries des entités. |
| [Priority](../../aspose.gis.rendering.labelings/simplelabeling/priority/) { get; set; } | Indique la priorité de cette étiquette en cas de chevauchement avec une autre étiquette. L'étiquette avec une priorité plus basse n'est pas rendue. La valeur par défaut est 1000. |

## Méthodes

| Nom | Description |
| --- | --- |
| [Clone](../../aspose.gis.rendering.labelings/simplelabeling/clone/)() | Clone cette instance. |

### Voir aussi

* class [Labeling](../labeling/)
* namespace [Aspose.Gis.Rendering.Labelings](../../aspose.gis.rendering.labelings/)
* assembly [Aspose.GIS](../../)


