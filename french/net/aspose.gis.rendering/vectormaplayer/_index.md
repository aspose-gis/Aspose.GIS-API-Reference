---
title: "Classe VectorMapLayer"
second_title: "Référence de l'API Aspose.GIS pour .NET"
description: "Aspose.Gis.Rendering.VectorMapLayer class. Une couche à l'intérieur de Map qui représente des données de couche vectorielle"
type: docs
weight: 4450
url: /fr/net/aspose.gis.rendering/vectormaplayer/
---
## VectorMapLayer class

Une couche à l'intérieur de [`Map`](../map/) qui représente des données de couche vectorielle.

```csharp
public class VectorMapLayer : MapLayer
```

## Constructeurs

| Nom | Description |
| --- | --- |
| [VectorMapLayer](vectormaplayer/#constructor)(FeaturesSequence) | Crée une nouvelle instance avec le symboliseur par défaut. |
| [VectorMapLayer](vectormaplayer/#constructor_1)(FeaturesSequence, VectorSymbolizer) | Crée une nouvelle instance avec le symboliseur par défaut. |
| [VectorMapLayer](vectormaplayer/#constructor_6)(VectorLayer, bool) | Crée une nouvelle instance avec le symboliseur par défaut. |
| [VectorMapLayer](vectormaplayer/#constructor_5)(VectorLayer, VectorSymbolizer, bool) | Crée une nouvelle instance. |
| [VectorMapLayer](vectormaplayer/#constructor_2)(FeaturesSequence, VectorSymbolizer, Labeling, SpatialReferenceSystem) | Crée une nouvelle instance avec le symboliseur par défaut. |
| [VectorMapLayer](vectormaplayer/#constructor_4)(VectorLayer, VectorSymbolizer, Labeling, bool) | Crée une nouvelle instance. |
| [VectorMapLayer](vectormaplayer/#constructor_3)(VectorLayer, VectorSymbolizer, Labeling, SpatialReferenceSystem, bool) | Crée une nouvelle instance. |

## Propriétés

| Nom | Description |
| --- | --- |
| [FeaturesSequence](../../aspose.gis.rendering/vectormaplayer/featuressequence/) { get; } | La séquence d'entités représentée par ce `VectorMapLayer`. |
| [Labeling](../../aspose.gis.rendering/vectormaplayer/labeling/) { get; set; } | Spécifie les options de déformation de la couche de la carte. |
| [Opacity](../../aspose.gis.rendering/maplayer/opacity/) { get; set; } | Opacité de la couche. |
| [Symbolizer](../../aspose.gis.rendering/vectormaplayer/symbolizer/) { get; set; } | Symboliseur à utiliser pour rendre les entités de la couche. |

## Méthodes

| Nom | Description |
| --- | --- |
| override [Dispose](../../aspose.gis.rendering/vectormaplayer/dispose/)() | Libère les ressources. |
| [ImportSld](../../aspose.gis.rendering/vectormaplayer/importsld/#importsld)(AbstractPath, SldImportOptions) | Importe le style depuis le fichier Styled Layer Descriptor situé au chemin spécifié. |
| [ImportSld](../../aspose.gis.rendering/vectormaplayer/importsld/#importsld_1)(string, SldImportOptions) | Importe le style depuis le fichier Styled Layer Descriptor situé au chemin spécifié. |
| [ImportSldFromString](../../aspose.gis.rendering/vectormaplayer/importsldfromstring/)(string, SldImportOptions) | Importe le style depuis la chaîne Styled Layer Descriptor spécifiée. |

### Voir aussi

* class [MapLayer](../maplayer/)
* namespace [Aspose.Gis.Rendering](../../aspose.gis.rendering/)
* assembly [Aspose.GIS](../../)


