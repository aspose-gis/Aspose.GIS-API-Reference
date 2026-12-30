---
title: "CurvePolygon クラス"
type: docs
weight: 40
url: /ja/python-net/aspose.gis.geometries/curvepolygon/
---

**Summary:** A planar surface, defined by 1 exterior boundary and 0 or more interior boundaries.

**Module:** [aspose.gis.geometries](/psd/python-net/aspose.gis.geometries/)

**Full Name:** aspose.gis.geometries.CurvePolygon

**Inheritance:** IGeometry, ISurface, ICurvePolygon, Surface

**Aspose.PSD Version:** 25.9.0

## **Constructors**
| **Name** | **Description** |
| :- | :- |
| [CurvePolygon()](#CurvePolygon__1) | 新しい [CurvePolygon](/psd/python-net/aspose.gis.geometries/curvepolygon/) クラスのインスタンスを初期化します。 |
| [CurvePolygon(exterior_ring)](#CurvePolygon_exterior_ring_2) | 新しい [CurvePolygon](/psd/python-net/aspose.gis.geometries/curvepolygon/) クラスのインスタンスを初期化します。 |
| [CurvePolygon(exterior_ring, interior_rings)](#CurvePolygon_exterior_ring_interior_rings_3) | 新しい [CurvePolygon](/psd/python-net/aspose.gis.geometries/curvepolygon/) クラスのインスタンスを初期化します。 |
## **Properties**
| **Name** | **Type** | **Access** | **Description** |
| :- | :- | :- | :- |
| coordinate_dimension | int | r | この [Geometry](/psd/python-net/aspose.gis.geometries/geometry/) の座標次元数を取得します。 |
| dimension | [GeometryDimension](/psd/python-net/aspose.gis.geometries/geometrydimension) | r | この [Geometry](/psd/python-net/aspose.gis.geometries/geometry/) の位相次元を取得します。 |
| exterior_ring | [ICurve](/psd/python-net/aspose.gis.geometries/icurve) | r/w | 外側のリングを取得します。 |
| geometry_type | [GeometryType](/psd/python-net/aspose.gis.geometries/geometrytype) | r | ジオメトリのタイプを取得します。 |
| has_curve_geometry | bool | r | このジオメトリが曲線（線形ではない）ジオメトリであるか、または含んでいるかを示す値を取得します。 |
| has_m | bool | r/w | このインスタンスが M 座標を持つかどうかを示す値を取得します。 |
| has_z | bool | r/w | このインスタンスが Z 座標を持つかどうかを示す値を取得します。 |
| interior_rings_count | int | r | 内部リングの数を取得します。 |
| is_empty | bool | r | このインスタンスが空であるかどうかを示す値を取得します。 |
| is_simple | bool | r | このインスタンスが SFA の観点から単純であるかどうかを示す値を取得します。 |
| 有効かどうか | bool | r | このインスタンスが有効かどうかを示す値を取得します。 |
| null [static] | [IGeometry](/psd/python-net/aspose.gis.geometries/igeometry) | r | null ジオメトリのインスタンスを取得します。 |
| spatial_reference_system | [SpatialReferenceSystem](/psd/python-net/aspose.gis.spatialreferencing/spatialreferencesystem/) | r/w | このインスタンスの SpatialReferenceSystem を取得します。<br/>            このプロパティは <see langword="null" /> に設定でき、SpatialReferenceSystem が不明であることを示します。<br/>            新しい SpatialReferenceSystem を割り当てても座標変換は行われず、参照のみが変更されます。 |
## **Methods**
| **Name** | **Description** |
| :- | :- |
| [add_interior_ring(ring)](#add_interior_ring_ring_1) | 内部リングを追加します。 |
| [as_binary()](#as_binary__2) | このジオメトリを Well-Known Binary 表現に変換します。 |
| [as_binary(variant)](#as_binary_variant_3) | このジオメトリを Well-Known Binary 表現に変換します。 |
| [as_image(output_path, width, height, renderer, symbolizer)](#as_image_output_path_width_height_renderer_symbolizer_4) | このジオメトリを画像表現にエクスポートします。 |
| [as_image(output_path, width, height, renderer, symbolizer)](#as_image_output_path_width_height_renderer_symbolizer_5) | このジオメトリを画像表現にエクスポートします。 |
| [as_image(width, height, renderer, symbolizer)](#as_image_width_height_renderer_symbolizer_6) | このジオメトリを画像表現にエクスポートします。 |
| [as_text()](#as_text__7) | このジオメトリを Well-Known Text 表現に変換します。 |
| [as_text(variant)](#as_text_variant_8) | このジオメトリを Well-Known Text 表現に変換します。 |
| [as_text(variant, format)](#as_text_variant_format_9) | このジオメトリを Well-Known Text 表現に変換します。 |
| [clone()](#clone__10) | このインスタンスをクローンします。 |
| [covered_by(other)](#covered_by_other_11) | このジオメトリが指定されたジオメトリに覆われているかどうかを判定します。 |
| [covers(other)](#covers_other_12) | このジオメトリが指定されたジオメトリを覆うかどうかを判定します。 |
| [crosses(other)](#crosses_other_13) | このジオメトリと指定されたジオメトリが交差するかどうかを判定します。 |
| [difference(other)](#difference_other_14) | このジオメトリから指定されたジオメトリを減算します。 |
| [disjoint(other)](#disjoint_other_15) | このジオメトリが指定されたジオメトリと離散かどうかを判定します。 |
| [from_binary(wkb)](#from_binary_wkb_16) | Well-Known Binary 表現からジオメトリを作成します。 |
| [from_binary(wkb, spatial_reference_system)](#from_binary_wkb_spatial_reference_system_17) | Well-Known Binary 表現からジオメトリを作成します。 |
| [from_text(wkt)](#from_text_wkt_18) | Well-Known Text 表現からジオメトリを作成します。 |
| [from_text(wkt, spatial_reference_system)](#from_text_wkt_spatial_reference_system_19) | Well-Known Text 表現からジオメトリを作成します。 |
| [get_area()](#get_area__20) | このジオメトリの面積を計算します。 |
| [get_buffer(distance, quadrant_segments)](#get_buffer_distance_quadrant_segments_21) | このジオメトリの周囲にバッファ領域を計算します。 |
| [get_centroid()](#get_centroid__22) | このジオメトリの重心を計算します。 |
| [get_convex_hull()](#get_convex_hull__23) | このジオメトリの凸包を計算します。 |
| [get_distance_to(other)](#get_distance_to_other_24) | このジオメトリと指定されたジオメトリ間の最小距離を計算します。 |
| [get_extent()](#get_extent__25) | このジオメトリのバウンディングエクステントを計算して返します。 |
| [get_interior_ring(index)](#get_interior_ring_index_26) | インデックスで内部リングを取得します。 |
| [get_length()](#get_length__27) | このジオメトリの長さを計算します。 |
| [get_point_on_surface()](#get_point_on_surface__28) | この曲線ポリゴン上に必ず存在する点を検索します。 |
| [intersection(other)](#intersection_other_29) | このジオメトリと指定されたジオメトリの交差を構築します。 |
| [intersects(extent)](#intersects_extent_30) | このジオメトリが指定されたエクステントと交差するかどうかを判定します。 |
| [intersects(other)](#intersects_other_31) | このジオメトリと指定されたジオメトリが交差するかどうかを判定します。 |
| [overlaps(other)](#overlaps_other_32) | このジオメトリが指定されたジオメトリと重なるかどうかを判定します。 |
| [relate(other, intersection_pattern_matrix)](#relate_other_intersection_pattern_matrix_33) | このジオメトリと指定されたジオメトリの DE-9IM 交差行列が提供されたパターンと一致するかどうかを判定します。 |
| [replace_polygons_by_lines()](#replace_polygons_by_lines__34) | このジオメトリのラインとして表現されたポリゴンを取得します。 |
| [round_m(digits)](#round_m_digits_35) | M 座標を指定された小数桁数に丸めます。 |
| [round_xy(digits)](#round_xy_digits_36) | X および Y 座標を指定された小数桁数に丸めます。 |
| [round_z(digits)](#round_z_digits_37) | Z 座標を指定された小数桁数に丸めます。 |
| set_empty() | この [Geometry](/psd/python-net/aspose.gis.geometries/geometry/) を空にします。 |
| [spatially_contains(other)](#spatially_contains_other_38) | このジオメトリが指定されたジオメトリを空間的に含むかどうかを判定します。 |
| [spatially_equals(other)](#spatially_equals_other_39) | このジオメトリが指定されたジオメトリと空間的に等しいかどうかを判定します。 |
| [sym_difference(other)](#sym_difference_other_40) | このジオメトリと指定されたジオメトリの対称差を構築します。 |
| [to_editable()](#to_editable__41) | このジオメトリの編集可能なコピーを取得します。 |
| [to_linear_geometry()](#to_linear_geometry__42) | デフォルトの <c>tolerance</c> を使用して、このジオメトリの近似または同等の非曲線バージョンを取得します。 |
| [to_linear_geometry(tolerance)](#to_linear_geometry_tolerance_43) | 指定された <c>tolerance</c> を使用して、このジオメトリの近似または同等の非曲線バージョンを取得します。 |
| [to_svg(extent)](#to_svg_extent_44) | このジオメトリを Svg 表現に変換します。 |
| [touches(other)](#touches_other_45) | このジオメトリと指定されたジオメトリが接触しているかどうかを判定します。 |
| [union(other)](#union_other_46) | このジオメトリと指定されたジオメトリを結合します。 |
| [union(other)](#union_other_47) | このジオメトリと指定されたジオメトリを結合します。 |
| [within(extent)](#within_extent_48) | このジオメトリが指定された範囲内にあるかどうかを判定します。 |
| [within(other)](#within_other_49) | このジオメトリが指定されたジオメトリ内にあるかどうかを判定します。 |


### Constructor: CurvePolygon() {#CurvePolygon__1}


```
 CurvePolygon() 
```

新しい [CurvePolygon](/psd/python-net/aspose.gis.geometries/curvepolygon/) クラスのインスタンスを初期化します。

### Constructor: CurvePolygon(exterior_ring) {#CurvePolygon_exterior_ring_2}


```
 CurvePolygon(exterior_ring) 
```

新しい [CurvePolygon](/psd/python-net/aspose.gis.geometries/curvepolygon/) クラスのインスタンスを初期化します。

**Parameters:**

| パラメーター | 型 | 説明 |
| :- | :- | :- |
| exterior_ring | [ICurve](/psd/python-net/aspose.gis.geometries/icurve) | 外側のリング。 |

### Constructor: CurvePolygon(exterior_ring, interior_rings) {#CurvePolygon_exterior_ring_interior_rings_3}


```
 CurvePolygon(exterior_ring, interior_rings) 
```

新しい [CurvePolygon](/psd/python-net/aspose.gis.geometries/curvepolygon/) クラスのインスタンスを初期化します。

**Parameters:**

| パラメーター | 型 | 説明 |
| :- | :- | :- |
| exterior_ring | [ICurve](/psd/python-net/aspose.gis.geometries/icurve) | 外側のリング。 |
| interior_rings | System.Collections.Generic.IEnumerable<ICurve> | 内部リング。 |

### Method: add_interior_ring(ring) {#add_interior_ring_ring_1}


```
 add_interior_ring(ring) 
```

内部リングを追加します。

**Parameters:**

| パラメーター | 型 | 説明 |
| :- | :- | :- |
| ring | [ICurve](/psd/python-net/aspose.gis.geometries/icurve) | 追加するリング。 |

### Method: as_binary() {#as_binary__2}


```
 as_binary() 
```

このジオメトリを Well-Known Binary 表現に変換します。

**Returns**

| 型 | 説明 |
| :- | :- |
| byte | このジオメトリの Well-Known Binary 表現です。 |


### Method: as_binary(variant) {#as_binary_variant_3}


```
 as_binary(variant) 
```

このジオメトリを Well-Known Binary 表現に変換します。

**Parameters:**

| パラメーター | 型 | 説明 |
| :- | :- | :- |
| variant | [WkbVariant](/psd/python-net/aspose.gis.geometries/wkbvariant) | 使用する Well-Known Binary のバリアントです。 |

**Returns**

| 型 | 説明 |
| :- | :- |
| byte | このジオメトリの Well-Known Binary 表現です。 |


### Method: as_image(output_path, width, height, renderer, symbolizer) {#as_image_output_path_width_height_renderer_symbolizer_4}


```
 as_image(output_path, width, height, renderer, symbolizer) 
```

このジオメトリを画像表現にエクスポートします。

**Parameters:**

| パラメーター | 型 | 説明 |
| :- | :- | :- |
| output_path | [AbstractPath](/psd/python-net/aspose.gis/abstractpath) | 出力画像へのパスです。 |
| width | [Measurement](/psd/python-net/aspose.gis.rendering/measurement/) | マップの幅です。 |
| height | [Measurement](/psd/python-net/aspose.gis.rendering/measurement/) | マップの高さです。 |
| renderer | [Renderer](/psd/python-net/aspose.gis.rendering/renderer/) | 使用するレンダラーです。 |
| symbolizer | [VectorSymbolizer](/psd/python-net/aspose.gis.rendering.symbolizers/vectorsymbolizer/) | レンダリングに使用するシンボライザーです。<see langword=\"null\" /> の場合、デフォルトのシンボライザーが使用されます。 |

### Method: as_image(output_path, width, height, renderer, symbolizer) {#as_image_output_path_width_height_renderer_symbolizer_5}


```
 as_image(output_path, width, height, renderer, symbolizer) 
```

このジオメトリを画像表現にエクスポートします。

**Parameters:**

| パラメーター | 型 | 説明 |
| :- | :- | :- |
| output_path | string | 出力画像へのパスです。 |
| width | [Measurement](/psd/python-net/aspose.gis.rendering/measurement/) | マップの幅です。 |
| height | [Measurement](/psd/python-net/aspose.gis.rendering/measurement/) | マップの高さです。 |
| renderer | [Renderer](/psd/python-net/aspose.gis.rendering/renderer/) | 使用するレンダラーです。 |
| symbolizer | [VectorSymbolizer](/psd/python-net/aspose.gis.rendering.symbolizers/vectorsymbolizer/) | レンダリングに使用するシンボライザーです。<see langword=\"null\" /> の場合、デフォルトのシンボライザーが使用されます。 |

### Method: as_image(width, height, renderer, symbolizer) {#as_image_width_height_renderer_symbolizer_6}


```
 as_image(width, height, renderer, symbolizer) 
```

このジオメトリを画像表現にエクスポートします。

**Parameters:**

| パラメーター | 型 | 説明 |
| :- | :- | :- |
| width | [Measurement](/psd/python-net/aspose.gis.rendering/measurement/) | マップの幅です。 |
| height | [Measurement](/psd/python-net/aspose.gis.rendering/measurement/) | マップの高さです。 |
| renderer | [Renderer](/psd/python-net/aspose.gis.rendering/renderer/) | 使用するレンダラーです。 |
| symbolizer | [VectorSymbolizer](/psd/python-net/aspose.gis.rendering.symbolizers/vectorsymbolizer/) | レンダリングに使用するシンボライザーです。<see langword=\"null\" /> の場合、デフォルトのシンボライザーが使用されます。 |

**Returns**

| 型 | 説明 |
| :- | :- |
| _io.BufferedRandom | ストリームとしての画像です |


### Method: as_text() {#as_text__7}


```
 as_text() 
```

このジオメトリを Well-Known Text 表現に変換します。

**Returns**

| 型 | 説明 |
| :- | :- |
| string | このジオメトリの Well-Known Text 表現です。 |


### Method: as_text(variant) {#as_text_variant_8}


```
 as_text(variant) 
```

このジオメトリを Well-Known Text 表現に変換します。

**Parameters:**

| パラメーター | 型 | 説明 |
| :- | :- | :- |
| variant | [WktVariant](/psd/python-net/aspose.gis.geometries/wktvariant) | 使用する Well-Known Text のバリアントです。 |

**Returns**

| 型 | 説明 |
| :- | :- |
| string | このジオメトリの Well-Known Text 表現です。 |


### Method: as_text(variant, format) {#as_text_variant_format_9}


```
 as_text(variant, format) 
```

このジオメトリを Well-Known Text 表現に変換します。

**Parameters:**

| パラメーター | 型 | 説明 |
| :- | :- | :- |
| variant | [WktVariant](/psd/python-net/aspose.gis.geometries/wktvariant) | 使用する Well-Known Text のバリアントです。 |
| format | [NumericFormat](/psd/python-net/aspose.gis/numericformat) | 文字列への変換用座標フォーマットです。取得するには [NumericFormat](/psd/python-net/aspose.gis/numericformat/) を参照してください。 |

**Returns**

| 型 | 説明 |
| :- | :- |
| string | このジオメトリの Well-Known Text 表現です。 |


### Method: clone() {#clone__10}


```
 clone() 
```

このインスタンスをクローンします。

**Returns**

| 型 | 説明 |
| :- | :- |
| [Geometry](/psd/python-net/aspose.gis.geometries/geometry) | このインスタンスのクローンです |


### Method: covered_by(other) {#covered_by_other_11}


```
 covered_by(other) 
```

このジオメトリが指定されたジオメトリに覆われているかどうかを判定します。

**Parameters:**

| パラメーター | 型 | 説明 |
| :- | :- | :- |
| other | [IGeometry](/psd/python-net/aspose.gis.geometries/igeometry) | ジオメトリです。 |

**Returns**

| 型 | 説明 |
| :- | :- |
| bool | <see langword=\"true\" /> このジオメトリが別のジオメトリに「空間的に覆われている」場合。<see langword=\"false\" /> それ以外の場合。 |


### Method: covers(other) {#covers_other_12}


```
 covers(other) 
```

このジオメトリが指定されたジオメトリを覆うかどうかを判定します。

**Parameters:**

| パラメーター | 型 | 説明 |
| :- | :- | :- |
| other | [IGeometry](/psd/python-net/aspose.gis.geometries/igeometry) | ジオメトリです。 |

**Returns**

| 型 | 説明 |
| :- | :- |
| bool | <see langword=\"true\" /> このジオメトリが別のジオメトリを「空間的に覆う」場合。<see langword=\"false\" /> それ以外の場合。 |


### Method: crosses(other) {#crosses_other_13}


```
 crosses(other) 
```

このジオメトリと指定されたジオメトリが交差するかどうかを判定します。

**Parameters:**

| パラメーター | 型 | 説明 |
| :- | :- | :- |
| other | [IGeometry](/psd/python-net/aspose.gis.geometries/igeometry) | ジオメトリです。 |

**Returns**

| 型 | 説明 |
| :- | :- |
| bool | <see langword=\"true\" /> このジオメトリが別のジオメトリを「空間的に交差する」場合。<see langword=\"false\" /> それ以外の場合。 |


### Method: difference(other) {#difference_other_14}


```
 difference(other) 
```

このジオメトリから指定されたジオメトリを減算します。

**Parameters:**

| パラメーター | 型 | 説明 |
| :- | :- | :- |
| other | [IGeometry](/psd/python-net/aspose.gis.geometries/igeometry) | 減算するジオメトリ。 |

**Returns**

| 型 | 説明 |
| :- | :- |
| [IGeometry](/psd/python-net/aspose.gis.geometries/igeometry) | このジオメトリと引数との差分を表すジオメトリ。結果のジオメトリは<br/>            このジオメトリに存在し、引数には存在しない点集合を含みます。 |


### Method: disjoint(other) {#disjoint_other_15}


```
 disjoint(other) 
```

このジオメトリが指定されたジオメトリと離散かどうかを判定します。

**Parameters:**

| パラメーター | 型 | 説明 |
| :- | :- | :- |
| other | [IGeometry](/psd/python-net/aspose.gis.geometries/igeometry) | ジオメトリです。 |

**Returns**

| 型 | 説明 |
| :- | :- |
| bool | <see langword=\"true\" /> このジオメトリが別のジオメトリと「空間的に分離」している場合。 <see langword=\"false\" /> それ以外の場合。 |


### Method: from_binary(wkb)  [static] {#from_binary_wkb_16}


```
 from_binary(wkb) 
```

Well-Known Binary 表現からジオメトリを作成します。

**Parameters:**

| パラメーター | 型 | 説明 |
| :- | :- | :- |
| wkb | byte | ジオメトリの Well-Known Binary 表現。 |

**Returns**

| 型 | 説明 |
| :- | :- |
| [IGeometry](/psd/python-net/aspose.gis.geometries/igeometry) | 引数で表現されたジオメトリ。 |


### Method: from_binary(wkb, spatial_reference_system)  [static] {#from_binary_wkb_spatial_reference_system_17}


```
 from_binary(wkb, spatial_reference_system) 
```

Well-Known Binary 表現からジオメトリを作成します。

**Parameters:**

| パラメーター | 型 | 説明 |
| :- | :- | :- |
| wkb | byte | ジオメトリの Well-Known Binary 表現。 |
| spatial_reference_system | [SpatialReferenceSystem](/psd/python-net/aspose.gis.spatialreferencing/spatialreferencesystem/) | ジオメトリに割り当てる空間参照系。 |

**Returns**

| 型 | 説明 |
| :- | :- |
| [IGeometry](/psd/python-net/aspose.gis.geometries/igeometry) | 引数で表現されたジオメトリ。 |


### Method: from_text(wkt)  [static] {#from_text_wkt_18}


```
 from_text(wkt) 
```

Well-Known Text 表現からジオメトリを作成します。

**Parameters:**

| パラメーター | 型 | 説明 |
| :- | :- | :- |
| wkt | string | ジオメトリの Well-Known Text 表現。 |

**Returns**

| 型 | 説明 |
| :- | :- |
| [IGeometry](/psd/python-net/aspose.gis.geometries/igeometry) | 引数で表現されたジオメトリ。 |


### Method: from_text(wkt, spatial_reference_system)  [static] {#from_text_wkt_spatial_reference_system_19}


```
 from_text(wkt, spatial_reference_system) 
```

Well-Known Text 表現からジオメトリを作成します。

**Parameters:**

| パラメーター | 型 | 説明 |
| :- | :- | :- |
| wkt | string | ジオメトリの Well-Known Text 表現。 |
| spatial_reference_system | [SpatialReferenceSystem](/psd/python-net/aspose.gis.spatialreferencing/spatialreferencesystem/) | ジオメトリに割り当てる空間参照系。 |

**Returns**

| 型 | 説明 |
| :- | :- |
| [IGeometry](/psd/python-net/aspose.gis.geometries/igeometry) | 引数で表現されたジオメトリ。 |


### Method: get_area() {#get_area__20}


```
 get_area() 
```

このジオメトリの面積を計算します。

**Returns**

| 型 | 説明 |
| :- | :- |
| double | このジオメトリの面積。<br/>            このジオメトリが [GeometryCollection](/psd/python-net/aspose.gis.geometries/geometrycollection/) の場合、要素の面積の合計。 |


### Method: get_buffer(distance, quadrant_segments) {#get_buffer_distance_quadrant_segments_21}


```
 get_buffer(distance, quadrant_segments) 
```

このジオメトリの周囲にバッファ領域を計算します。

**Parameters:**

| パラメーター | 型 | 説明 |
| :- | :- | :- |
| distance | double | バッファ領域の幅（Spatial Reference の単位）。 |
| quadrant_segments | int | 曲率 90 度を近似するために使用されるセグメント数。<br/>            この数が大きいほど曲線の近似精度が向上します。<br/>            デフォルトは 30。 |

**Returns**

| 型 | 説明 |
| :- | :- |
| [IGeometry](/psd/python-net/aspose.gis.geometries/igeometry) | 指定された距離以内にあるすべての点を表すジオメトリ。<br/>            このジオメトリから。<br/>            結果の型は [Geometry.null](/psd/python-net/aspose.gis.geometries/geometry/)、[IPolygon](/psd/python-net/aspose.gis.geometries/ipolygon/) または [IMultiPolygon](/psd/python-net/aspose.gis.geometries/imultipolygon/) のいずれかです。 |


### Method: get_centroid() {#get_centroid__22}


```
 get_centroid() 
```

このジオメトリの重心を計算します。

**Returns**

| 型 | 説明 |
| :- | :- |
| [IPoint](/psd/python-net/aspose.gis.geometries/ipoint) | このジオメトリの重心。ジオメトリが空の場合は空の点が返されます。<br/>            重心は、このジオメトリ内の最高次元ジオメトリの重心に等しいです<br/>            （例：ジオメトリに点と線の両方が含まれる場合、線のみが重心に寄与します）。 |


### Method: get_convex_hull() {#get_convex_hull__23}


```
 get_convex_hull() 
```

このジオメトリの凸包を計算します。

**Returns**

| 型 | 説明 |
| :- | :- |
| [IGeometry](/psd/python-net/aspose.gis.geometries/igeometry) | このジオメトリの凸包を表すジオメトリ。<br/>            このジオメトリに点がない場合、結果は [Geometry.null](/psd/python-net/aspose.gis.geometries/geometry/) です。<br/>            このジオメトリに点が1つだけある場合、結果はその点です。<br/>            このジオメトリに点が2つだけある場合、結果は点を持つ [ILineString](/psd/python-net/aspose.gis.geometries/ilinestring/) です。<br/>            このジオメトリに点が3つ以上ある場合、結果はすべてのジオメトリ点を囲む凸状の<br/>            [ILinearRing](/psd/python-net/aspose.gis.geometries/ilinearring/) です。 |


### Method: get_distance_to(other) {#get_distance_to_other_24}


```
 get_distance_to(other) 
```

このジオメトリと指定されたジオメトリ間の最小距離を計算します。

**Parameters:**

| パラメーター | 型 | 説明 |
| :- | :- | :- |
| other | [IGeometry](/psd/python-net/aspose.gis.geometries/igeometry) | 距離を求めるジオメトリ。 |

**Returns**

| 型 | 説明 |
| :- | :- |
| double | 両方のジオメトリが [IGeometry.is_empty](/psd/python-net/aspose.gis.geometries/igeometry/) でない場合、ジオメトリ間の最も近い点間の距離が返されます。<br/>            いずれかのジオメトリが空の場合は -1 が返されます。 |


### Method: get_extent() {#get_extent__25}


```
 get_extent() 
```

このジオメトリのバウンディングエクステントを計算して返します。

**Returns**

| 型 | 説明 |
| :- | :- |
| [Extent](/psd/python-net/aspose.gis/extent) | このジオメトリの境界範囲。 |


### Method: get_interior_ring(index) {#get_interior_ring_index_26}


```
 get_interior_ring(index) 
```

インデックスで内部リングを取得します。

**Parameters:**

| パラメーター | 型 | 説明 |
| :- | :- | :- |
| index | int | インデックス。 |

**Returns**

| 型 | 説明 |
| :- | :- |
| [ICurve](/psd/python-net/aspose.gis.geometries/icurve) | 内部リング。 |


### Method: get_length() {#get_length__27}


```
 get_length() 
```

このジオメトリの長さを計算します。

**Returns**

| 型 | 説明 |
| :- | :- |
| double | このジオメトリの長さ。<br/>            これが [Polygon](/psd/python-net/aspose.gis.geometries/polygon/) の場合は周囲長です。<br/>            このジオメトリが [GeometryCollection](/psd/python-net/aspose.gis.geometries/geometrycollection/) の場合、要素の長さの合計です。 |


### Method: get_point_on_surface() {#get_point_on_surface__28}


```
 get_point_on_surface() 
```

この曲線ポリゴン上に必ず存在する点を検索します。

**Returns**

| 型 | 説明 |
| :- | :- |
| [IPoint](/psd/python-net/aspose.gis.geometries/ipoint) | この曲線ポリゴン上の点です。内部がない場合は空の点になります。 |


### Method: intersection(other) {#intersection_other_29}


```
 intersection(other) 
```

このジオメトリと指定されたジオメトリの交差を構築します。

**Parameters:**

| パラメーター | 型 | 説明 |
| :- | :- | :- |
| other | [IGeometry](/psd/python-net/aspose.gis.geometries/igeometry) | 交差を計算するジオメトリ。 |

**Returns**

| 型 | 説明 |
| :- | :- |
| [IGeometry](/psd/python-net/aspose.gis.geometries/igeometry) | このジオメトリと引数の交差を表すジオメトリ。結果のジオメトリは<br/>            このジオメトリと引数の両方に存在する点集合を含みます。 |


### Method: intersects(extent) {#intersects_extent_30}


```
 intersects(extent) 
```

このジオメトリが指定されたエクステントと交差するかどうかを判定します。

**Parameters:**

| パラメーター | 型 | 説明 |
| :- | :- | :- |
| extent | [Extent](/psd/python-net/aspose.gis/extent) | 範囲。 |

**Returns**

| 型 | 説明 |
| :- | :- |
| bool | <see langword=\"true\" /> このジオメトリが範囲と交差する場合; <see langword=\"false\" /> それ以外の場合。 |


### Method: intersects(other) {#intersects_other_31}


```
 intersects(other) 
```

このジオメトリと指定されたジオメトリが交差するかどうかを判定します。

**Parameters:**

| パラメーター | 型 | 説明 |
| :- | :- | :- |
| other | [IGeometry](/psd/python-net/aspose.gis.geometries/igeometry) | ジオメトリです。 |

**Returns**

| 型 | 説明 |
| :- | :- |
| bool | <see langword=\"true\" /> このジオメトリが別のジオメトリと「空間的に交差」する場合。 <see langword=\"false\" /> それ以外の場合。 |


### Method: overlaps(other) {#overlaps_other_32}


```
 overlaps(other) 
```

このジオメトリが指定されたジオメトリと重なるかどうかを判定します。

**Parameters:**

| パラメーター | 型 | 説明 |
| :- | :- | :- |
| other | [IGeometry](/psd/python-net/aspose.gis.geometries/igeometry) | ジオメトリです。 |

**Returns**

| 型 | 説明 |
| :- | :- |
| bool | <see langword=\"true\" /> このジオメトリが別のジオメトリと「空間的に重なり合う」場合。 <see langword=\"false\" /> それ以外の場合。 |


### Method: relate(other, intersection_pattern_matrix) {#relate_other_intersection_pattern_matrix_33}


```
 relate(other, intersection_pattern_matrix) 
```

このジオメトリと指定されたジオメトリの DE-9IM 交差行列が提供されたパターンと一致するかどうかを判定します。

**Parameters:**

| パラメーター | 型 | 説明 |
| :- | :- | :- |
| other | [IGeometry](/psd/python-net/aspose.gis.geometries/igeometry) | ジオメトリです。 |
| intersection_pattern_matrix | string | 一致させるパターンです。<br/>            文字列の長さは9である必要があります。<br/>            文字列の各文字は交差の期待される次元を表します:<br/>            <ul><br/>            <li>文字 0 - ジオメトリの内部同士の間。</li><br/>            <li>文字 1 - このジオメトリの内部と別のジオメトリの境界の間。</li><br/>            <li>文字 2 - このジオメトリの内部と別のジオメトリの外部の間。</li><br/>            <li>文字 3 - このジオメトリの境界と別のジオメトリの内部の間。</li><br/>            <li>文字 4 - ジオメトリの境界同士の間。</li><br/>            <li>文字 5 - このジオメトリの境界と別のジオメトリの外部の間。</li><br/>            <li>文字 6 - このジオメトリの外部と別のジオメトリの内部の間。</li><br/>            <li>文字 7 - このジオメトリの外部と別のジオメトリの境界の間。</li><br/>            <li>文字 8 - ジオメトリの外部同士の間。</li><br/>            </ul><br/>            各文字の可能な値は:<br/>            <ul><br/>            <li>* - 任意の値;</li><br/>            <li>F - 交差なし;</li><br/>            <li>T - 任意の交差;</li><br/>            <li>0 - 点の交差（例: 共有点）;</li><br/>            <li>1 - 線の交差（例: 共有線分）;</li><br/>            <li>2 - 面の交差（例: 共有ポリゴン部分）;</li><br/>            </ul><br/>            例えば、交差パターン "F0*******" は、ジオメトリの内部間に交差がなく、境界間の交差は点であることを意味します。<br/>            詳細は OpenGIS Simple Features Specification の交差行列パターンに関する説明をご覧ください。 |

**Returns**

| 型 | 説明 |
| :- | :- |
| bool | <see langword=\"true\" /> この交差行列がパターンと一致する場合; <see langword=\"false\" /> それ以外の場合。 |


### Method: replace_polygons_by_lines() {#replace_polygons_by_lines__34}


```
 replace_polygons_by_lines() 
```

このジオメトリのラインとして表現されたポリゴンを取得します。

**Returns**

| 型 | 説明 |
| :- | :- |
| [IGeometry](/psd/python-net/aspose.gis.geometries/igeometry) | ポリゴンジオメトリを持たないジオメトリです。以下の変換が適用されます:<br/>            <ul><br/>            <li> [GeometryType.POLYGON](/psd/python-net/aspose.gis.geometries/geometrytype/)s は線形化され<br/>            （[GeometryType.LINE_STRING](/psd/python-net/aspose.gis.geometries/geometrytype/)s に変換されます）</li><br/>            <li>[GeometryType.MULTI_POLYGON](/psd/python-net/aspose.gis.geometries/geometrytype/)s は [GeometryType.MULTI_LINE_STRING](/psd/python-net/aspose.gis.geometries/geometrytype/)s に結合されます</li><br/>            </ul> |


### Method: round_m(digits) {#round_m_digits_35}


```
 round_m(digits) 
```

M 座標を指定された小数桁数に丸めます。

**Parameters:**

| パラメーター | 型 | 説明 |
| :- | :- | :- |
| 桁 | int | 小数桁数。 |

### Method: round_xy(digits) {#round_xy_digits_36}


```
 round_xy(digits) 
```

X および Y 座標を指定された小数桁数に丸めます。

**Parameters:**

| パラメーター | 型 | 説明 |
| :- | :- | :- |
| 桁 | int | 小数桁数。 |

### Method: round_z(digits) {#round_z_digits_37}


```
 round_z(digits) 
```

Z 座標を指定された小数桁数に丸めます。

**Parameters:**

| パラメーター | 型 | 説明 |
| :- | :- | :- |
| 桁 | int | 小数桁数。 |

### Method: spatially_contains(other) {#spatially_contains_other_38}


```
 spatially_contains(other) 
```

このジオメトリが指定されたジオメトリを空間的に含むかどうかを判定します。

**Parameters:**

| パラメーター | 型 | 説明 |
| :- | :- | :- |
| other | [IGeometry](/psd/python-net/aspose.gis.geometries/igeometry) | ジオメトリです。 |

**Returns**

| 型 | 説明 |
| :- | :- |
| bool | <see langword=\"true\" /> このジオメトリが別のジオメトリを「空間的に含む」場合。 <see langword=\"false\" /> それ以外の場合。 |


### Method: spatially_equals(other) {#spatially_equals_other_39}


```
 spatially_equals(other) 
```

このジオメトリが指定されたジオメトリと空間的に等しいかどうかを判定します。

**Parameters:**

| パラメーター | 型 | 説明 |
| :- | :- | :- |
| other | [IGeometry](/psd/python-net/aspose.gis.geometries/igeometry) | ジオメトリです。 |

**Returns**

| 型 | 説明 |
| :- | :- |
| bool | <see langword=\"true\" /> このジオメトリが指定されたジオメトリと「空間的に等しい」場合。 <see langword=\"false\" /> それ以外の場合。 |


### Method: sym_difference(other) {#sym_difference_other_40}


```
 sym_difference(other) 
```

このジオメトリと指定されたジオメトリの対称差を構築します。

**Parameters:**

| パラメーター | 型 | 説明 |
| :- | :- | :- |
| other | [IGeometry](/psd/python-net/aspose.gis.geometries/igeometry) | 対称差を計算するジオメトリ。 |

**Returns**

| 型 | 説明 |
| :- | :- |
| [IGeometry](/psd/python-net/aspose.gis.geometries/igeometry) | このジオメトリと引数の対称差を表すジオメトリです。結果のジオメトリは<br/>            いずれか一方のジオメトリに存在し、両方には存在しない点集合を含みます。 |


### Method: to_editable() {#to_editable__41}


```
 to_editable() 
```

このジオメトリの編集可能なコピーを取得します。

**Returns**

| 型 | 説明 |
| :- | :- |
| [CurvePolygon](/psd/python-net/aspose.gis.geometries/curvepolygon) | このジオメトリの編集可能なコピー。 |


### Method: to_linear_geometry() {#to_linear_geometry__42}


```
 to_linear_geometry() 
```

デフォルトの <c>tolerance</c> を使用して、このジオメトリの近似または同等の非曲線バージョンを取得します。

**Returns**

| 型 | 説明 |
| :- | :- |
| [IPolygon](/psd/python-net/aspose.gis.geometries/ipolygon) | A [IPolygon](/psd/python-net/aspose.gis.geometries/ipolygon/) がこの <c>ISurface</c> を近似または等価にするもの。<br/>            これは <DOM Element: class at 0x2a1793609d0>.ISurface.to_linear_geometry()(float) の既定の <c>tolerance</c> を使用した等価です。既定の <c>tolerance</c> の値はこのジオメトリの [SpatialReferenceSystem](/psd/python-net/aspose.gis.spatialreferencing/spatialreferencesystem/) に依存します:<br/>            <ul><br/>            <li> 投影座標系の場合、許容誤差は 0.001 メートル（座標系単位）です </li><br/>            <li> 地理座標系の場合、許容誤差は <c>1e-5</c> 度（座標系単位）です </li><br/>            <li> 不明な座標系の場合、許容誤差は <c>1e-5</c> です </li><br/>            </ul><br/>            適用される変換の詳細については、<DOM Element: class at 0x2a1793609d0>.ISurface.to_linear_geometry()(float) の仕様をご参照ください。 |


### Method: to_linear_geometry(tolerance) {#to_linear_geometry_tolerance_43}


```
 to_linear_geometry(tolerance) 
```

指定された <c>tolerance</c> を使用して、このジオメトリの近似または同等の非曲線バージョンを取得します。

**Parameters:**

| パラメーター | 型 | 説明 |
| :- | :- | :- |
| 許容誤差 | double | 使用する <c>tolerance</c>。結果は <c>tolerance</c> 未満の誤差で曲線ジオメトリから離れることが保証されます。<br/>            ただし、ジオメトリを線形化するために必要な点数がクォータごとの最大数（現在は 10000 点）を超える場合は除きます。 |

**Returns**

| 型 | 説明 |
| :- | :- |
| [IPolygon](/psd/python-net/aspose.gis.geometries/ipolygon) | この <c>ISurface</c> を近似または等価にする [IPolygon](/psd/python-net/aspose.gis.geometries/ipolygon/)：<br/>            <ul><br/>            このオブジェクトが [IPolygon](/psd/python-net/aspose.gis.geometries/ipolygon/) 自身である場合、結果はこのオブジェクトと等価です<br/>            このオブジェクトが [IPolygon](/psd/python-net/aspose.gis.geometries/ipolygon/) でない場合、線形化されて [IPolygon](/psd/python-net/aspose.gis.geometries/ipolygon/) が作成されます<br/>            </ul> |


### Method: to_svg(extent) {#to_svg_extent_44}


```
 to_svg(extent) 
```

このジオメトリを Svg 表現に変換します。

**Parameters:**

| パラメーター | 型 | 説明 |
| :- | :- | :- |
| extent | [Extent](/psd/python-net/aspose.gis/extent) | このジオメトリを SVG に変換するための範囲 |

**Returns**

| 型 | 説明 |
| :- | :- |
| string | SVG 表現です。 |


### Method: touches(other) {#touches_other_45}


```
 touches(other) 
```

このジオメトリと指定されたジオメトリが接触しているかどうかを判定します。

**Parameters:**

| パラメーター | 型 | 説明 |
| :- | :- | :- |
| other | [IGeometry](/psd/python-net/aspose.gis.geometries/igeometry) | ジオメトリです。 |

**Returns**

| 型 | 説明 |
| :- | :- |
| bool | <see langword=\"true\" /> このジオメトリが別のジオメトリと「空間的に接触」する場合。 <see langword=\"false\" /> それ以外の場合。 |


### Method: union(other) {#union_other_46}


```
 union(other) 
```

このジオメトリと指定されたジオメトリを結合します。

**Parameters:**

| パラメーター | 型 | 説明 |
| :- | :- | :- |
| other | [IGeometry](/psd/python-net/aspose.gis.geometries/igeometry) | 結合するジオメトリ。 |

**Returns**

| 型 | 説明 |
| :- | :- |
| [IGeometry](/psd/python-net/aspose.gis.geometries/igeometry) | このジオメトリと引数の合成（ユニオン）を表すジオメトリです。結果のジオメトリは<br/>            このジオメトリまたは引数のいずれかに存在する点集合を含みます。 |


### Method: union(other) {#union_other_47}


```
 union(other) 
```

このジオメトリと指定されたジオメトリを結合します。

**Parameters:**

| パラメーター | 型 | 説明 |
| :- | :- | :- |
| other | [IGeometry[]](/psd/python-net/aspose.gis.geometries/igeometry) | 結合するジオメトリ。 |

**Returns**

| 型 | 説明 |
| :- | :- |
| [IGeometry](/psd/python-net/aspose.gis.geometries/igeometry) | このジオメトリと引数の合成（ユニオン）を表すジオメトリです。結果のジオメトリは<br/>            このジオメトリまたは引数のいずれかに存在する点集合を含みます。 |


### Method: within(extent) {#within_extent_48}


```
 within(extent) 
```

このジオメトリが指定された範囲内にあるかどうかを判定します。

**Parameters:**

| パラメーター | 型 | 説明 |
| :- | :- | :- |
| extent | [Extent](/psd/python-net/aspose.gis/extent) | 範囲。 |

**Returns**

| 型 | 説明 |
| :- | :- |
| bool | <see langword=\"true\" /> このジオメトリが範囲内にある場合; <see langword=\"false\" /> それ以外の場合。 |


### Method: within(other) {#within_other_49}


```
 within(other) 
```

このジオメトリが指定されたジオメトリ内にあるかどうかを判定します。

**Parameters:**

| パラメーター | 型 | 説明 |
| :- | :- | :- |
| other | [IGeometry](/psd/python-net/aspose.gis.geometries/igeometry) | ジオメトリです。 |

**Returns**

| 型 | 説明 |
| :- | :- |
| bool | <see langword=\"true\" /> このジオメトリが別のジオメトリの「空間的に内部」にある場合。 <see langword=\"false\" /> それ以外の場合。 |


