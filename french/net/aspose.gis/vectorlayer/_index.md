---
title: "Classe VectorLayer"
second_title: "Référence de l'API Aspose.GIS pour .NET"
description: "Classe Aspose.Gis.VectorLayer. Représente une couche vectorielle. Une couche vectorielle est une collection d'éléments géographiques stockés dans un fichier"
type: docs
weight: 5050
url: /fr/net/aspose.gis/vectorlayer/
---
## VectorLayer class

Représente une couche vectorielle. Une couche vectorielle est une collection d'entités géographiques, stockées dans un fichier.

```csharp
public abstract class VectorLayer : FeaturesSequence, IDisposable
```

## Propriétés

| Nom | Description |
| --- | --- |
| override [Attributes](../../aspose.gis/vectorlayer/attributes/) { get; } | Obtient la collection d'attributs personnalisés pour les entités de ce `VectorLayer`. |
| virtual [Count](../../aspose.gis/vectorlayer/count/) { get; } | Obtient le nombre d'entités dans cette couche. |
| abstract [Driver](../../aspose.gis/vectorlayer/driver/) { get; } | Obtient le [`Driver`](./driver/) qui a instancié cette couche. |
| abstract [GeometryType](../../aspose.gis/vectorlayer/geometrytype/) { get; } | Obtient le type de la géométrie pour la couche. |
| virtual [Item](../../aspose.gis/vectorlayer/item/) { get; } | Obtient le [`Feature`](../feature/) à l'index spécifié. |
| abstract [SpatialReferenceSystem](../../aspose.gis/featuressequence/spatialreferencesystem/) { get; } | Obtient le système de référence spatiale de cette séquence d'entités. |

## Méthodes

| Nom | Description |
| --- | --- |
| static [Create](../../aspose.gis/vectorlayer/create/#create)(AbstractPath, FileDriver) | Crée la couche et l'ouvre pour ajouter de nouvelles entités. |
| static [Create](../../aspose.gis/vectorlayer/create/#create_4)(string, FileDriver) | Crée la couche et l'ouvre pour ajouter de nouvelles entités. |
| static [Create](../../aspose.gis/vectorlayer/create/#create_1)(AbstractPath, FileDriver, DriverOptions) | Crée la couche et l'ouvre pour ajouter de nouvelles entités. |
| static [Create](../../aspose.gis/vectorlayer/create/#create_3)(AbstractPath, FileDriver, SpatialReferenceSystem) | Crée la couche et l'ouvre en mode ajout. |
| static [Create](../../aspose.gis/vectorlayer/create/#create_5)(string, FileDriver, DriverOptions) | Crée la couche et l'ouvre pour ajouter de nouvelles entités. |
| static [Create](../../aspose.gis/vectorlayer/create/#create_7)(string, FileDriver, SpatialReferenceSystem) | Crée la couche et l'ouvre en mode ajout. |
| static [Create](../../aspose.gis/vectorlayer/create/#create_2)(AbstractPath, FileDriver, DriverOptions, SpatialReferenceSystem) | Crée la couche et l'ouvre en mode ajout. |
| static [Create](../../aspose.gis/vectorlayer/create/#create_6)(string, FileDriver, DriverOptions, SpatialReferenceSystem) | Crée la couche et l'ouvre en mode ajout. |
| static [Open](../../aspose.gis/vectorlayer/open/#open)(AbstractPath, FileDriver) | Ouvre la couche en lecture. |
| static [Open](../../aspose.gis/vectorlayer/open/#open_2)(string, FileDriver) | Ouvre la couche en lecture. |
| static [Open](../../aspose.gis/vectorlayer/open/#open_1)(AbstractPath, FileDriver, DriverOptions) | Ouvre la couche en lecture. |
| static [Open](../../aspose.gis/vectorlayer/open/#open_3)(string, FileDriver, DriverOptions) | Ouvre la couche en lecture. |
| virtual [Add](../../aspose.gis/vectorlayer/add/#add)(Feature) | Ajoute une nouvelle entité à la couche, si le [`Driver`](./driver/) du `VectorLayer` le prend en charge. |
| virtual [Add](../../aspose.gis/vectorlayer/add/#add_1)(Feature, IFeatureStyle) | Ajoute une nouvelle entité avec le style spécifié à la couche, si le [`Driver`](./driver/) du `VectorLayer` le prend en charge. |
| [AsInMemory](../../aspose.gis/vectorlayer/asinmemory/)() | Crée une couche clone au format InMemory. |
| [ConstructFeature](../../aspose.gis/vectorlayer/constructfeature/)() | Crée (mais n'ajoute pas à la couche) une nouvelle entité avec des attributs correspondant à la collection d'attributs de cette couche. Une fois les données de l'entité définies, utilisez [`Add`](./add/) pour ajouter l'entité à la couche. |
| [CopyAttributes](../../aspose.gis/vectorlayer/copyattributes/#copyattributes)(FeaturesSequence) | Copie les attributs d'un autre `VectorLayer` vers celui-ci. |
| [CopyAttributes](../../aspose.gis/vectorlayer/copyattributes/#copyattributes_1)(FeaturesSequence, IAttributesConverter) | Copie les attributs d'un autre `VectorLayer` vers celui-ci. |
| [Dispose](../../aspose.gis/vectorlayer/dispose/)() | Libère les ressources utilisées par le `VectorLayer`. |
| override [Equals](../../aspose.gis/vectorlayer/equals/)(object) | Détermine si l'objet spécifié est égal à l'objet actuel. |
| virtual [FindIndex](../../aspose.gis/vectorlayer/findindex/)(Func&lt;Feature, bool&gt;) | Recherche d'un index de [`Feature`](../feature/) selon la condition. |
| abstract [GetEnumerator](../../aspose.gis/featuressequence/getenumerator/)() | Renvoie un énumérateur qui parcourt la collection. |
| virtual [GetExtent](../../aspose.gis/featuressequence/getextent/)() | Obtient l'étendue spatiale de cette couche. |
| [Join](../../aspose.gis/vectorlayer/join/)(VectorLayer, JoinOptions) | Joint une couche à la couche actuelle. |
| [JoinByGeometry](../../aspose.gis/vectorlayer/joinbygeometry/)(VectorLayer, JoinByGeometryOptions) | Joint une couche à la couche actuelle par géométrie. |
| [NearestTo](../../aspose.gis/vectorlayer/nearestto/#nearestto)(IPoint) | Obtient le feature le plus proche du point fourni. |
| [NearestTo](../../aspose.gis/vectorlayer/nearestto/#nearestto_1)(double, double) | Obtient le feature le plus proche de la coordonnée fournie. |
| virtual [RemoveAt](../../aspose.gis/vectorlayer/removeat/)(int) | Supprime le [`Feature`](../feature/) à l'index spécifié. |
| virtual [ReplaceAt](../../aspose.gis/vectorlayer/replaceat/)(int, Feature) | Remplace le [`Feature`](../feature/) à l'index spécifié. |
| [SaveTo](../../aspose.gis/featuressequence/saveto/)(AbstractPath, FileDriver) | Enregistre la séquence de features dans la couche. |
| [SaveTo](../../aspose.gis/featuressequence/saveto/)(string, FileDriver) | Enregistre la séquence de features dans la couche. |
| [SaveTo](../../aspose.gis/featuressequence/saveto/)(AbstractPath, FileDriver, SavingOptions) | Enregistre la séquence de features dans la couche. |
| [SaveTo](../../aspose.gis/featuressequence/saveto/)(string, FileDriver, SavingOptions) | Enregistre la séquence de features dans la couche. |
| [SplitTo](../../aspose.gis/featuressequence/splitto/)() | Divise les features par type de géométrie. |
| virtual [UseAttributesIndex](../../aspose.gis/vectorlayer/useattributesindex/#useattributesindex)(AbstractPath, string, bool) | Charge l'index d'attributs pour accélérer le filtrage par valeur d'attributs dans les méthodes de filtre comme [`WhereGreater`](../featuressequence/wheregreater/). Si l'index n'existe pas, il le crée d'abord. Utilisez *forceRebuild* pour forcer la recréation de l'index. |
| [UseAttributesIndex](../../aspose.gis/vectorlayer/useattributesindex/#useattributesindex_1)(string, string, bool) | Charge l'index d'attributs pour accélérer le filtrage par valeur d'attributs dans les méthodes de filtre comme [`WhereGreater`](../featuressequence/wheregreater/). Si l'index n'existe pas, il le crée d'abord. Utilisez *forceRebuild* pour forcer la recréation de l'index. |
| virtual [UseSpatialIndex](../../aspose.gis/vectorlayer/usespatialindex/#usespatialindex)(AbstractPath, bool) | Charge l'index spatial pour accélérer le filtrage par valeur d'attributs dans les méthodes de filtre comme [`WhereIntersects`](../featuressequence/whereintersects/) et [`NearestTo`](./nearestto/). Si l'index n'existe pas, il le crée d'abord. Utilisez *forceRebuild* pour forcer la recréation de l'index. |
| [UseSpatialIndex](../../aspose.gis/vectorlayer/usespatialindex/#usespatialindex_1)(string, bool) | Charge l'index spatial pour accélérer le filtrage par valeur d'attributs dans les méthodes de filtre comme [`WhereIntersects`](../featuressequence/whereintersects/) et [`NearestTo`](./nearestto/). Si l'index n'existe pas, il le crée d'abord. Utilisez *forceRebuild* pour forcer la recréation de l'index. |
| virtual [WhereEqual&lt;T&gt;](../../aspose.gis/featuressequence/whereequal/)(string, T) | Sélectionne les features dont la valeur d'attribut est égale à la valeur fournie. |
| virtual [WhereGreater&lt;T&gt;](../../aspose.gis/featuressequence/wheregreater/)(string, T) | Sélectionne les features dont la valeur d'attribut est supérieure à la valeur fournie. |
| virtual [WhereGreaterOrEqual&lt;T&gt;](../../aspose.gis/featuressequence/wheregreaterorequal/)(string, T) | Sélectionne les features dont la valeur d'attribut est supérieure ou égale à la valeur fournie. |
| virtual [WhereIntersects](../../aspose.gis/featuressequence/whereintersects/)(Extent) | Filtre les features en fonction de l'étendue. |
| [WhereIntersects](../../aspose.gis/featuressequence/whereintersects/)(FeaturesSequence) | Filtre les features en fonction de l'union de toutes les géométries dans une autre séquence de features. |
| virtual [WhereIntersects](../../aspose.gis/featuressequence/whereintersects/)(IGeometry) | Filtre les features en fonction de la géométrie fournie. |
| virtual [WhereLinq](../../aspose.gis/featuressequence/wherelinq/)(Func&lt;Feature, bool&gt;) | Combinaison des critères de sélection en une seule requête à l'aide de linq. |
| virtual [WhereNotEqual&lt;T&gt;](../../aspose.gis/featuressequence/wherenotequal/)(string, T) | Sélectionne les features dont la valeur d'attribut n'est pas égale à la valeur fournie. |
| virtual [WhereNotNull](../../aspose.gis/featuressequence/wherenotnull/)(string) | Sélectionne les features dont l'attribut n'est pas nul. |
| virtual [WhereNull](../../aspose.gis/featuressequence/wherenull/)(string) | Sélectionne les features dont l'attribut est nul. |
| virtual [WhereSet](../../aspose.gis/featuressequence/whereset/)(string) | Sélectionne les features dont l'attribut est défini. |
| virtual [WhereSmaller&lt;T&gt;](../../aspose.gis/featuressequence/wheresmaller/)(string, T) | Sélectionne les features dont la valeur d'attribut est inférieure à la valeur fournie. |
| virtual [WhereSmallerOrEqual&lt;T&gt;](../../aspose.gis/featuressequence/wheresmallerorequal/)(string, T) | Sélectionne les features dont la valeur d'attribut est inférieure ou égale à la valeur fournie. |
| virtual [WhereUnset](../../aspose.gis/featuressequence/whereunset/)(string) | Sélectionne les features où l'attribut spécifié n'est pas défini. |
| static [Convert](../../aspose.gis/vectorlayer/convert/#convert)(AbstractPath, FileDriver, AbstractPath, FileDriver) | Convertit une couche en un format différent. |
| static [Convert](../../aspose.gis/vectorlayer/convert/#convert_2)(string, FileDriver, string, FileDriver) | Convertit une couche en un format différent. |
| static [Convert](../../aspose.gis/vectorlayer/convert/#convert_1)(AbstractPath, FileDriver, AbstractPath, FileDriver, ConversionOptions) | Convertit une couche en un format différent. |
| static [Convert](../../aspose.gis/vectorlayer/convert/#convert_3)(string, FileDriver, string, FileDriver, ConversionOptions) | Convertit une couche en un format différent. |

### Voir aussi

* class [FeaturesSequence](../featuressequence/)
* namespace [Aspose.Gis](../../aspose.gis/)
* assembly [Aspose.GIS](../../)


