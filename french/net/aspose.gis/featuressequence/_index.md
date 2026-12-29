---
title: "Classe FeaturesSequence"
second_title: "Référence de l'API Aspose.GIS pour .NET"
description: "Classe Aspose.Gis.FeaturesSequence. FeaturesSequence représente un ensemble de features vectoriels"
type: docs
weight: 1660
url: /fr/net/aspose.gis/featuressequence/
---
## FeaturesSequence class

`FeaturesSequence` représente un ensemble de caractéristiques vectorielles.

```csharp
public abstract class FeaturesSequence : IEnumerable<Feature>
```

## Propriétés

| Nom | Description |
| --- | --- |
| abstract [Attributes](../../aspose.gis/featuressequence/attributes/) { get; } | Obtient la collection d'attributs personnalisés pour les caractéristiques de ce [`VectorLayer`](../vectorlayer/). |
| abstract [SpatialReferenceSystem](../../aspose.gis/featuressequence/spatialreferencesystem/) { get; } | Obtient le système de référence spatiale de cette séquence d'entités. |

## Méthodes

| Nom | Description |
| --- | --- |
| abstract [GetEnumerator](../../aspose.gis/featuressequence/getenumerator/)() | Renvoie un énumérateur qui parcourt la collection. |
| virtual [GetExtent](../../aspose.gis/featuressequence/getextent/)() | Obtient l'étendue spatiale de cette couche. |
| [SaveTo](../../aspose.gis/featuressequence/saveto/#saveto)(AbstractPath, FileDriver) | Enregistre la séquence de features dans la couche. |
| [SaveTo](../../aspose.gis/featuressequence/saveto/#saveto_2)(string, FileDriver) | Enregistre la séquence de features dans la couche. |
| [SaveTo](../../aspose.gis/featuressequence/saveto/#saveto_1)(AbstractPath, FileDriver, SavingOptions) | Enregistre la séquence de features dans la couche. |
| [SaveTo](../../aspose.gis/featuressequence/saveto/#saveto_3)(string, FileDriver, SavingOptions) | Enregistre la séquence de features dans la couche. |
| [SplitTo](../../aspose.gis/featuressequence/splitto/)() | Divise les features par type de géométrie. |
| virtual [WhereEqual&lt;T&gt;](../../aspose.gis/featuressequence/whereequal/)(string, T) | Sélectionne les features dont la valeur d'attribut est égale à la valeur fournie. |
| virtual [WhereGreater&lt;T&gt;](../../aspose.gis/featuressequence/wheregreater/)(string, T) | Sélectionne les features dont la valeur d'attribut est supérieure à la valeur fournie. |
| virtual [WhereGreaterOrEqual&lt;T&gt;](../../aspose.gis/featuressequence/wheregreaterorequal/)(string, T) | Sélectionne les features dont la valeur d'attribut est supérieure ou égale à la valeur fournie. |
| virtual [WhereIntersects](../../aspose.gis/featuressequence/whereintersects/#whereintersects)(Extent) | Filtre les features en fonction de l'étendue. |
| [WhereIntersects](../../aspose.gis/featuressequence/whereintersects/#whereintersects_1)(FeaturesSequence) | Filtre les features en fonction de l'union de toutes les géométries dans une autre séquence de features. |
| virtual [WhereIntersects](../../aspose.gis/featuressequence/whereintersects/#whereintersects_2)(IGeometry) | Filtre les features en fonction de la géométrie fournie. |
| virtual [WhereLinq](../../aspose.gis/featuressequence/wherelinq/)(Func&lt;Feature, bool&gt;) | Combinaison des critères de sélection en une seule requête à l'aide de linq. |
| virtual [WhereNotEqual&lt;T&gt;](../../aspose.gis/featuressequence/wherenotequal/)(string, T) | Sélectionne les features dont la valeur d'attribut n'est pas égale à la valeur fournie. |
| virtual [WhereNotNull](../../aspose.gis/featuressequence/wherenotnull/)(string) | Sélectionne les features dont l'attribut n'est pas nul. |
| virtual [WhereNull](../../aspose.gis/featuressequence/wherenull/)(string) | Sélectionne les features dont l'attribut est nul. |
| virtual [WhereSet](../../aspose.gis/featuressequence/whereset/)(string) | Sélectionne les features dont l'attribut est défini. |
| virtual [WhereSmaller&lt;T&gt;](../../aspose.gis/featuressequence/wheresmaller/)(string, T) | Sélectionne les features dont la valeur d'attribut est inférieure à la valeur fournie. |
| virtual [WhereSmallerOrEqual&lt;T&gt;](../../aspose.gis/featuressequence/wheresmallerorequal/)(string, T) | Sélectionne les features dont la valeur d'attribut est inférieure ou égale à la valeur fournie. |
| virtual [WhereUnset](../../aspose.gis/featuressequence/whereunset/)(string) | Sélectionne les features où l'attribut spécifié n'est pas défini. |

### Voir aussi

* class [Feature](../feature/)
* namespace [Aspose.Gis](../../aspose.gis/)
* assembly [Aspose.GIS](../../)


