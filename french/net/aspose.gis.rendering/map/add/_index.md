---
title: "Map.Add"
second_title: "Référence de l'API Aspose.GIS pour .NET"
description: "Méthode Map. Crée un VectorMapLayer avec le symboliseur par défaut et l'ajoute à la carte. Les calques sont rendus dans l'ordre d'ajout."
type: docs
weight: 110
url: /fr/net/aspose.gis.rendering/map/add/
---
## Add(VectorLayer, bool) {#add_8}

Crée un [`VectorMapLayer`](../../vectormaplayer/) avec le symboliseur par défaut et l'ajoute à la carte. Les calques sont rendus dans l'ordre d'ajout.

```csharp
public void Add(VectorLayer layer, bool keepOpen = false)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| layer | VectorLayer | Un calque vectoriel à représenter par [`VectorMapLayer`](../../vectormaplayer/). |
| keepOpen | Boolean | `true` pour laisser le calque vectoriel ouvert après la libération de l'objet [`Map`](../) ; `false` pour libérer le calque. |

### Exceptions

| exception | condition |
| --- | --- |
| ArgumentNullException | Le calque est `null`. |

### Voir aussi

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* class [Map](../)
* namespace [Aspose.Gis.Rendering](../../map/)
* assembly [Aspose.GIS](../../../)

---

## Add(VectorLayer, VectorSymbolizer, bool) {#add_7}

Crée et ajoute un [`VectorMapLayer`](../../vectormaplayer/) à la carte. Les calques sont rendus dans l'ordre d'ajout.

```csharp
public void Add(VectorLayer layer, VectorSymbolizer symbolizer, bool keepOpen = false)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| layer | VectorLayer | Un calque vectoriel à représenter par [`VectorMapLayer`](../../vectormaplayer/). |
| symbolizer | VectorSymbolizer | Un symbolizer à utiliser pour le rendu. Si `null`, le symbolizer par défaut est utilisé. |
| keepOpen | Boolean | `true` pour laisser le calque vectoriel ouvert après la libération de l'objet [`Map`](../) ; `false` pour libérer le calque. |

### Exceptions

| exception | condition |
| --- | --- |
| ArgumentNullException | Le calque est `null`. |

### Voir aussi

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* class [VectorSymbolizer](../../../aspose.gis.rendering.symbolizers/vectorsymbolizer/)
* class [Map](../)
* namespace [Aspose.Gis.Rendering](../../map/)
* assembly [Aspose.GIS](../../../)

---

## Add(VectorLayer, VectorSymbolizer, Labeling, bool) {#add_6}

Crée et ajoute un [`VectorMapLayer`](../../vectormaplayer/) à la carte. Les calques sont rendus dans l'ordre d'ajout.

```csharp
public void Add(VectorLayer layer, VectorSymbolizer symbolizer, Labeling labeling, 
    bool keepOpen = false)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| layer | VectorLayer | Un calque vectoriel à représenter par [`VectorMapLayer`](../../vectormaplayer/). |
| symbolizer | VectorSymbolizer | Un symbolizer à utiliser pour le rendu. Si `null`, le symbolizer par défaut est utilisé. |
| labeling | Labeling | Étiquetage à utiliser pour nommer les entités du calque. Si `null`, le [`NullLabeling`](../../../aspose.gis.rendering.labelings/nulllabeling/) par défaut sera utilisé. |
| keepOpen | Boolean | `true` pour laisser le calque ouvert après la libération de l'objet [`Map`](../) ; sinon, `false`. |

### Exceptions

| exception | condition |
| --- | --- |
| ArgumentNullException | Le calque est `null`. |

### Voir aussi

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* class [VectorSymbolizer](../../../aspose.gis.rendering.symbolizers/vectorsymbolizer/)
* class [Labeling](../../../aspose.gis.rendering.labelings/labeling/)
* class [Map](../)
* namespace [Aspose.Gis.Rendering](../../map/)
* assembly [Aspose.GIS](../../../)

---

## Add(VectorLayer, VectorSymbolizer, Labeling, SpatialReferenceSystem, bool) {#add_5}

Crée et ajoute un [`VectorMapLayer`](../../vectormaplayer/) à la carte. Les calques sont rendus dans l'ordre d'ajout.

```csharp
public void Add(VectorLayer layer, VectorSymbolizer symbolizer, Labeling labeling, 
    SpatialReferenceSystem defaultReferenceSystem, bool keepOpen = false)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| layer | VectorLayer | Un calque vectoriel à représenter par [`VectorMapLayer`](../../vectormaplayer/). |
| symbolizer | VectorSymbolizer | Un symbolizer à utiliser pour le rendu. Si `null`, le symbolizer par défaut est utilisé. |
| labeling | Labeling | Étiquetage à utiliser pour nommer les entités du calque. Si `null`, le [`NullLabeling`](../../../aspose.gis.rendering.labelings/nulllabeling/) par défaut sera utilisé. |
| defaultReferenceSystem | SpatialReferenceSystem | Spécifie une valeur pour une référence spatiale source (layer\sequence) si elle est manquante. **null** sera utilisé par défaut. |
| keepOpen | Boolean | `true` pour laisser le calque ouvert après la libération de l'objet [`Map`](../) ; sinon, `false`. |

### Exceptions

| exception | condition |
| --- | --- |
| ArgumentNullException | Le calque est `null`. |

### Voir aussi

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* class [VectorSymbolizer](../../../aspose.gis.rendering.symbolizers/vectorsymbolizer/)
* class [Labeling](../../../aspose.gis.rendering.labelings/labeling/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [Map](../)
* namespace [Aspose.Gis.Rendering](../../map/)
* assembly [Aspose.GIS](../../../)

---

## Add(FeaturesSequence) {#add}

Crée et ajoute un [`VectorMapLayer`](../../vectormaplayer/) à la carte. Les calques sont rendus dans l'ordre d'ajout.

```csharp
public void Add(FeaturesSequence featuresSequence)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| featuresSequence | FeaturesSequence | Une séquence d'entités à représenter par [`VectorMapLayer`](../../vectormaplayer/). |

### Exceptions

| exception | condition |
| --- | --- |
| ArgumentNullException | La séquence d'entités est `null`. |

### Voir aussi

* class [FeaturesSequence](../../../aspose.gis/featuressequence/)
* class [Map](../)
* namespace [Aspose.Gis.Rendering](../../map/)
* assembly [Aspose.GIS](../../../)

---

## Add(FeaturesSequence, VectorSymbolizer) {#add_1}

Crée et ajoute un [`VectorMapLayer`](../../vectormaplayer/) à la carte. Les calques sont rendus dans l'ordre d'ajout.

```csharp
public void Add(FeaturesSequence featuresSequence, VectorSymbolizer symbolizer)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| featuresSequence | FeaturesSequence | Une séquence d'entités à représenter par [`VectorMapLayer`](../../vectormaplayer/). |
| symbolizer | VectorSymbolizer | Un symbolizer à utiliser pour le rendu. Si `null`, le symbolizer par défaut est utilisé. |

### Exceptions

| exception | condition |
| --- | --- |
| ArgumentNullException | La séquence d'entités est `null`. |

### Voir aussi

* class [FeaturesSequence](../../../aspose.gis/featuressequence/)
* class [VectorSymbolizer](../../../aspose.gis.rendering.symbolizers/vectorsymbolizer/)
* class [Map](../)
* namespace [Aspose.Gis.Rendering](../../map/)
* assembly [Aspose.GIS](../../../)

---

## Add(FeaturesSequence, VectorSymbolizer, Labeling) {#add_2}

Crée et ajoute un [`VectorMapLayer`](../../vectormaplayer/) à la carte. Les calques sont rendus dans l'ordre d'ajout.

```csharp
public void Add(FeaturesSequence featuresSequence, VectorSymbolizer symbolizer, Labeling labeling)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| featuresSequence | FeaturesSequence | Une séquence d'entités à représenter par [`VectorMapLayer`](../../vectormaplayer/). |
| symbolizer | VectorSymbolizer | Un symboliseur à utiliser pour le rendu. |
| labeling | Labeling | Étiquetage à utiliser pour nommer les entités du calque. Si `null`, le [`NullLabeling`](../../../aspose.gis.rendering.labelings/nulllabeling/) sera utilisé. |

### Exceptions

| exception | condition |
| --- | --- |
| ArgumentNullException | La séquence d'entités est `null`. |

### Voir aussi

* class [FeaturesSequence](../../../aspose.gis/featuressequence/)
* class [VectorSymbolizer](../../../aspose.gis.rendering.symbolizers/vectorsymbolizer/)
* class [Labeling](../../../aspose.gis.rendering.labelings/labeling/)
* class [Map](../)
* namespace [Aspose.Gis.Rendering](../../map/)
* assembly [Aspose.GIS](../../../)

---

## Add(MapLayer) {#add_4}

Ajoute une couche à la carte. Les couches sont rendues dans l'ordre d'ajout.

```csharp
public void Add(MapLayer mapLayer)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| mapLayer | MapLayer | Le calque à ajouter. |

### Exceptions

| exception | condition |
| --- | --- |
| ArgumentNullException | L'argument est `null`. |

### Voir aussi

* class [MapLayer](../../maplayer/)
* class [Map](../)
* namespace [Aspose.Gis.Rendering](../../map/)
* assembly [Aspose.GIS](../../../)

---

## Add(RasterLayer, RasterColorizer, bool) {#add_3}

Crée un [`RasterMapLayer`](../../rastermaplayer/) avec le coloriseur par défaut et l'ajoute à la carte.

```csharp
public void Add(RasterLayer layer, RasterColorizer colorizer = null, bool keepOpen = false)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| layer | RasterLayer | Un calque vectoriel à représenter par [`RasterLayer`](../../../aspose.gis.raster/rasterlayer/). |
| coloriseur | RasterColorizer | Un coloriseur à utiliser pour le rendu. Si `null`, le coloriseur par défaut est utilisé. |
| keepOpen | Boolean | `true` pour laisser le calque raster ouvert après la libération de l'objet [`Map`](../) ; `false` pour libérer le calque. |

### Exceptions

| exception | condition |
| --- | --- |
| ArgumentNullException | Le calque est `null`. |

### Voir aussi

* class [RasterLayer](../../../aspose.gis.raster/rasterlayer/)
* class [RasterColorizer](../../../aspose.gis.rendering.colorizers/rastercolorizer/)
* class [Map](../)
* namespace [Aspose.Gis.Rendering](../../map/)
* assembly [Aspose.GIS](../../../)


