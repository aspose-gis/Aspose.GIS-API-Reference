---
title: "GeneratorTiles Clase"
type: docs
weight: 10
url: /es/python-net/aspose.gis.geotools/generatortiles/
---

**Summary:** Generator of tiles

**Module:** [aspose.gis.geotools](/psd/python-net/aspose.gis.geotools/)

**Full Name:** aspose.gis.geotools.GeneratorTiles

**Aspose.PSD Version:** 25.9.0

## **Methods**
| **Name** | **Description** |
| :- | :- |
| [generate_tiles(layer, out_directory, zoom, extent, options)](#generate_tiles_layer_out_directory_zoom_extent_options_1) | Generar mosaicos con zoom al directorio de salida |
| [generate_tiles(layer, out_directory, zoom, options)](#generate_tiles_layer_out_directory_zoom_options_2) | Generar mosaicos con zoom al directorio de salida |
| [generate_tiles(layers, out_directory, zoom, extent, options)](#generate_tiles_layers_out_directory_zoom_extent_options_3) | Generar mosaicos con zoom al directorio de salida |
| [generate_tiles(layers, out_directory, zoom, options)](#generate_tiles_layers_out_directory_zoom_options_4) | Generar mosaicos con zoom al directorio de salida |


### Method: generate_tiles(layer, out_directory, zoom, extent, options)  [static] {#generate_tiles_layer_out_directory_zoom_extent_options_1}


```
 generate_tiles(layer, out_directory, zoom, extent, options) 
```

Generar mosaicos con zoom al directorio de salida

**Parameters:**

| Parámetro | Tipo | Descripción |
| :- | :- | :- |
| layer | [VectorLayer](/psd/python-net/aspose.gis/vectorlayer) |  |
| out_directory | string | Directorio de salida |
| zoom | int | Nivel de zoom para mosaicos |
| extent | [Extent](/psd/python-net/aspose.gis/extent) | El cuadro delimitador para renderizar mosaicos |
| options | [GeneratorTilesRenderOptions](/psd/python-net/aspose.gis.geotools/generatortilesrenderoptions) | Opciones para renderizar mosaicos |

### Method: generate_tiles(layer, out_directory, zoom, options)  [static] {#generate_tiles_layer_out_directory_zoom_options_2}


```
 generate_tiles(layer, out_directory, zoom, options) 
```

Generar mosaicos con zoom al directorio de salida

**Parameters:**

| Parámetro | Tipo | Descripción |
| :- | :- | :- |
| layer | [VectorLayer](/psd/python-net/aspose.gis/vectorlayer) |  |
| out_directory | string | Directorio de salida |
| zoom | int | Nivel de zoom para mosaicos |
| options | [GeneratorTilesRenderOptions](/psd/python-net/aspose.gis.geotools/generatortilesrenderoptions) | Opciones para renderizar mosaicos |

### Method: generate_tiles(layers, out_directory, zoom, extent, options)  [static] {#generate_tiles_layers_out_directory_zoom_extent_options_3}


```
 generate_tiles(layers, out_directory, zoom, extent, options) 
```

Generar mosaicos con zoom al directorio de salida

**Parameters:**

| Parámetro | Tipo | Descripción |
| :- | :- | :- |
| capas | System.Collections.Generic.IEnumerable<VectorLayer> | Capas de entrada |
| out_directory | string | Directorio de salida |
| zoom | int | Nivel de zoom para mosaicos |
| extent | [Extent](/psd/python-net/aspose.gis/extent) | El cuadro delimitador para renderizar mosaicos |
| options | [GeneratorTilesRenderOptions](/psd/python-net/aspose.gis.geotools/generatortilesrenderoptions) | Opciones para renderizar mosaicos |

### Method: generate_tiles(layers, out_directory, zoom, options)  [static] {#generate_tiles_layers_out_directory_zoom_options_4}


```
 generate_tiles(layers, out_directory, zoom, options) 
```

Generar mosaicos con zoom al directorio de salida

**Parameters:**

| Parámetro | Tipo | Descripción |
| :- | :- | :- |
| capas | System.Collections.Generic.IEnumerable<VectorLayer> | Capas de entrada |
| out_directory | string | Directorio de salida |
| zoom | int | Nivel de zoom para mosaicos |
| options | [GeneratorTilesRenderOptions](/psd/python-net/aspose.gis.geotools/generatortilesrenderoptions) | Opciones para renderizar mosaicos |

