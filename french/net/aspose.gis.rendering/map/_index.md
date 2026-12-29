---
title: "Classe Map"
second_title: "Référence de l'API Aspose.GIS pour .NET"
description: "Classe Aspose.Gis.Rendering.Map. Map est une collection de couches qui peuvent être rendues les unes sur les autres via Renderer"
type: docs
weight: 4170
url: /fr/net/aspose.gis.rendering/map/
---
## Map class

Map est une collection de couches qui peuvent être rendues les unes sur les autres via [`Renderer`](../renderer/).

```csharp
public class Map : IDisposable, IReadOnlyList<MapLayer>
```

## Constructeurs

| Nom | Description |
| --- | --- |
| [Map](map/#constructor)() | Crée une nouvelle instance de la classe `Map`. |
| [Map](map/#constructor_1)(Measurement, Measurement) | Crée une nouvelle instance de la classe `Map`. |

## Propriétés

| Nom | Description |
| --- | --- |
| [BackgroundColor](../../aspose.gis.rendering/map/backgroundcolor/) { get; set; } | Couleur d'arrière-plan de la carte. Par défaut Transparent. |
| [Count](../../aspose.gis.rendering/map/count/) { get; } | Obtient le nombre de couches dans la carte. |
| [Extent](../../aspose.gis.rendering/map/extent/) { get; set; } | Spécifie les limites de la carte à rendre. Si réglé sur `null`, l'étendue est calculée pendant le rendu pour inclure toutes les géométries dans toutes les couches. |
| [Height](../../aspose.gis.rendering/map/height/) { get; set; } | Hauteur visuelle de la carte. |
| [Item](../../aspose.gis.rendering/map/item/) { get; } | Obtient la couche à l'index spécifié. |
| [Padding](../../aspose.gis.rendering/map/padding/) { get; set; } | Spécifie le remplissage à ajouter à l'étendue. |
| [Resolution](../../aspose.gis.rendering/map/resolution/) { get; set; } | Résolution à utiliser pour rendre cette carte et pour convertir entre [`Measurement`](../measurement/). Par défaut 96. |
| [SpatialReferenceSystem](../../aspose.gis.rendering/map/spatialreferencesystem/) { get; set; } | `[`SpatialReferenceSystem`](./spatialreferencesystem/) de la carte.` |
| [Width](../../aspose.gis.rendering/map/width/) { get; set; } | Largeur visuelle de la carte. |

## Méthodes

| Nom | Description |
| --- | --- |
| [Add](../../aspose.gis.rendering/map/add/#add)(FeaturesSequence) | Crée et ajoute un [`VectorMapLayer`](../vectormaplayer/) à la carte. Les couches sont rendues dans l'ordre d'ajout. |
| [Add](../../aspose.gis.rendering/map/add/#add_4)(MapLayer) | Ajoute une couche à la carte. Les couches sont rendues dans l'ordre d'ajout. |
| [Add](../../aspose.gis.rendering/map/add/#add_1)(FeaturesSequence, VectorSymbolizer) | Crée et ajoute un [`VectorMapLayer`](../vectormaplayer/) à la carte. Les couches sont rendues dans l'ordre d'ajout. |
| [Add](../../aspose.gis.rendering/map/add/#add_8)(VectorLayer, bool) | Crée un [`VectorMapLayer`](../vectormaplayer/) avec le symboliseur par défaut et l'ajoute à la carte. Les couches sont rendues dans l'ordre d'ajout. |
| [Add](../../aspose.gis.rendering/map/add/#add_2)(FeaturesSequence, VectorSymbolizer, Labeling) | Crée et ajoute un [`VectorMapLayer`](../vectormaplayer/) à la carte. Les couches sont rendues dans l'ordre d'ajout. |
| [Add](../../aspose.gis.rendering/map/add/#add_3)(RasterLayer, RasterColorizer, bool) | Crée un [`RasterMapLayer`](../rastermaplayer/) avec le coloriseur par défaut et l'ajoute à la carte. |
| [Add](../../aspose.gis.rendering/map/add/#add_7)(VectorLayer, VectorSymbolizer, bool) | Crée et ajoute un [`VectorMapLayer`](../vectormaplayer/) à la carte. Les couches sont rendues dans l'ordre d'ajout. |
| [Add](../../aspose.gis.rendering/map/add/#add_6)(VectorLayer, VectorSymbolizer, Labeling, bool) | Crée et ajoute un [`VectorMapLayer`](../vectormaplayer/) à la carte. Les couches sont rendues dans l'ordre d'ajout. |
| [Add](../../aspose.gis.rendering/map/add/#add_5)(VectorLayer, VectorSymbolizer, Labeling, SpatialReferenceSystem, bool) | Crée et ajoute un [`VectorMapLayer`](../vectormaplayer/) à la carte. Les couches sont rendues dans l'ordre d'ajout. |
| [Dispose](../../aspose.gis.rendering/map/dispose/)() | Libère les ressources. |
| [GetEnumerator](../../aspose.gis.rendering/map/getenumerator/)() | Renvoie un énumérateur qui parcourt les couches de la carte. |
| [Render](../../aspose.gis.rendering/map/render/#render)(AbstractPath, Renderer) | Rend la carte dans un fichier. |
| [Render](../../aspose.gis.rendering/map/render/#render_1)(string, Renderer) | Rend la carte dans un fichier. |

### Voir aussi

* class [MapLayer](../maplayer/)
* namespace [Aspose.Gis.Rendering](../../aspose.gis.rendering/)
* assembly [Aspose.GIS](../../)


