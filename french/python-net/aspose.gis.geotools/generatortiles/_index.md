---
title: "GeneratorTiles Classe"
type: docs
weight: 10
url: /fr/python-net/aspose.gis.geotools/generatortiles/
---

**Summary:** Generator of tiles

**Module:** [aspose.gis.geotools](/psd/python-net/aspose.gis.geotools/)

**Full Name:** aspose.gis.geotools.GeneratorTiles

**Aspose.PSD Version:** 25.9.0

## **Methods**
| **Name** | **Description** |
| :- | :- |
| [generate_tiles(layer, out_directory, zoom, extent, options)](#generate_tiles_layer_out_directory_zoom_extent_options_1) | Générer des tuiles avec zoom vers le répertoire de sortie |
| [generate_tiles(layer, out_directory, zoom, options)](#generate_tiles_layer_out_directory_zoom_options_2) | Générer des tuiles avec zoom vers le répertoire de sortie |
| [generate_tiles(layers, out_directory, zoom, extent, options)](#generate_tiles_layers_out_directory_zoom_extent_options_3) | Générer des tuiles avec zoom vers le répertoire de sortie |
| [generate_tiles(layers, out_directory, zoom, options)](#generate_tiles_layers_out_directory_zoom_options_4) | Générer des tuiles avec zoom vers le répertoire de sortie |


### Method: generate_tiles(layer, out_directory, zoom, extent, options)  [static] {#generate_tiles_layer_out_directory_zoom_extent_options_1}


```
 generate_tiles(layer, out_directory, zoom, extent, options) 
```

Générer des tuiles avec zoom vers le répertoire de sortie

**Parameters:**

| Paramètre | Type | Description |
| :- | :- | :- |
| layer | [VectorLayer](/psd/python-net/aspose.gis/vectorlayer) |  |
| out_directory | string | Répertoire de sortie |
| zoom | int | Niveau de zoom pour les tuiles |
| extent | [Extent](/psd/python-net/aspose.gis/extent) | La boîte englobante pour rendre les tuiles |
| options | [GeneratorTilesRenderOptions](/psd/python-net/aspose.gis.geotools/generatortilesrenderoptions) | Options pour rendre les tuiles |

### Method: generate_tiles(layer, out_directory, zoom, options)  [static] {#generate_tiles_layer_out_directory_zoom_options_2}


```
 generate_tiles(layer, out_directory, zoom, options) 
```

Générer des tuiles avec zoom vers le répertoire de sortie

**Parameters:**

| Paramètre | Type | Description |
| :- | :- | :- |
| layer | [VectorLayer](/psd/python-net/aspose.gis/vectorlayer) |  |
| out_directory | string | Répertoire de sortie |
| zoom | int | Niveau de zoom pour les tuiles |
| options | [GeneratorTilesRenderOptions](/psd/python-net/aspose.gis.geotools/generatortilesrenderoptions) | Options pour rendre les tuiles |

### Method: generate_tiles(layers, out_directory, zoom, extent, options)  [static] {#generate_tiles_layers_out_directory_zoom_extent_options_3}


```
 generate_tiles(layers, out_directory, zoom, extent, options) 
```

Générer des tuiles avec zoom vers le répertoire de sortie

**Parameters:**

| Paramètre | Type | Description |
| :- | :- | :- |
| couches | System.Collections.Generic.IEnumerable<VectorLayer> | Couches d'entrée |
| out_directory | string | Répertoire de sortie |
| zoom | int | Niveau de zoom pour les tuiles |
| extent | [Extent](/psd/python-net/aspose.gis/extent) | La boîte englobante pour rendre les tuiles |
| options | [GeneratorTilesRenderOptions](/psd/python-net/aspose.gis.geotools/generatortilesrenderoptions) | Options pour rendre les tuiles |

### Method: generate_tiles(layers, out_directory, zoom, options)  [static] {#generate_tiles_layers_out_directory_zoom_options_4}


```
 generate_tiles(layers, out_directory, zoom, options) 
```

Générer des tuiles avec zoom vers le répertoire de sortie

**Parameters:**

| Paramètre | Type | Description |
| :- | :- | :- |
| couches | System.Collections.Generic.IEnumerable<VectorLayer> | Couches d'entrée |
| out_directory | string | Répertoire de sortie |
| zoom | int | Niveau de zoom pour les tuiles |
| options | [GeneratorTilesRenderOptions](/psd/python-net/aspose.gis.geotools/generatortilesrenderoptions) | Options pour rendre les tuiles |

