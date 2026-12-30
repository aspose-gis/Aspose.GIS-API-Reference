---
title: "Класс GeneratorTiles"
type: docs
weight: 10
url: /ru/python-net/aspose.gis.geotools/generatortiles/
---

**Summary:** Generator of tiles

**Module:** [aspose.gis.geotools](/psd/python-net/aspose.gis.geotools/)

**Full Name:** aspose.gis.geotools.GeneratorTiles

**Aspose.PSD Version:** 25.9.0

## **Methods**
| **Name** | **Описание** |
| :- | :- |
| [generate_tiles(layer, out_directory, zoom, extent, options)](#generate_tiles_layer_out_directory_zoom_extent_options_1) | Создавать тайлы с масштабом в выходной каталог |
| [generate_tiles(layer, out_directory, zoom, options)](#generate_tiles_layer_out_directory_zoom_options_2) | Создавать тайлы с масштабом в выходной каталог |
| [generate_tiles(layers, out_directory, zoom, extent, options)](#generate_tiles_layers_out_directory_zoom_extent_options_3) | Создавать тайлы с масштабом в выходной каталог |
| [generate_tiles(layers, out_directory, zoom, options)](#generate_tiles_layers_out_directory_zoom_options_4) | Создавать тайлы с масштабом в выходной каталог |


### Method: generate_tiles(layer, out_directory, zoom, extent, options)  [static] {#generate_tiles_layer_out_directory_zoom_extent_options_1}


```
 generate_tiles(layer, out_directory, zoom, extent, options) 
```

Создавать тайлы с масштабом в выходной каталог

**Parameters:**

| Параметр | Тип | Описание |
| :- | :- | :- |
| layer | [VectorLayer](/psd/python-net/aspose.gis/vectorlayer) |  |
| out_directory | string | Выходной каталог |
| zoom | int | Уровень масштабирования для тайлов |
| extent | [Extent](/psd/python-net/aspose.gis/extent) | Граничный прямоугольник для отрисовки тайлов |
| options | [GeneratorTilesRenderOptions](/psd/python-net/aspose.gis.geotools/generatortilesrenderoptions) | Параметры рендеринга тайлов |

### Method: generate_tiles(layer, out_directory, zoom, options)  [static] {#generate_tiles_layer_out_directory_zoom_options_2}


```
 generate_tiles(layer, out_directory, zoom, options) 
```

Создавать тайлы с масштабом в выходной каталог

**Parameters:**

| Параметр | Тип | Описание |
| :- | :- | :- |
| layer | [VectorLayer](/psd/python-net/aspose.gis/vectorlayer) |  |
| out_directory | string | Выходной каталог |
| zoom | int | Уровень масштабирования для тайлов |
| options | [GeneratorTilesRenderOptions](/psd/python-net/aspose.gis.geotools/generatortilesrenderoptions) | Параметры рендеринга тайлов |

### Method: generate_tiles(layers, out_directory, zoom, extent, options)  [static] {#generate_tiles_layers_out_directory_zoom_extent_options_3}


```
 generate_tiles(layers, out_directory, zoom, extent, options) 
```

Создавать тайлы с масштабом в выходной каталог

**Parameters:**

| Параметр | Тип | Описание |
| :- | :- | :- |
| слои | System.Collections.Generic.IEnumerable<VectorLayer> | Слои ввода |
| out_directory | string | Выходной каталог |
| zoom | int | Уровень масштабирования для тайлов |
| extent | [Extent](/psd/python-net/aspose.gis/extent) | Граничный прямоугольник для отрисовки тайлов |
| options | [GeneratorTilesRenderOptions](/psd/python-net/aspose.gis.geotools/generatortilesrenderoptions) | Параметры рендеринга тайлов |

### Method: generate_tiles(layers, out_directory, zoom, options)  [static] {#generate_tiles_layers_out_directory_zoom_options_4}


```
 generate_tiles(layers, out_directory, zoom, options) 
```

Создавать тайлы с масштабом в выходной каталог

**Parameters:**

| Параметр | Тип | Описание |
| :- | :- | :- |
| слои | System.Collections.Generic.IEnumerable<VectorLayer> | Слои ввода |
| out_directory | string | Выходной каталог |
| zoom | int | Уровень масштабирования для тайлов |
| options | [GeneratorTilesRenderOptions](/psd/python-net/aspose.gis.geotools/generatortilesrenderoptions) | Параметры рендеринга тайлов |

