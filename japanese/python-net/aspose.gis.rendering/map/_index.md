---
title: "Map クラス"
type: docs
weight: 100
url: /ja/python-net/aspose.gis.rendering/map/
---

**Summary:** Map is a collection of layers that can be rendered on top of each other via [Renderer](/psd/python-net/aspose.gis.rendering/renderer/).

**Module:** [aspose.gis.rendering](/psd/python-net/aspose.gis.rendering/)

**Full Name:** aspose.gis.rendering.Map

**Aspose.PSD Version:** 25.9.0

## **Constructors**
| **Name** | **Description** |
| :- | :- |
| [Map()](#Map__1) | 新しい <c>Map</c> クラスのインスタンスを作成します。 |
| [Map(width, height)](#Map_width_height_2) | 新しい <c>Map</c> クラスのインスタンスを作成します。 |
## **Properties**
| **Name** | **Type** | **Access** | **Description** |
| :- | :- | :- | :- |
| background_color | System.Drawing.Color | r/w | マップの背景色。デフォルトは . |
| extent | [Extent](/psd/python-net/aspose.gis/extent) | r/w | 描画するマップの境界を指定します。<br/>            <see langword=\"null\" /> に設定された場合、レンダリング中にすべてのレイヤーのすべてのジオメトリを含むように範囲が計算されます。 |
| height | [Measurement](/psd/python-net/aspose.gis.rendering/measurement) | r/w | マップの視覚的な高さ。 |
| padding | [Measurement](/psd/python-net/aspose.gis.rendering/measurement) | r/w | 範囲に追加するパディングを指定します。 |
| resolution | double | r/w | このマップを描画し、[Measurement](/psd/python-net/aspose.gis.rendering/measurement/) 間の変換に使用する解像度。デフォルトは 96 です。 |
| spatial_reference_system | [SpatialReferenceSystem](/psd/python-net/aspose.gis.spatialreferencing/spatialreferencesystem/) | r/w | マップの [Map.spatial_reference_system](/psd/python-net/aspose.gis.rendering/map/)。 |
| width | [Measurement](/psd/python-net/aspose.gis.rendering/measurement) | r/w | マップの視覚的な幅。 |
## **Methods**
| **Name** | **Description** |
| :- | :- |
| [add(features_sequence)](#add_features_sequence_1) | マップに [VectorMapLayer](/psd/python-net/aspose.gis.rendering/vectormaplayer/) を作成して追加します。レイヤーは追加順に描画されます。 |
| [add(features_sequence, symbolizer)](#add_features_sequence_symbolizer_2) | マップに [VectorMapLayer](/psd/python-net/aspose.gis.rendering/vectormaplayer/) を作成して追加します。レイヤーは追加順に描画されます。 |
| [add(features_sequence, symbolizer, labeling)](#add_features_sequence_symbolizer_labeling_3) | マップに [VectorMapLayer](/psd/python-net/aspose.gis.rendering/vectormaplayer/) を作成して追加します。レイヤーは追加順に描画されます。 |
| [add(layer, colorizer, keep_open)](#add_layer_colorizer_keep_open_4) | デフォルトのカラーライザーを使用した [RasterMapLayer](/psd/python-net/aspose.gis.rendering/rastermaplayer/) を作成し、マップに追加します。 |
| [add(layer, keep_open)](#add_layer_keep_open_5) | デフォルトのシンボライザーを使用した [VectorMapLayer](/psd/python-net/aspose.gis.rendering/vectormaplayer/) を作成し、マップに追加します。レイヤーは追加順に描画されます。 |
| [add(layer, symbolizer, keep_open)](#add_layer_symbolizer_keep_open_6) | マップに [VectorMapLayer](/psd/python-net/aspose.gis.rendering/vectormaplayer/) を作成して追加します。レイヤーは追加順に描画されます。 |
| [add(layer, symbolizer, labeling, default_reference_system, keep_open)](#add_layer_symbolizer_labeling_default_reference_system_keep_open_7) | マップに [VectorMapLayer](/psd/python-net/aspose.gis.rendering/vectormaplayer/) を作成して追加します。レイヤーは追加順に描画されます。 |
| [add(layer, symbolizer, labeling, keep_open)](#add_layer_symbolizer_labeling_keep_open_8) | マップに [VectorMapLayer](/psd/python-net/aspose.gis.rendering/vectormaplayer/) を作成して追加します。レイヤーは追加順に描画されます。 |
| [add(map_layer)](#add_map_layer_9) | マップにレイヤーを追加します。レイヤーは追加順に描画されます。 |
| [render(output_path, renderer)](#render_output_path_renderer_10) | マップをファイルにレンダリングします。 |
| [render(output_path, renderer)](#render_output_path_renderer_11) | マップをファイルにレンダリングします。 |


### Constructor: Map() {#Map__1}


```
 Map() 
```

新しい <c>Map</c> クラスのインスタンスを作成します。

### Constructor: Map(width, height) {#Map_width_height_2}


```
 Map(width, height) 
```

新しい <c>Map</c> クラスのインスタンスを作成します。

**Parameters:**

| パラメーター | 型 | 説明 |
| :- | :- | :- |
| width | [Measurement](/psd/python-net/aspose.gis.rendering/measurement) | マップの幅です。 |
| height | [Measurement](/psd/python-net/aspose.gis.rendering/measurement) | マップの高さです。 |

### Method: add(features_sequence) {#add_features_sequence_1}


```
 add(features_sequence) 
```

マップに [VectorMapLayer](/psd/python-net/aspose.gis.rendering/vectormaplayer/) を作成して追加します。レイヤーは追加順に描画されます。

**Parameters:**

| パラメーター | 型 | 説明 |
| :- | :- | :- |
| features_sequence | [FeaturesSequence](/psd/python-net/aspose.gis/featuressequence) | [VectorMapLayer](/psd/python-net/aspose.gis.rendering/vectormaplayer/)で表現するフィーチャーシーケンス。 |

### Method: add(features_sequence, symbolizer) {#add_features_sequence_symbolizer_2}


```
 add(features_sequence, symbolizer) 
```

マップに [VectorMapLayer](/psd/python-net/aspose.gis.rendering/vectormaplayer/) を作成して追加します。レイヤーは追加順に描画されます。

**Parameters:**

| パラメーター | 型 | 説明 |
| :- | :- | :- |
| features_sequence | [FeaturesSequence](/psd/python-net/aspose.gis/featuressequence) | [VectorMapLayer](/psd/python-net/aspose.gis.rendering/vectormaplayer/)で表現するフィーチャーシーケンス。 |
| symbolizer | [VectorSymbolizer](/psd/python-net/aspose.gis.rendering.symbolizers/vectorsymbolizer/) | レンダリングに使用するシンボライザーです。<see langword=\"null\" /> の場合、デフォルトのシンボライザーが使用されます。 |

### Method: add(features_sequence, symbolizer, labeling) {#add_features_sequence_symbolizer_labeling_3}


```
 add(features_sequence, symbolizer, labeling) 
```

マップに [VectorMapLayer](/psd/python-net/aspose.gis.rendering/vectormaplayer/) を作成して追加します。レイヤーは追加順に描画されます。

**Parameters:**

| パラメーター | 型 | 説明 |
| :- | :- | :- |
| features_sequence | [FeaturesSequence](/psd/python-net/aspose.gis/featuressequence) | [VectorMapLayer](/psd/python-net/aspose.gis.rendering/vectormaplayer/)で表現するフィーチャーシーケンス。 |
| symbolizer | [VectorSymbolizer](/psd/python-net/aspose.gis.rendering.symbolizers/vectorsymbolizer/) | レンダリングに使用するシンボライザー。 |
| labeling | [Labeling](/psd/python-net/aspose.gis.rendering.labelings/labeling/) | レイヤー内のフィーチャーにラベル付けするために使用するラベリング。<see langword=\"null\" /> の場合、[NullLabeling](/psd/python-net/aspose.gis.rendering.labelings/nulllabeling/) が使用されます。 |

### Method: add(layer, colorizer, keep_open) {#add_layer_colorizer_keep_open_4}


```
 add(layer, colorizer, keep_open) 
```

デフォルトのカラーライザーを使用した [RasterMapLayer](/psd/python-net/aspose.gis.rendering/rastermaplayer/) を作成し、マップに追加します。

**Parameters:**

| パラメーター | 型 | 説明 |
| :- | :- | :- |
| layer | [RasterLayer](/psd/python-net/aspose.gis.raster/rasterlayer/) | [RasterLayer](/psd/python-net/aspose.gis.raster/rasterlayer/)で表現するベクターレイヤー。 |
| colorizer | [RasterColorizer](/psd/python-net/aspose.gis.rendering.colorizers/rastercolorizer/) | レンダリングに使用するカラライザー。<see langword=\"null\" /> の場合、デフォルトのカラライザーが使用されます。 |
| keep_open | bool | <see langword=\"true\" /> は、[Map](/psd/python-net/aspose.gis.rendering/map/) オブジェクトが破棄された後もラスターレイヤーを開いたままにします;<br/>            <see langword=\"false\" /> はレイヤーを破棄します。 |

### Method: add(layer, keep_open) {#add_layer_keep_open_5}


```
 add(layer, keep_open) 
```

デフォルトのシンボライザーを使用した [VectorMapLayer](/psd/python-net/aspose.gis.rendering/vectormaplayer/) を作成し、マップに追加します。レイヤーは追加順に描画されます。

**Parameters:**

| パラメーター | 型 | 説明 |
| :- | :- | :- |
| layer | [VectorLayer](/psd/python-net/aspose.gis/vectorlayer) | [VectorMapLayer](/psd/python-net/aspose.gis.rendering/vectormaplayer/)で表現するベクターレイヤー。 |
| keep_open | bool | <see langword=\"true\" /> は、[Map](/psd/python-net/aspose.gis.rendering/map/) オブジェクトが破棄された後もベクターレイヤーを開いたままにします;<br/>            <see langword=\"false\" /> はレイヤーを破棄します。 |

### Method: add(layer, symbolizer, keep_open) {#add_layer_symbolizer_keep_open_6}


```
 add(layer, symbolizer, keep_open) 
```

マップに [VectorMapLayer](/psd/python-net/aspose.gis.rendering/vectormaplayer/) を作成して追加します。レイヤーは追加順に描画されます。

**Parameters:**

| パラメーター | 型 | 説明 |
| :- | :- | :- |
| layer | [VectorLayer](/psd/python-net/aspose.gis/vectorlayer) | [VectorMapLayer](/psd/python-net/aspose.gis.rendering/vectormaplayer/)で表現するベクターレイヤー。 |
| symbolizer | [VectorSymbolizer](/psd/python-net/aspose.gis.rendering.symbolizers/vectorsymbolizer/) | レンダリングに使用するシンボライザーです。<see langword=\"null\" /> の場合、デフォルトのシンボライザーが使用されます。 |
| keep_open | bool | <see langword=\"true\" /> は、[Map](/psd/python-net/aspose.gis.rendering/map/) オブジェクトが破棄された後もベクターレイヤーを開いたままにします;<br/>            <see langword=\"false\" /> はレイヤーを破棄します。 |

### Method: add(layer, symbolizer, labeling, default_reference_system, keep_open) {#add_layer_symbolizer_labeling_default_reference_system_keep_open_7}


```
 add(layer, symbolizer, labeling, default_reference_system, keep_open) 
```

マップに [VectorMapLayer](/psd/python-net/aspose.gis.rendering/vectormaplayer/) を作成して追加します。レイヤーは追加順に描画されます。

**Parameters:**

| パラメーター | 型 | 説明 |
| :- | :- | :- |
| layer | [VectorLayer](/psd/python-net/aspose.gis/vectorlayer) | [VectorMapLayer](/psd/python-net/aspose.gis.rendering/vectormaplayer/)で表現するベクターレイヤー。 |
| symbolizer | [VectorSymbolizer](/psd/python-net/aspose.gis.rendering.symbolizers/vectorsymbolizer/) | レンダリングに使用するシンボライザーです。<see langword=\"null\" /> の場合、デフォルトのシンボライザーが使用されます。 |
| labeling | [Labeling](/psd/python-net/aspose.gis.rendering.labelings/labeling/) | レイヤー内のフィーチャーにラベル付けするために使用するラベリング。<see langword=\"null\" /> の場合、デフォルトの[NullLabeling](/psd/python-net/aspose.gis.rendering.labelings/nulllabeling/) が使用されます。 |
| default_reference_system | [SpatialReferenceSystem](/psd/python-net/aspose.gis.spatialreferencing/spatialreferencesystem/) | 欠落している場合、ソース空間参照（layer\\sequence）の値を指定します。デフォルトの null が使用されます。 |
| keep_open | bool | <see langword=\"true\" /> は、[Map](/psd/python-net/aspose.gis.rendering/map/) オブジェクトが破棄された後もレイヤーを開いたままにします。そうでなければ、<see langword=\"false\" />。 |

### Method: add(layer, symbolizer, labeling, keep_open) {#add_layer_symbolizer_labeling_keep_open_8}


```
 add(layer, symbolizer, labeling, keep_open) 
```

マップに [VectorMapLayer](/psd/python-net/aspose.gis.rendering/vectormaplayer/) を作成して追加します。レイヤーは追加順に描画されます。

**Parameters:**

| パラメーター | 型 | 説明 |
| :- | :- | :- |
| layer | [VectorLayer](/psd/python-net/aspose.gis/vectorlayer) | [VectorMapLayer](/psd/python-net/aspose.gis.rendering/vectormaplayer/)で表現するベクターレイヤー。 |
| symbolizer | [VectorSymbolizer](/psd/python-net/aspose.gis.rendering.symbolizers/vectorsymbolizer/) | レンダリングに使用するシンボライザーです。<see langword=\"null\" /> の場合、デフォルトのシンボライザーが使用されます。 |
| labeling | [Labeling](/psd/python-net/aspose.gis.rendering.labelings/labeling/) | レイヤー内のフィーチャーにラベル付けするために使用するラベリング。<see langword=\"null\" /> の場合、デフォルトの[NullLabeling](/psd/python-net/aspose.gis.rendering.labelings/nulllabeling/) が使用されます。 |
| keep_open | bool | <see langword=\"true\" /> は、[Map](/psd/python-net/aspose.gis.rendering/map/) オブジェクトが破棄された後もレイヤーを開いたままにします。そうでなければ、<see langword=\"false\" />。 |

### Method: add(map_layer) {#add_map_layer_9}


```
 add(map_layer) 
```

マップにレイヤーを追加します。レイヤーは追加順に描画されます。

**Parameters:**

| パラメーター | 型 | 説明 |
| :- | :- | :- |
| map_layer | [MapLayer](/psd/python-net/aspose.gis.rendering/maplayer) | 追加されるレイヤー。 |

### Method: render(output_path, renderer) {#render_output_path_renderer_10}


```
 render(output_path, renderer) 
```

マップをファイルにレンダリングします。

**Parameters:**

| パラメーター | 型 | 説明 |
| :- | :- | :- |
| output_path | string | 出力ファイルへのパス。 |
| renderer | [Renderer](/psd/python-net/aspose.gis.rendering/renderer) | 使用するレンダラーです。 |

### Method: render(output_path, renderer) {#render_output_path_renderer_11}


```
 render(output_path, renderer) 
```

マップをファイルにレンダリングします。

**Parameters:**

| パラメーター | 型 | 説明 |
| :- | :- | :- |
| output_path | [AbstractPath](/psd/python-net/aspose.gis/abstractpath) | 出力ファイルへのパス。 |
| renderer | [Renderer](/psd/python-net/aspose.gis.rendering/renderer) | 使用するレンダラーです。 |

