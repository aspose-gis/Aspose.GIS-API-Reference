---
title: "Geometry.AsImage"
second_title: "Référence de l'API Aspose.GIS pour .NET"
description: "Méthode Geometry. Exporte cette géométrie vers une représentation d’image"
type: docs
weight: 120
url: /fr/net/aspose.gis.geometries/geometry/asimage/
---
## AsImage(AbstractPath, Measurement, Measurement, Renderer, VectorSymbolizer) {#asimage_1}

Exporte cette géométrie vers une représentation d'image.

```csharp
public void AsImage(AbstractPath outputPath, Measurement width, Measurement height, 
    Renderer renderer, VectorSymbolizer symbolizer = null)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| outputPath | AbstractPath | Chemin vers l’image de sortie. |
| width | Measurement | Largeur de la carte. |
| height | Measurement | Hauteur de la carte. |
| renderer | Renderer | Renderer à utiliser. |
| symbolizer | VectorSymbolizer | Un symbolizer à utiliser pour le rendu. Si `null`, le symbolizer par défaut est utilisé. |

### Exceptions

| exception | condition |
| --- | --- |
| ArgumentNullException | Tout argument `null`. |
| IOException | Une erreur d’E/S s’est produite. |
| [GisException](../../../aspose.gis/gisexception/) | Une erreur lors du traitement ou de la lecture des données SIG. |
| ArgumentException | L’unité de la largeur ou de la hauteur est !:Unit.MapUnits. |
| ArgumentOutOfRangeException | La largeur ou la hauteur est négative ou nulle. |

### Voir aussi

* class [AbstractPath](../../../aspose.gis/abstractpath/)
* struct [Measurement](../../../aspose.gis.rendering/measurement/)
* class [Renderer](../../../aspose.gis.rendering/renderer/)
* class [VectorSymbolizer](../../../aspose.gis.rendering.symbolizers/vectorsymbolizer/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)

---

## AsImage(string, Measurement, Measurement, Renderer, VectorSymbolizer) {#asimage_2}

Exporte cette géométrie vers une représentation d'image.

```csharp
public void AsImage(string outputPath, Measurement width, Measurement height, Renderer renderer, 
    VectorSymbolizer symbolizer = null)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| outputPath | String | Chemin vers l’image de sortie. |
| width | Measurement | Largeur de la carte. |
| height | Measurement | Hauteur de la carte. |
| renderer | Renderer | Renderer à utiliser. |
| symbolizer | VectorSymbolizer | Un symbolizer à utiliser pour le rendu. Si `null`, le symbolizer par défaut est utilisé. |

### Exceptions

| exception | condition |
| --- | --- |
| ArgumentNullException | Tout argument `null`. |
| IOException | Une erreur d’E/S s’est produite. |
| [GisException](../../../aspose.gis/gisexception/) | Une erreur lors du traitement ou de la lecture des données SIG. |
| ArgumentException | L’unité de la largeur ou de la hauteur est !:Unit.MapUnits. |
| ArgumentOutOfRangeException | La largeur ou la hauteur est négative ou nulle. |

### Voir aussi

* struct [Measurement](../../../aspose.gis.rendering/measurement/)
* class [Renderer](../../../aspose.gis.rendering/renderer/)
* class [VectorSymbolizer](../../../aspose.gis.rendering.symbolizers/vectorsymbolizer/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)

---

## AsImage(Measurement, Measurement, Renderer, VectorSymbolizer) {#asimage}

Exporte cette géométrie vers une représentation d'image.

```csharp
public Stream AsImage(Measurement width, Measurement height, Renderer renderer, 
    VectorSymbolizer symbolizer = null)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| width | Measurement | Largeur de la carte. |
| height | Measurement | Hauteur de la carte. |
| renderer | Renderer | Renderer à utiliser. |
| symbolizer | VectorSymbolizer | Un symbolizer à utiliser pour le rendu. Si `null`, le symbolizer par défaut est utilisé. |

### Valeur de retour

L’image en tant que flux

### Exceptions

| exception | condition |
| --- | --- |
| ArgumentNullException | Tout argument `null`. |
| IOException | Une erreur d’E/S s’est produite. |
| [GisException](../../../aspose.gis/gisexception/) | Une erreur lors du traitement ou de la lecture des données SIG. |
| ArgumentException | L’unité de la largeur ou de la hauteur est !:Unit.MapUnits. |
| ArgumentOutOfRangeException | La largeur ou la hauteur est négative ou nulle. |

### Voir aussi

* struct [Measurement](../../../aspose.gis.rendering/measurement/)
* class [Renderer](../../../aspose.gis.rendering/renderer/)
* class [VectorSymbolizer](../../../aspose.gis.rendering.symbolizers/vectorsymbolizer/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)


