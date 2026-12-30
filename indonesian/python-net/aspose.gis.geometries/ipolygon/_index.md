---
title: "Kelas IPolygon"
type: docs
weight: 210
url: /id/python-net/aspose.gis.geometries/ipolygon/
---

**Summary:** A [IPolygon](/psd/python-net/aspose.gis.geometries/ipolygon/) whose boundaries are defined by linear rings.

**Module:** [aspose.gis.geometries](/psd/python-net/aspose.gis.geometries/)

**Full Name:** aspose.gis.geometries.IPolygon

**Inheritance:** ICurvePolygon, ISurface, IGeometry

**Aspose.PSD Version:** 25.9.0

## **Properties**
| **Name** | **Type** | **Access** | **Deskripsi** |
| :- | :- | :- | :- |
| dimension | [GeometryDimension](/psd/python-net/aspose.gis.geometries/geometrydimension) | r | Mendapatkan dimensi topologis dari [IGeometry](/psd/python-net/aspose.gis.geometries/igeometry/).<br/>            Jika dimensi tidak diketahui (misalnya untuk GEOMETRYCOLLECTION kosong) [GeometryDimension.POINT](/psd/python-net/aspose.gis.geometries/geometrydimension/) dikembalikan. |
| exterior_ring | [ILinearRing](/psd/python-net/aspose.gis.geometries/ilinearring) | r | Mendapatkan cincin luar. |
| geometry_type | [GeometryType](/psd/python-net/aspose.gis.geometries/geometrytype) | r | Mendapatkan tipe geometri. |
| has_curve_geometry | bool | r | Mendapatkan nilai yang menunjukkan apakah geometri ini adalah atau mengandung geometri kurva (bukan linear). |
| has_m | bool | r | Mendapatkan nilai yang menunjukkan apakah instance ini memiliki koordinat M. |
| has_z | bool | r | Mendapatkan nilai yang menunjukkan apakah instance ini memiliki koordinat Z. |
| interior_rings_count | int | r | Mendapatkan jumlah cincin interior. |
| is_empty | bool | r | Mendapatkan nilai yang menunjukkan apakah instance ini kosong (mewakili himpunan titik kosong). |
| is_simple | bool | r | Mendapatkan nilai yang menunjukkan apakah instance ini sederhana dari sudut pandang SFA. |
| is_valid | bool | r | Mendapatkan nilai yang menunjukkan apakah instance ini valid. |
| spatial_reference_system | [SpatialReferenceSystem](/psd/python-net/aspose.gis.spatialreferencing/spatialreferencesystem/) | r | Mendapatkan SpatialReferenceSystem dari instance ini.<br/>            Properti ini dapat bernilai <see langword="null" />, jika SpatialReferenceSystem tidak diketahui. |
## **Methods**
| **Name** | **Deskripsi** |
| :- | :- |
| [as_binary()](#as_binary__1) | Menerjemahkan geometri ini ke representasi Well-Known Binary-nya. |
| [as_binary(variant)](#as_binary_variant_2) | Menerjemahkan geometri ini ke representasi Well-Known Binary-nya. |
| [as_image(output_path, width, height, renderer, symbolizer)](#as_image_output_path_width_height_renderer_symbolizer_3) | Ekspor geometri ini ke representasi gambar. |
| [as_image(output_path, width, height, renderer, symbolizer)](#as_image_output_path_width_height_renderer_symbolizer_4) | Ekspor geometri ini ke representasi gambar. |
| [as_image(width, height, renderer, symbolizer)](#as_image_width_height_renderer_symbolizer_5) | Ekspor geometri ini ke representasi gambar. |
| [as_text()](#as_text__6) | Menerjemahkan geometri ini ke representasi Well-Known Text-nya. |
| [as_text(variant)](#as_text_variant_7) | Menerjemahkan geometri ini ke representasi Well-Known Text-nya. |
| [as_text(variant, format)](#as_text_variant_format_8) | Menerjemahkan geometri ini ke representasi Well-Known Text-nya. |
| [clone()](#clone__9) | Menggandakan instance ini. |
| [covered_by(other)](#covered_by_other_10) | Menentukan apakah geometri ini ditutupi oleh geometri yang ditentukan. |
| [covers(other)](#covers_other_11) | Menentukan apakah geometri ini menutupi geometri yang ditentukan. |
| [crosses(other)](#crosses_other_12) | Menentukan apakah geometri ini dan geometri yang ditentukan bersilangan. |
| [difference(other)](#difference_other_13) | Mengurangi geometri yang ditentukan dari geometri ini. |
| [disjoint(other)](#disjoint_other_14) | Menentukan apakah geometri ini tidak beririsan dengan geometri yang ditentukan. |
| [get_area()](#get_area__15) | Menghitung luas geometri ini. |
| [get_buffer(distance, quadrant_segments)](#get_buffer_distance_quadrant_segments_16) | Menghitung wilayah buffer di sekitar geometri ini. |
| [get_centroid()](#get_centroid__17) | Menghitung centroid geometri ini. |
| [get_convex_hull()](#get_convex_hull__18) | Menghitung convex hull geometri ini. |
| [get_distance_to(other)](#get_distance_to_other_19) | Menghitung jarak minimum antara geometri ini dan geometri yang ditentukan. |
| [get_extent()](#get_extent__20) | Menghitung dan mengembalikan batas ekstensi geometri ini. |
| [get_interior_ring(index)](#get_interior_ring_index_21) | Mendapatkan cincin interior berdasarkan indeksnya. |
| [get_length()](#get_length__22) | Menghitung panjang geometri ini. |
| [get_point_on_surface()](#get_point_on_surface__23) | Menemukan titik yang dijamin berada pada permukaan ini. |
| [intersection(other)](#intersection_other_24) | Membangun interseksi antara geometri ini dan geometri yang ditentukan. |
| [intersects(extent)](#intersects_extent_25) | Menentukan apakah geometri ini berpotongan dengan ekstensi yang ditentukan. |
| [intersects(other)](#intersects_other_26) | Menentukan apakah geometri ini dan geometri yang ditentukan berpotongan. |
| [overlaps(other)](#overlaps_other_27) | Menentukan apakah geometri ini tumpang tindih dengan geometri yang ditentukan. |
| [relate(other, intersection_pattern_matrix)](#relate_other_intersection_pattern_matrix_28) | Menentukan apakah matriks interseksi DE-9IM dari geometri ini dan geometri yang ditentukan cocok dengan pola yang diberikan. |
| [replace_polygons_by_lines()](#replace_polygons_by_lines__29) | Mendapatkan poligon yang direpresentasikan sebagai garis dari geometri ini. |
| [spatially_contains(other)](#spatially_contains_other_30) | Menentukan apakah geometri ini secara spasial mengandung geometri yang ditentukan. |
| [spatially_equals(other)](#spatially_equals_other_31) | Menentukan apakah geometri ini secara spasial sama dengan geometri yang ditentukan. |
| [sym_difference(other)](#sym_difference_other_32) | Membangun selisih simetris antara geometri ini dan geometri yang ditentukan. |
| [to_editable()](#to_editable__33) | Mendapatkan salinan yang dapat diedit dari geometri ini. |
| [to_linear_geometry()](#to_linear_geometry__34) | Menampilkan versi non-kurva yang mendekati atau setara dari geometri ini menggunakan <c>tolerance</c> default. |
| [to_linear_geometry(tolerance)](#to_linear_geometry_tolerance_35) | Menampilkan versi non-kurva yang mendekati atau setara dari geometri ini menggunakan <c>tolerance</c> yang ditentukan. |
| [touches(other)](#touches_other_36) | Menentukan apakah geometri ini dan geometri yang ditentukan bersentuhan. |
| [union(other)](#union_other_37) | Menggabungkan geometri ini dengan geometri yang ditentukan. |
| [union(other)](#union_other_38) | Menggabungkan geometri ini dengan geometri yang ditentukan. |
| [within(extent)](#within_extent_39) | Menentukan apakah geometri ini berada dalam batas yang ditentukan. |
| [within(other)](#within_other_40) | Menentukan apakah geometri ini berada dalam geometri yang ditentukan. |


### Method: as_binary() {#as_binary__1}


```
 as_binary() 
```

Menerjemahkan geometri ini ke representasi Well-Known Binary-nya.

**Returns**

| Tipe | Deskripsi |
| :- | :- |
| byte | Representasi Well-Known Binary dari geometri ini. |


### Method: as_binary(variant) {#as_binary_variant_2}


```
 as_binary(variant) 
```

Menerjemahkan geometri ini ke representasi Well-Known Binary-nya.

**Parameters:**

| Parameter | Tipe | Deskripsi |
| :- | :- | :- |
| variant | [WkbVariant](/psd/python-net/aspose.gis.geometries/wkbvariant) | Varian Well-Known Binary yang akan digunakan. |

**Returns**

| Tipe | Deskripsi |
| :- | :- |
| byte | Representasi Well-Known Binary dari geometri ini. |


### Method: as_image(output_path, width, height, renderer, symbolizer) {#as_image_output_path_width_height_renderer_symbolizer_3}


```
 as_image(output_path, width, height, renderer, symbolizer) 
```

Ekspor geometri ini ke representasi gambar.

**Parameters:**

| Parameter | Tipe | Deskripsi |
| :- | :- | :- |
| output_path | [AbstractPath](/psd/python-net/aspose.gis/abstractpath) | Jalur ke gambar keluaran. |
| width | [Measurement](/psd/python-net/aspose.gis.rendering/measurement/) | Lebar peta. |
| height | [Measurement](/psd/python-net/aspose.gis.rendering/measurement/) | Tinggi peta. |
| renderer | [Renderer](/psd/python-net/aspose.gis.rendering/renderer/) | Renderer yang akan digunakan. |
| symbolizer | [VectorSymbolizer](/psd/python-net/aspose.gis.rendering.symbolizers/vectorsymbolizer/) | Simbolizer yang akan digunakan untuk merender. Jika <see langword="null" />, simbolizer default akan digunakan. |

### Method: as_image(output_path, width, height, renderer, symbolizer) {#as_image_output_path_width_height_renderer_symbolizer_4}


```
 as_image(output_path, width, height, renderer, symbolizer) 
```

Ekspor geometri ini ke representasi gambar.

**Parameters:**

| Parameter | Tipe | Deskripsi |
| :- | :- | :- |
| output_path | string | Jalur ke gambar keluaran. |
| width | [Measurement](/psd/python-net/aspose.gis.rendering/measurement/) | Lebar peta. |
| height | [Measurement](/psd/python-net/aspose.gis.rendering/measurement/) | Tinggi peta. |
| renderer | [Renderer](/psd/python-net/aspose.gis.rendering/renderer/) | Renderer yang akan digunakan. |
| symbolizer | [VectorSymbolizer](/psd/python-net/aspose.gis.rendering.symbolizers/vectorsymbolizer/) | Simbolizer yang akan digunakan untuk merender. Jika <see langword="null" />, simbolizer default akan digunakan. |

### Method: as_image(width, height, renderer, symbolizer) {#as_image_width_height_renderer_symbolizer_5}


```
 as_image(width, height, renderer, symbolizer) 
```

Ekspor geometri ini ke representasi gambar.

**Parameters:**

| Parameter | Tipe | Deskripsi |
| :- | :- | :- |
| width | [Measurement](/psd/python-net/aspose.gis.rendering/measurement/) | Lebar peta. |
| height | [Measurement](/psd/python-net/aspose.gis.rendering/measurement/) | Tinggi peta. |
| renderer | [Renderer](/psd/python-net/aspose.gis.rendering/renderer/) | Renderer yang akan digunakan. |
| symbolizer | [VectorSymbolizer](/psd/python-net/aspose.gis.rendering.symbolizers/vectorsymbolizer/) | Simbolizer yang akan digunakan untuk merender. Jika <see langword="null" />, simbolizer default akan digunakan. |

**Returns**

| Tipe | Deskripsi |
| :- | :- |
| _io.BufferedRandom | Gambar sebagai aliran |


### Method: as_text() {#as_text__6}


```
 as_text() 
```

Menerjemahkan geometri ini ke representasi Well-Known Text-nya.

**Returns**

| Tipe | Deskripsi |
| :- | :- |
| string | Representasi Well-Known Text dari geometri ini. |


### Method: as_text(variant) {#as_text_variant_7}


```
 as_text(variant) 
```

Menerjemahkan geometri ini ke representasi Well-Known Text-nya.

**Parameters:**

| Parameter | Tipe | Deskripsi |
| :- | :- | :- |
| variant | [WktVariant](/psd/python-net/aspose.gis.geometries/wktvariant) | Varian Well-Known Text yang akan digunakan. |

**Returns**

| Tipe | Deskripsi |
| :- | :- |
| string | Representasi Well-Known Text dari geometri ini. |


### Method: as_text(variant, format) {#as_text_variant_format_8}


```
 as_text(variant, format) 
```

Menerjemahkan geometri ini ke representasi Well-Known Text-nya.

**Parameters:**

| Parameter | Tipe | Deskripsi |
| :- | :- | :- |
| variant | [WktVariant](/psd/python-net/aspose.gis.geometries/wktvariant) | Varian Well-Known Text yang akan digunakan. |
| format | [NumericFormat](/psd/python-net/aspose.gis/numericformat) | Format koordinat untuk konversi ke string. Lihat [NumericFormat](/psd/python-net/aspose.gis/numericformat/) untuk mendapatkannya. |

**Returns**

| Tipe | Deskripsi |
| :- | :- |
| string | Representasi Well-Known Text dari geometri ini. |


### Method: clone() {#clone__9}


```
 clone() 
```

Menggandakan instance ini.

**Returns**

| Tipe | Deskripsi |
| :- | :- |
| [Geometry](/psd/python-net/aspose.gis.geometries/geometry) | Klon dari instance ini |


### Method: covered_by(other) {#covered_by_other_10}


```
 covered_by(other) 
```

Menentukan apakah geometri ini ditutupi oleh geometri yang ditentukan.

**Parameters:**

| Parameter | Tipe | Deskripsi |
| :- | :- | :- |
| other | [IGeometry](/psd/python-net/aspose.gis.geometries/igeometry) | Sebuah geometri. |

**Returns**

| Tipe | Deskripsi |
| :- | :- |
| bool | <see langword="true" /> jika geometri ini "spatially covered by" geometri lain. <see langword="false" /> sebaliknya. |


### Method: covers(other) {#covers_other_11}


```
 covers(other) 
```

Menentukan apakah geometri ini menutupi geometri yang ditentukan.

**Parameters:**

| Parameter | Tipe | Deskripsi |
| :- | :- | :- |
| other | [IGeometry](/psd/python-net/aspose.gis.geometries/igeometry) | Sebuah geometri. |

**Returns**

| Tipe | Deskripsi |
| :- | :- |
| bool | <see langword="true" /> jika geometri ini "spatially covers" geometri lain. <see langword="false" /> sebaliknya. |


### Method: crosses(other) {#crosses_other_12}


```
 crosses(other) 
```

Menentukan apakah geometri ini dan geometri yang ditentukan bersilangan.

**Parameters:**

| Parameter | Tipe | Deskripsi |
| :- | :- | :- |
| other | [IGeometry](/psd/python-net/aspose.gis.geometries/igeometry) | Sebuah geometri. |

**Returns**

| Tipe | Deskripsi |
| :- | :- |
| bool | <see langword="true" /> jika geometri ini "spatially crosses" geometri lain. <see langword="false" /> sebaliknya. |


### Method: difference(other) {#difference_other_13}


```
 difference(other) 
```

Mengurangi geometri yang ditentukan dari geometri ini.

**Parameters:**

| Parameter | Tipe | Deskripsi |
| :- | :- | :- |
| other | [IGeometry](/psd/python-net/aspose.gis.geometries/igeometry) | Sebuah geometri untuk dikurangkan. |

**Returns**

| Tipe | Deskripsi |
| :- | :- |
| [IGeometry](/psd/python-net/aspose.gis.geometries/igeometry) | Sebuah geometri yang mewakili selisih antara geometri ini dan sebuah argumen. Geometri hasil berisi<br/>            himpunan titik yang ada di geometri ini tetapi tidak ada di argumen. |


### Method: disjoint(other) {#disjoint_other_14}


```
 disjoint(other) 
```

Menentukan apakah geometri ini tidak beririsan dengan geometri yang ditentukan.

**Parameters:**

| Parameter | Tipe | Deskripsi |
| :- | :- | :- |
| other | [IGeometry](/psd/python-net/aspose.gis.geometries/igeometry) | Sebuah geometri. |

**Returns**

| Tipe | Deskripsi |
| :- | :- |
| bool | <see langword="true" /> jika geometri ini "spatially disjoint" dari geometri lain. <see langword="false" /> jika tidak. |


### Method: get_area() {#get_area__15}


```
 get_area() 
```

Menghitung luas geometri ini.

**Returns**

| Tipe | Deskripsi |
| :- | :- |
| double | Luas geometri ini.<br/>            Jumlah luas elemen-elemen geometri ini jika geometri ini adalah [GeometryCollection](/psd/python-net/aspose.gis.geometries/geometrycollection/). |


### Method: get_buffer(distance, quadrant_segments) {#get_buffer_distance_quadrant_segments_16}


```
 get_buffer(distance, quadrant_segments) 
```

Menghitung wilayah buffer di sekitar geometri ini.

**Parameters:**

| Parameter | Tipe | Deskripsi |
| :- | :- | :- |
| jarak | double | Lebar wilayah buffer (dalam satuan Referensi Spasial). |
| quadrant_segments | int | Jumlah segmen yang digunakan untuk mendekati kelengkungan 90 derajat.<br/>            Semakin besar angka ini, semakin baik pendekatan kurva yang dihasilkan.<br/>            Nilai default adalah 30. |

**Returns**

| Tipe | Deskripsi |
| :- | :- |
| [IGeometry](/psd/python-net/aspose.gis.geometries/igeometry) | Sebuah geometri yang mewakili semua titik yang berada dalam jarak tertentu dari<br/>            geometri ini.<br/>            Tipe hasilnya bisa berupa [Geometry.null](/psd/python-net/aspose.gis.geometries/geometry/), [IPolygon](/psd/python-net/aspose.gis.geometries/ipolygon/) atau [IMultiPolygon](/psd/python-net/aspose.gis.geometries/imultipolygon/). |


### Method: get_centroid() {#get_centroid__17}


```
 get_centroid() 
```

Menghitung centroid geometri ini.

**Returns**

| Tipe | Deskripsi |
| :- | :- |
| [IPoint](/psd/python-net/aspose.gis.geometries/ipoint) | Sentroid geometri ini. Jika geometri ini kosong, sebuah titik kosong dikembalikan.<br/>            Sentroid sama dengan sentroid geometri dengan dimensi tertinggi dalam geometri ini<br/>            (misalnya jika titik dan garis keduanya terdapat dalam geometri, hanya garis yang berkontribusi pada sentroid). |


### Method: get_convex_hull() {#get_convex_hull__18}


```
 get_convex_hull() 
```

Menghitung convex hull geometri ini.

**Returns**

| Tipe | Deskripsi |
| :- | :- |
| [IGeometry](/psd/python-net/aspose.gis.geometries/igeometry) | Sebuah geometri yang mewakili convex hull dari geometri ini.<br/>            Jika geometri ini tidak memiliki titik, maka hasilnya adalah [Geometry.null](/psd/python-net/aspose.gis.geometries/geometry/).<br/>            Jika geometri ini hanya memiliki satu titik, maka hasilnya adalah titik tersebut.<br/>            Jika geometri ini hanya memiliki dua titik, maka hasilnya adalah [ILineString](/psd/python-net/aspose.gis.geometries/ilinestring/) dengan titik-titik tersebut.<br/>            Jika geometri ini memiliki tiga atau lebih titik, maka hasilnya adalah [ILinearRing](/psd/python-net/aspose.gis.geometries/ilinearring/) yang mewakili convex<br/>            hull di sekitar semua titik geometri. |


### Method: get_distance_to(other) {#get_distance_to_other_19}


```
 get_distance_to(other) 
```

Menghitung jarak minimum antara geometri ini dan geometri yang ditentukan.

**Parameters:**

| Parameter | Tipe | Deskripsi |
| :- | :- | :- |
| other | [IGeometry](/psd/python-net/aspose.gis.geometries/igeometry) | Sebuah geometri untuk menemukan jarak ke. |

**Returns**

| Tipe | Deskripsi |
| :- | :- |
| double | Jika kedua geometri tidak [IGeometry.is_empty](/psd/python-net/aspose.gis.geometries/igeometry/), maka jarak antara titik terdekat dari kedua geometri.<br/>            Jika setidaknya satu geometri kosong, -1 dikembalikan. |


### Method: get_extent() {#get_extent__20}


```
 get_extent() 
```

Menghitung dan mengembalikan batas ekstensi geometri ini.

**Returns**

| Tipe | Deskripsi |
| :- | :- |
| [Extent](/psd/python-net/aspose.gis/extent) | Rentang batas dari geometri ini. |


### Method: get_interior_ring(index) {#get_interior_ring_index_21}


```
 get_interior_ring(index) 
```

Mendapatkan cincin interior berdasarkan indeksnya.

**Parameters:**

| Parameter | Tipe | Deskripsi |
| :- | :- | :- |
| index | int | Indeks. |

**Returns**

| Tipe | Deskripsi |
| :- | :- |
| [ILinearRing](/psd/python-net/aspose.gis.geometries/ilinearring) | Cincin interior. |


### Method: get_length() {#get_length__22}


```
 get_length() 
```

Menghitung panjang geometri ini.

**Returns**

| Tipe | Deskripsi |
| :- | :- |
| double | Panjang geometri ini.<br/>            Keliling jika ini adalah [Polygon](/psd/python-net/aspose.gis.geometries/polygon/).<br/>            Jumlah panjang elemen-elemen geometri ini jika geometri ini adalah [GeometryCollection](/psd/python-net/aspose.gis.geometries/geometrycollection/). |


### Method: get_point_on_surface() {#get_point_on_surface__23}


```
 get_point_on_surface() 
```

Menemukan titik yang dijamin berada pada permukaan ini.

**Returns**

| Tipe | Deskripsi |
| :- | :- |
| [IPoint](/psd/python-net/aspose.gis.geometries/ipoint) | Sebuah titik pada permukaan ini. Titik kosong jika permukaan ini tidak memiliki interior. |


### Method: intersection(other) {#intersection_other_24}


```
 intersection(other) 
```

Membangun interseksi antara geometri ini dan geometri yang ditentukan.

**Parameters:**

| Parameter | Tipe | Deskripsi |
| :- | :- | :- |
| other | [IGeometry](/psd/python-net/aspose.gis.geometries/igeometry) | Sebuah geometri untuk menghitung irisan dengan. |

**Returns**

| Tipe | Deskripsi |
| :- | :- |
| [IGeometry](/psd/python-net/aspose.gis.geometries/igeometry) | Sebuah geometri yang mewakili irisan antara geometri ini dan sebuah argumen. Geometri hasil berisi<br/>            himpunan titik yang ada di kedua geometri ini dan argumen. |


### Method: intersects(extent) {#intersects_extent_25}


```
 intersects(extent) 
```

Menentukan apakah geometri ini berpotongan dengan ekstensi yang ditentukan.

**Parameters:**

| Parameter | Tipe | Deskripsi |
| :- | :- | :- |
| extent | [Extent](/psd/python-net/aspose.gis/extent) | Rentang. |

**Returns**

| Tipe | Deskripsi |
| :- | :- |
| bool | <see langword="true" /> jika geometri ini memotong wilayah; <see langword="false" /> sebaliknya. |


### Method: intersects(other) {#intersects_other_26}


```
 intersects(other) 
```

Menentukan apakah geometri ini dan geometri yang ditentukan berpotongan.

**Parameters:**

| Parameter | Tipe | Deskripsi |
| :- | :- | :- |
| other | [IGeometry](/psd/python-net/aspose.gis.geometries/igeometry) | Sebuah geometri. |

**Returns**

| Tipe | Deskripsi |
| :- | :- |
| bool | <see langword="true" /> jika geometri ini "spatially intersects" geometri lain. <see langword="false" /> sebaliknya. |


### Method: overlaps(other) {#overlaps_other_27}


```
 overlaps(other) 
```

Menentukan apakah geometri ini tumpang tindih dengan geometri yang ditentukan.

**Parameters:**

| Parameter | Tipe | Deskripsi |
| :- | :- | :- |
| other | [IGeometry](/psd/python-net/aspose.gis.geometries/igeometry) | Sebuah geometri. |

**Returns**

| Tipe | Deskripsi |
| :- | :- |
| bool | <see langword="true" /> jika geometri ini "spatially overlaps" geometri lain. <see langword="false" /> sebaliknya. |


### Method: relate(other, intersection_pattern_matrix) {#relate_other_intersection_pattern_matrix_28}


```
 relate(other, intersection_pattern_matrix) 
```

Menentukan apakah matriks interseksi DE-9IM dari geometri ini dan geometri yang ditentukan cocok dengan pola yang diberikan.

**Parameters:**

| Parameter | Tipe | Deskripsi |
| :- | :- | :- |
| other | [IGeometry](/psd/python-net/aspose.gis.geometries/igeometry) | Sebuah geometri. |
| intersection_pattern_matrix | string | Polanya untuk dicocokkan.<br/>            Ini harus berupa string dengan panjang 9.<br/>            Setiap karakter dalam string mewakili dimensi yang diharapkan dari sebuah perpotongan:<br/>            <ul><br/>            <li>karakter 0 - antara interior geometri.</li><br/>            <li>karakter 1 - antara interior geometri ini dan batas geometri lain.</li><br/>            <li>karakter 2 - antara interior geometri ini dan eksterior geometri lain.</li><br/>            <li>karakter 3 - antara batas geometri ini dan interior geometri lain.</li><br/>            <li>karakter 4 - antara batas-batas geometri.</li><br/>            <li>karakter 5 - antara batas geometri ini dan eksterior geometri lain.</li><br/>            <li>karakter 6 - antara eksterior geometri ini dan interior geometri lain.</li><br/>            <li>karakter 7 - antara eksterior geometri ini dan batas geometri lain.</li><br/>            <li>karakter 8 - antara eksterior geometri.</li><br/>            </ul><br/>            Nilai yang mungkin untuk setiap karakter adalah:<br/>            <ul><br/>            <li>* - nilai apa saja;</li><br/>            <li>F - tidak ada perpotongan;</li><br/>            <li>T - perpotongan apa saja;</li><br/>            <li>0 - perpotongan titik (mis. titik bersama);</li><br/>            <li>1 - perpotongan garis (mis. segmen garis bersama);</li><br/>            <li>2 - perpotongan area (mis. bagian poligon bersama);</li><br/>            </ul><br/>            Sebagai contoh, pola perpotongan "F0*******" berarti tidak boleh ada perpotongan antara interior geometri<br/>            dan perpotongan antara batas geometri harus berupa titik.<br/>            Lihat OpenGIS Simple Features Specification untuk detail lebih lanjut tentang pola matriks perpotongan. |

**Returns**

| Tipe | Deskripsi |
| :- | :- |
| bool | <see langword="true" /> jika matriks perpotongan ini cocok dengan pola; <see langword="false" /> sebaliknya. |


### Method: replace_polygons_by_lines() {#replace_polygons_by_lines__29}


```
 replace_polygons_by_lines() 
```

Mendapatkan poligon yang direpresentasikan sebagai garis dari geometri ini.

**Returns**

| Tipe | Deskripsi |
| :- | :- |
| [IGeometry](/psd/python-net/aspose.gis.geometries/igeometry) | Suatu geometri yang tidak memiliki geometri poligon. Transformasi berikut diterapkan:<br/>            <ul><br/>            <li> [GeometryType.POLYGON](/psd/python-net/aspose.gis.geometries/geometrytype/) diubah menjadi linear<br/>            (diubah menjadi [GeometryType.LINE_STRING](/psd/python-net/aspose.gis.geometries/geometrytype/) )</li><br/>            <li>[GeometryType.MULTI_POLYGON](/psd/python-net/aspose.gis.geometries/geometrytype/) digabung menjadi [GeometryType.MULTI_LINE_STRING](/psd/python-net/aspose.gis.geometries/geometrytype/)</li><br/>            </ul> |


### Method: spatially_contains(other) {#spatially_contains_other_30}


```
 spatially_contains(other) 
```

Menentukan apakah geometri ini secara spasial mengandung geometri yang ditentukan.

**Parameters:**

| Parameter | Tipe | Deskripsi |
| :- | :- | :- |
| other | [IGeometry](/psd/python-net/aspose.gis.geometries/igeometry) | Sebuah geometri. |

**Returns**

| Tipe | Deskripsi |
| :- | :- |
| bool | <see langword="true" /> jika geometri ini "spatially contains" geometri lain. <see langword="false" /> sebaliknya. |


### Method: spatially_equals(other) {#spatially_equals_other_31}


```
 spatially_equals(other) 
```

Menentukan apakah geometri ini secara spasial sama dengan geometri yang ditentukan.

**Parameters:**

| Parameter | Tipe | Deskripsi |
| :- | :- | :- |
| other | [IGeometry](/psd/python-net/aspose.gis.geometries/igeometry) | Sebuah geometri. |

**Returns**

| Tipe | Deskripsi |
| :- | :- |
| bool | <see langword="true" /> jika geometri ini "spatially equals" geometri yang ditentukan. <see langword="false" /> sebaliknya. |


### Method: sym_difference(other) {#sym_difference_other_32}


```
 sym_difference(other) 
```

Membangun selisih simetris antara geometri ini dan geometri yang ditentukan.

**Parameters:**

| Parameter | Tipe | Deskripsi |
| :- | :- | :- |
| other | [IGeometry](/psd/python-net/aspose.gis.geometries/igeometry) | Suatu geometri untuk menghitung selisih simetris dengan. |

**Returns**

| Tipe | Deskripsi |
| :- | :- |
| [IGeometry](/psd/python-net/aspose.gis.geometries/igeometry) | Suatu geometri yang mewakili selisih simetris antara geometri ini dan argumen. Geometri hasil berisi<br/>            himpunan titik yang ada pada salah satu geometri tetapi tidak ada pada keduanya. |


### Method: to_editable() {#to_editable__33}


```
 to_editable() 
```

Mendapatkan salinan yang dapat diedit dari geometri ini.

**Returns**

| Tipe | Deskripsi |
| :- | :- |
| [Polygon](/psd/python-net/aspose.gis.geometries/polygon) | Salinan yang dapat diedit dari geometri ini. |


### Method: to_linear_geometry() {#to_linear_geometry__34}


```
 to_linear_geometry() 
```

Menampilkan versi non-kurva yang mendekati atau setara dari geometri ini menggunakan <c>tolerance</c> default.

**Returns**

| Tipe | Deskripsi |
| :- | :- |
| [IPolygon](/psd/python-net/aspose.gis.geometries/ipolygon) | Sebuah geometri yang tidak memiliki geometri kurva. Ini adalah ekuivalen dari <DOM Element: class at 0x2a1791a70d0>.IGeometry.to_linear_geometry()(float) dengan<br/>            default <c>tolerance</c>. Tolerance default didefinisikan oleh [IGeometry.spatial_reference_system](/psd/python-net/aspose.gis.geometries/igeometry/)<br/>            dari geometri ini:<br/>            <ul><br/>            <li> Untuk SRS proyeksi, Tolerance adalah 0.001 meter (dalam satuan SRS) </li><br/>            <li> Untuk SRS geografis, Tolerance adalah <c>1e-5</c> derajat (dalam satuan SRS) </li><br/>            <li> Untuk SRS tidak diketahui, Tolerance adalah <c>1e-5</c> </li><br/>            </ul><br/>            Untuk detail lebih lanjut tentang transformasi yang diterapkan, lihat spesifikasi <DOM Element: class at 0x2a1791a70d0>.IGeometry.to_linear_geometry()(float). |


### Method: to_linear_geometry(tolerance) {#to_linear_geometry_tolerance_35}


```
 to_linear_geometry(tolerance) 
```

Menampilkan versi non-kurva yang mendekati atau setara dari geometri ini menggunakan <c>tolerance</c> yang ditentukan.

**Parameters:**

| Parameter | Tipe | Deskripsi |
| :- | :- | :- |
| toleransi | double | <c>tolerance</c> yang akan digunakan. Hasilnya dijamin kurang dari <c>tolerance</c> dari<br/>            geometri melengkung, kecuali jumlah titik yang diperlukan untuk melinierkan geometri melebihi maksimum per-kuadran<br/>            yang saat ini sebesar 10000 titik. |

**Returns**

| Tipe | Deskripsi |
| :- | :- |
| [IPolygon](/psd/python-net/aspose.gis.geometries/ipolygon) | Sebuah geometri yang tidak memiliki geometri kurva. Transformasi berikut diterapkan:<br/>            <ul><br/>            <li> [GeometryType.CIRCULAR_STRING](/psd/python-net/aspose.gis.geometries/geometrytype/)s di-linear-kan<br/>            (diubah menjadi [GeometryType.LINE_STRING](/psd/python-net/aspose.gis.geometries/geometrytype/)s dengan <paramref name="tolerance" /> yang ditentukan) </li><br/>            <li> [GeometryType.COMPOUND_CURVE](/psd/python-net/aspose.gis.geometries/geometrytype/)s digabungkan menjadi <c>LineString</c>s </li><br/>            <li> [GeometryType.CURVE_POLYGON](/psd/python-net/aspose.gis.geometries/geometrytype/)s diubah menjadi [GeometryType.POLYGON](/psd/python-net/aspose.gis.geometries/geometrytype/)s </li><br/>            <li> [GeometryType.MULTI_CURVE](/psd/python-net/aspose.gis.geometries/geometrytype/)s diubah menjadi [GeometryType.MULTI_LINE_STRING](/psd/python-net/aspose.gis.geometries/geometrytype/)s </li><br/>            <li> [GeometryType.MULTI_SURFACE](/psd/python-net/aspose.gis.geometries/geometrytype/)s diubah menjadi [GeometryType.MULTI_POLYGON](/psd/python-net/aspose.gis.geometries/geometrytype/)s </li><br/>            </ul><br/>            Sebagai hasilnya, [IGeometry.has_curve_geometry](/psd/python-net/aspose.gis.geometries/igeometry/) dari geometri output adalah <see langword="false" />. |


### Method: touches(other) {#touches_other_36}


```
 touches(other) 
```

Menentukan apakah geometri ini dan geometri yang ditentukan bersentuhan.

**Parameters:**

| Parameter | Tipe | Deskripsi |
| :- | :- | :- |
| other | [IGeometry](/psd/python-net/aspose.gis.geometries/igeometry) | Sebuah geometri. |

**Returns**

| Tipe | Deskripsi |
| :- | :- |
| bool | <see langword="true" /> jika geometri ini "spatially touches" geometri lain. <see langword="false" /> sebaliknya. |


### Method: union(other) {#union_other_37}


```
 union(other) 
```

Menggabungkan geometri ini dengan geometri yang ditentukan.

**Parameters:**

| Parameter | Tipe | Deskripsi |
| :- | :- | :- |
| other | [IGeometry](/psd/python-net/aspose.gis.geometries/igeometry) | Sebuah geometri untuk digabungkan. |

**Returns**

| Tipe | Deskripsi |
| :- | :- |
| [IGeometry](/psd/python-net/aspose.gis.geometries/igeometry) | Sebuah geometri yang mewakili gabungan antara geometri ini dan argumen. Geometri hasil berisi<br/>            himpunan titik yang ada di geometri ini atau di argumen. |


### Method: union(other) {#union_other_38}


```
 union(other) 
```

Menggabungkan geometri ini dengan geometri yang ditentukan.

**Parameters:**

| Parameter | Tipe | Deskripsi |
| :- | :- | :- |
| other | [IGeometry[]](/psd/python-net/aspose.gis.geometries/igeometry) | Sebuah geometri untuk digabungkan. |

**Returns**

| Tipe | Deskripsi |
| :- | :- |
| [IGeometry](/psd/python-net/aspose.gis.geometries/igeometry) | Sebuah geometri yang mewakili gabungan antara geometri ini dan argumen. Geometri hasil berisi<br/>            himpunan titik yang ada di geometri ini atau di argumen. |


### Method: within(extent) {#within_extent_39}


```
 within(extent) 
```

Menentukan apakah geometri ini berada dalam batas yang ditentukan.

**Parameters:**

| Parameter | Tipe | Deskripsi |
| :- | :- | :- |
| extent | [Extent](/psd/python-net/aspose.gis/extent) | Rentang. |

**Returns**

| Tipe | Deskripsi |
| :- | :- |
| bool | <see langword="true" /> jika geometri ini berada dalam jangkauan; <see langword="false" /> sebaliknya. |


### Method: within(other) {#within_other_40}


```
 within(other) 
```

Menentukan apakah geometri ini berada dalam geometri yang ditentukan.

**Parameters:**

| Parameter | Tipe | Deskripsi |
| :- | :- | :- |
| other | [IGeometry](/psd/python-net/aspose.gis.geometries/igeometry) | Sebuah geometri. |

**Returns**

| Tipe | Deskripsi |
| :- | :- |
| bool | <see langword="true" /> jika geometri ini "spatially within" geometri lain. <see langword="false" /> sebaliknya. |


