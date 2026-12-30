---
title: "Класс CompoundCurve"
type: docs
weight: 20
url: /ru/python-net/aspose.gis.geometries/compoundcurve/
---

**Summary:** A curve that represents a sequence of contiguous curves such that adjacent curves are joined at their end points.

**Module:** [aspose.gis.geometries](/psd/python-net/aspose.gis.geometries/)

**Full Name:** aspose.gis.geometries.CompoundCurve

**Inheritance:** IGeometry, ICurve, ICompoundCurve, Curve

**Aspose.PSD Version:** 25.9.0

## **Constructors**
| **Name** | **Описание** |
| :- | :- |
| [CompoundCurve()](#CompoundCurve__1) | Создаёт новый экземпляр класса [CompoundCurve](/psd/python-net/aspose.gis.geometries/compoundcurve/). |
| [CompoundCurve(curves)](#CompoundCurve_curves_2) | Создаёт новый экземпляр класса [CompoundCurve](/psd/python-net/aspose.gis.geometries/compoundcurve/). |
| [CompoundCurve(other)](#CompoundCurve_other_3) | Создаёт новый экземпляр класса [CompoundCurve](/psd/python-net/aspose.gis.geometries/compoundcurve/). |
## **Properties**
| **Name** | **Type** | **Access** | **Описание** |
| :- | :- | :- | :- |
| coordinate_dimension | int | r | Получает количество координатных измерений для этой [Geometry](/psd/python-net/aspose.gis.geometries/geometry/). |
| count | int | r | Получает количество кривых в [ICompoundCurve](/psd/python-net/aspose.gis.geometries/icompoundcurve/). |
| dimension | [GeometryDimension](/psd/python-net/aspose.gis.geometries/geometrydimension) | r | Получает топологическое измерение этой [Geometry](/psd/python-net/aspose.gis.geometries/geometry/). |
| end_point | [IPoint](/psd/python-net/aspose.gis.geometries/ipoint) | r | Возвращает копию конечной точки кривой. |
| geometry_type | [GeometryType](/psd/python-net/aspose.gis.geometries/geometrytype) | r | Получает тип геометрии. |
| has_curve_geometry | bool | r | Получает значение, указывающее, содержит ли эта геометрия кривую (не линейную) геометрию. |
| has_m | bool | r/w | Получает значение, указывающее, имеет ли этот экземпляр координату M. |
| has_z | bool | r/w | Получает значение, указывающее, имеет ли этот экземпляр координату Z. |
| is_closed | bool | r | Получает значение, указывающее, замкнута ли кривая. <br/> Кривая замкнута, если её начальная точка равна конечной точке. |
| is_empty | bool | r | Получает значение, указывающее, пустой ли этот экземпляр. |
| is_simple | bool | r | Получает значение, указывающее, является ли этот экземпляр простым с точки зрения SFA. |
| is_valid | bool | r | Получает значение, указывающее, является ли этот экземпляр действительным. |
| null [static] | [IGeometry](/psd/python-net/aspose.gis.geometries/igeometry) | r | Получает экземпляр пустой (null) геометрии. |
| spatial_reference_system | [SpatialReferenceSystem](/psd/python-net/aspose.gis.spatialreferencing/spatialreferencesystem/) | r/w | Получает SpatialReferenceSystem этого экземпляра.<br/> Это свойство может быть <see langword=\"null\" />, если SpatialReferenceSystem не установлен.<br/> Присвоение нового SpatialReferenceSystem не выполнит преобразование координат, изменится только ссылка. |
| start_point | [IPoint](/psd/python-net/aspose.gis.geometries/ipoint) | r | Возвращает копию начальной точки кривой. |
## **Methods**
| **Name** | **Описание** |
| :- | :- |
| [add_curve(curve)](#add_curve_curve_1) | Добавляет кривую в конец этого [CompoundCurve](/psd/python-net/aspose.gis.geometries/compoundcurve/). |
| [as_binary()](#as_binary__2) | Преобразует эту геометрию в её представление Well-Known Binary. |
| [as_binary(variant)](#as_binary_variant_3) | Преобразует эту геометрию в её представление Well-Known Binary. |
| [as_image(output_path, width, height, renderer, symbolizer)](#as_image_output_path_width_height_renderer_symbolizer_4) | Экспортирует эту геометрию в изображение. |
| [as_image(output_path, width, height, renderer, symbolizer)](#as_image_output_path_width_height_renderer_symbolizer_5) | Экспортирует эту геометрию в изображение. |
| [as_image(width, height, renderer, symbolizer)](#as_image_width_height_renderer_symbolizer_6) | Экспортирует эту геометрию в изображение. |
| [as_text()](#as_text__7) | Преобразует эту геометрию в её представление Well-Known Text. |
| [as_text(variant)](#as_text_variant_8) | Преобразует эту геометрию в её представление Well-Known Text. |
| [as_text(variant, format)](#as_text_variant_format_9) | Преобразует эту геометрию в её представление Well-Known Text. |
| [clone()](#clone__10) | Клонирует этот экземпляр. |
| [covered_by(other)](#covered_by_other_11) | Определяет, покрывается ли эта геометрия указанной геометрией. |
| [covers(other)](#covers_other_12) | Определяет, покрывает ли эта геометрия указанную геометрию. |
| [crosses(other)](#crosses_other_13) | Определяет, пересекаются ли эта геометрия и указанная геометрия. |
| [difference(other)](#difference_other_14) | Вычитает указанную геометрию из этой геометрии. |
| [disjoint(other)](#disjoint_other_15) | Определяет, не пересекается ли эта геометрия с указанной геометрией. |
| [from_binary(wkb)](#from_binary_wkb_16) | Создаёт геометрию из её представления в формате Well-Known Binary. |
| [from_binary(wkb, spatial_reference_system)](#from_binary_wkb_spatial_reference_system_17) | Создаёт геометрию из её представления в формате Well-Known Binary. |
| [from_text(wkt)](#from_text_wkt_18) | Создаёт геометрию из её представления в формате Well-Known Text. |
| [from_text(wkt, spatial_reference_system)](#from_text_wkt_spatial_reference_system_19) | Создаёт геометрию из её представления в формате Well-Known Text. |
| [get_area()](#get_area__20) | Вычисляет площадь этой геометрии. |
| [get_buffer(distance, quadrant_segments)](#get_buffer_distance_quadrant_segments_21) | Вычисляет буферную область вокруг этой геометрии. |
| [get_centroid()](#get_centroid__22) | Вычисляет центр масс этой геометрии. |
| [get_convex_hull()](#get_convex_hull__23) | Вычисляет выпуклую оболочку этой геометрии. |
| [get_distance_to(other)](#get_distance_to_other_24) | Вычисляет минимальное расстояние между этой геометрией и указанной геометрией. |
| [get_extent()](#get_extent__25) | Вычисляет и возвращает ограничивающий прямоугольник этой геометрии. |
| [get_length()](#get_length__26) | Вычисляет длину этой геометрии. |
| [intersection(other)](#intersection_other_27) | Строит пересечение между этой геометрией и указанной геометрией. |
| [intersects(extent)](#intersects_extent_28) | Определяет, пересекает ли эта геометрия указанный охват. |
| [intersects(other)](#intersects_other_29) | Определяет, пересекаются ли эта геометрия и указанная геометрия. |
| [overlaps(other)](#overlaps_other_30) | Определяет, перекрывается ли эта геометрия с указанной геометрией. |
| [relate(other, intersection_pattern_matrix)](#relate_other_intersection_pattern_matrix_31) | Определяет, соответствует ли матрица пересечения DE-9IM этой геометрии и указанной геометрии предоставленному шаблону. |
| [replace_polygons_by_lines()](#replace_polygons_by_lines__32) | Получает полигоны, представленные в виде линий этой геометрии. |
| reverse() | Разворачивает этот [CompoundCurve](/psd/python-net/aspose.gis.geometries/compoundcurve/). То есть — меняет порядок кривых и каждую кривую внутри этой составной кривой. |
| [round_m(digits)](#round_m_digits_33) | Округляет координату M до указанного количества знаков после запятой. |
| [round_xy(digits)](#round_xy_digits_34) | Округляет координаты X и Y до указанного количества знаков после запятой. |
| [round_z(digits)](#round_z_digits_35) | Округляет координату Z до указанного количества знаков после запятой. |
| set_empty() | Делает эту [Geometry](/psd/python-net/aspose.gis.geometries/geometry/) пустой. |
| [spatially_contains(other)](#spatially_contains_other_36) | Определяет, содержит ли эта геометрия указанную геометрию в пространстве. |
| [spatially_equals(other)](#spatially_equals_other_37) | Определяет, равна ли эта геометрия указанной геометрии в пространственном отношении. |
| [sym_difference(other)](#sym_difference_other_38) | Создаёт симметричную разность между этой геометрией и указанной геометрией. |
| [to_editable()](#to_editable__39) | Получает редактируемую копию этой геометрии. |
| [to_linear_geometry()](#to_linear_geometry__40) | Получает приближённую или эквивалентную некриволинейную версию этой геометрии, используя значение <c>tolerance</c> по умолчанию. |
| [to_linear_geometry(tolerance)](#to_linear_geometry_tolerance_41) | Получает приближённую или эквивалентную некриволинейную версию этой геометрии, используя указанное значение <c>tolerance</c>. |
| [to_svg(extent)](#to_svg_extent_42) | Переводит эту геометрию в представление Svg. |
| [touches(other)](#touches_other_43) | Определяет, соприкасаются ли эта геометрия и указанная геометрия. |
| [union(other)](#union_other_44) | Объединяет эту геометрию и указанную геометрию. |
| [union(other)](#union_other_45) | Объединяет эту геометрию и указанную геометрию. |
| [within(extent)](#within_extent_46) | Определяет, находится ли эта геометрия внутри указанного охвата. |
| [within(other)](#within_other_47) | Определяет, находится ли эта геометрия внутри указанной геометрии. |


### Constructor: CompoundCurve() {#CompoundCurve__1}


```
 CompoundCurve() 
```

Создаёт новый экземпляр класса [CompoundCurve](/psd/python-net/aspose.gis.geometries/compoundcurve/).

### Constructor: CompoundCurve(curves) {#CompoundCurve_curves_2}


```
 CompoundCurve(curves) 
```

Создаёт новый экземпляр класса [CompoundCurve](/psd/python-net/aspose.gis.geometries/compoundcurve/).

**Parameters:**

| Параметр | Тип | Описание |
| :- | :- | :- |
| кривые | System.Collections.Generic.IEnumerable<ICurve> | Коллекция кривых. |

### Constructor: CompoundCurve(other) {#CompoundCurve_other_3}


```
 CompoundCurve(other) 
```

Создаёт новый экземпляр класса [CompoundCurve](/psd/python-net/aspose.gis.geometries/compoundcurve/).

**Parameters:**

| Параметр | Тип | Описание |
| :- | :- | :- |
| other | [ICompoundCurve](/psd/python-net/aspose.gis.geometries/icompoundcurve) | Другая линия, из которой копировать данные. |

### Method: add_curve(curve) {#add_curve_curve_1}


```
 add_curve(curve) 
```

Добавляет кривую в конец этого [CompoundCurve](/psd/python-net/aspose.gis.geometries/compoundcurve/).

**Parameters:**

| Параметр | Тип | Описание |
| :- | :- | :- |
| curve | [ICurve](/psd/python-net/aspose.gis.geometries/icurve) | Кривая для добавления. |

### Method: as_binary() {#as_binary__2}


```
 as_binary() 
```

Преобразует эту геометрию в её представление Well-Known Binary.

**Returns**

| Тип | Описание |
| :- | :- |
| byte | Представление Well-Known Binary этой геометрии. |


### Method: as_binary(variant) {#as_binary_variant_3}


```
 as_binary(variant) 
```

Преобразует эту геометрию в её представление Well-Known Binary.

**Parameters:**

| Параметр | Тип | Описание |
| :- | :- | :- |
| variant | [WkbVariant](/psd/python-net/aspose.gis.geometries/wkbvariant) | Вариант Well-Known Binary для использования. |

**Returns**

| Тип | Описание |
| :- | :- |
| byte | Представление Well-Known Binary этой геометрии. |


### Method: as_image(output_path, width, height, renderer, symbolizer) {#as_image_output_path_width_height_renderer_symbolizer_4}


```
 as_image(output_path, width, height, renderer, symbolizer) 
```

Экспортирует эту геометрию в изображение.

**Parameters:**

| Параметр | Тип | Описание |
| :- | :- | :- |
| output_path | [AbstractPath](/psd/python-net/aspose.gis/abstractpath) | Путь к выходному изображению. |
| width | [Measurement](/psd/python-net/aspose.gis.rendering/measurement/) | Ширина карты. |
| height | [Measurement](/psd/python-net/aspose.gis.rendering/measurement/) | Высота карты. |
| renderer | [Renderer](/psd/python-net/aspose.gis.rendering/renderer/) | Средство визуализации для использования. |
| symbolizer | [VectorSymbolizer](/psd/python-net/aspose.gis.rendering.symbolizers/vectorsymbolizer/) | Символизатор для визуализации. Если <see langword="null" />, используется символизатор по умолчанию. |

### Method: as_image(output_path, width, height, renderer, symbolizer) {#as_image_output_path_width_height_renderer_symbolizer_5}


```
 as_image(output_path, width, height, renderer, symbolizer) 
```

Экспортирует эту геометрию в изображение.

**Parameters:**

| Параметр | Тип | Описание |
| :- | :- | :- |
| output_path | string | Путь к выходному изображению. |
| width | [Measurement](/psd/python-net/aspose.gis.rendering/measurement/) | Ширина карты. |
| height | [Measurement](/psd/python-net/aspose.gis.rendering/measurement/) | Высота карты. |
| renderer | [Renderer](/psd/python-net/aspose.gis.rendering/renderer/) | Средство визуализации для использования. |
| symbolizer | [VectorSymbolizer](/psd/python-net/aspose.gis.rendering.symbolizers/vectorsymbolizer/) | Символизатор для визуализации. Если <see langword="null" />, используется символизатор по умолчанию. |

### Method: as_image(width, height, renderer, symbolizer) {#as_image_width_height_renderer_symbolizer_6}


```
 as_image(width, height, renderer, symbolizer) 
```

Экспортирует эту геометрию в изображение.

**Parameters:**

| Параметр | Тип | Описание |
| :- | :- | :- |
| width | [Measurement](/psd/python-net/aspose.gis.rendering/measurement/) | Ширина карты. |
| height | [Measurement](/psd/python-net/aspose.gis.rendering/measurement/) | Высота карты. |
| renderer | [Renderer](/psd/python-net/aspose.gis.rendering/renderer/) | Средство визуализации для использования. |
| symbolizer | [VectorSymbolizer](/psd/python-net/aspose.gis.rendering.symbolizers/vectorsymbolizer/) | Символизатор для визуализации. Если <see langword="null" />, используется символизатор по умолчанию. |

**Returns**

| Тип | Описание |
| :- | :- |
| _io.BufferedRandom | Изображение в виде потока |


### Method: as_text() {#as_text__7}


```
 as_text() 
```

Преобразует эту геометрию в её представление Well-Known Text.

**Returns**

| Тип | Описание |
| :- | :- |
| string | Представление Well-Known Text этой геометрии. |


### Method: as_text(variant) {#as_text_variant_8}


```
 as_text(variant) 
```

Преобразует эту геометрию в её представление Well-Known Text.

**Parameters:**

| Параметр | Тип | Описание |
| :- | :- | :- |
| variant | [WktVariant](/psd/python-net/aspose.gis.geometries/wktvariant) | Вариант Well-Known Text для использования. |

**Returns**

| Тип | Описание |
| :- | :- |
| string | Представление Well-Known Text этой геометрии. |


### Method: as_text(variant, format) {#as_text_variant_format_9}


```
 as_text(variant, format) 
```

Преобразует эту геометрию в её представление Well-Known Text.

**Parameters:**

| Параметр | Тип | Описание |
| :- | :- | :- |
| variant | [WktVariant](/psd/python-net/aspose.gis.geometries/wktvariant) | Вариант Well-Known Text для использования. |
| format | [NumericFormat](/psd/python-net/aspose.gis/numericformat) | Формат координат для преобразования в строку. См. [NumericFormat](/psd/python-net/aspose.gis/numericformat/) для получения. |

**Returns**

| Тип | Описание |
| :- | :- |
| string | Представление Well-Known Text этой геометрии. |


### Method: clone() {#clone__10}


```
 clone() 
```

Клонирует этот экземпляр.

**Returns**

| Тип | Описание |
| :- | :- |
| [Geometry](/psd/python-net/aspose.gis.geometries/geometry) | Клон этого экземпляра |


### Method: covered_by(other) {#covered_by_other_11}


```
 covered_by(other) 
```

Определяет, покрывается ли эта геометрия указанной геометрией.

**Parameters:**

| Параметр | Тип | Описание |
| :- | :- | :- |
| other | [IGeometry](/psd/python-net/aspose.gis.geometries/igeometry) | Геометрия. |

**Returns**

| Тип | Описание |
| :- | :- |
| bool | <see langword="true" /> если эта геометрия "пространственно покрывается" другой геометрией. <see langword="false" /> в противном случае. |


### Method: covers(other) {#covers_other_12}


```
 covers(other) 
```

Определяет, покрывает ли эта геометрия указанную геометрию.

**Parameters:**

| Параметр | Тип | Описание |
| :- | :- | :- |
| other | [IGeometry](/psd/python-net/aspose.gis.geometries/igeometry) | Геометрия. |

**Returns**

| Тип | Описание |
| :- | :- |
| bool | <see langword="true" /> если эта геометрия "пространственно покрывает" другую геометрию. <see langword="false" /> в противном случае. |


### Method: crosses(other) {#crosses_other_13}


```
 crosses(other) 
```

Определяет, пересекаются ли эта геометрия и указанная геометрия.

**Parameters:**

| Параметр | Тип | Описание |
| :- | :- | :- |
| other | [IGeometry](/psd/python-net/aspose.gis.geometries/igeometry) | Геометрия. |

**Returns**

| Тип | Описание |
| :- | :- |
| bool | <see langword="true" /> если эта геометрия "пространственно пересекает" другую геометрию. <see langword="false" /> в противном случае. |


### Method: difference(other) {#difference_other_14}


```
 difference(other) 
```

Вычитает указанную геометрию из этой геометрии.

**Parameters:**

| Параметр | Тип | Описание |
| :- | :- | :- |
| other | [IGeometry](/psd/python-net/aspose.gis.geometries/igeometry) | Геометрия для вычитания. |

**Returns**

| Тип | Описание |
| :- | :- |
| [IGeometry](/psd/python-net/aspose.gis.geometries/igeometry) | Геометрия, представляющая разность этой геометрии и аргумента. Результирующая геометрия содержит<br/>            набор точек, присутствующих в этой геометрии, но не присутствующих в аргументе. |


### Method: disjoint(other) {#disjoint_other_15}


```
 disjoint(other) 
```

Определяет, не пересекается ли эта геометрия с указанной геометрией.

**Parameters:**

| Параметр | Тип | Описание |
| :- | :- | :- |
| other | [IGeometry](/psd/python-net/aspose.gis.geometries/igeometry) | Геометрия. |

**Returns**

| Тип | Описание |
| :- | :- |
| bool | <see langword=\"true\" /> если эта геометрия "пространственно разъединена" с другой геометрией. <see langword=\"false\" /> в противном случае. |


### Method: from_binary(wkb)  [static] {#from_binary_wkb_16}


```
 from_binary(wkb) 
```

Создаёт геометрию из её представления в формате Well-Known Binary.

**Parameters:**

| Параметр | Тип | Описание |
| :- | :- | :- |
| wkb | byte | Представление геометрии в формате Well-Known Binary. |

**Returns**

| Тип | Описание |
| :- | :- |
| [IGeometry](/psd/python-net/aspose.gis.geometries/igeometry) | Геометрия, представленная аргументом. |


### Method: from_binary(wkb, spatial_reference_system)  [static] {#from_binary_wkb_spatial_reference_system_17}


```
 from_binary(wkb, spatial_reference_system) 
```

Создаёт геометрию из её представления в формате Well-Known Binary.

**Parameters:**

| Параметр | Тип | Описание |
| :- | :- | :- |
| wkb | byte | Представление геометрии в формате Well-Known Binary. |
| spatial_reference_system | [SpatialReferenceSystem](/psd/python-net/aspose.gis.spatialreferencing/spatialreferencesystem/) | Система пространственной привязки, которая будет назначена геометрии. |

**Returns**

| Тип | Описание |
| :- | :- |
| [IGeometry](/psd/python-net/aspose.gis.geometries/igeometry) | Геометрия, представленная аргументом. |


### Method: from_text(wkt)  [static] {#from_text_wkt_18}


```
 from_text(wkt) 
```

Создаёт геометрию из её представления в формате Well-Known Text.

**Parameters:**

| Параметр | Тип | Описание |
| :- | :- | :- |
| wkt | string | Представление геометрии в формате Well-Known Text. |

**Returns**

| Тип | Описание |
| :- | :- |
| [IGeometry](/psd/python-net/aspose.gis.geometries/igeometry) | Геометрия, представленная аргументом. |


### Method: from_text(wkt, spatial_reference_system)  [static] {#from_text_wkt_spatial_reference_system_19}


```
 from_text(wkt, spatial_reference_system) 
```

Создаёт геометрию из её представления в формате Well-Known Text.

**Parameters:**

| Параметр | Тип | Описание |
| :- | :- | :- |
| wkt | string | Представление геометрии в формате Well-Known Text. |
| spatial_reference_system | [SpatialReferenceSystem](/psd/python-net/aspose.gis.spatialreferencing/spatialreferencesystem/) | Система пространственной привязки, которая будет назначена геометрии. |

**Returns**

| Тип | Описание |
| :- | :- |
| [IGeometry](/psd/python-net/aspose.gis.geometries/igeometry) | Геометрия, представленная аргументом. |


### Method: get_area() {#get_area__20}


```
 get_area() 
```

Вычисляет площадь этой геометрии.

**Returns**

| Тип | Описание |
| :- | :- |
| double | Площадь этой геометрии.<br/>            Сумма площадей элементов этой геометрии, если она является [GeometryCollection](/psd/python-net/aspose.gis.geometries/geometrycollection/). |


### Method: get_buffer(distance, quadrant_segments) {#get_buffer_distance_quadrant_segments_21}


```
 get_buffer(distance, quadrant_segments) 
```

Вычисляет буферную область вокруг этой геометрии.

**Parameters:**

| Параметр | Тип | Описание |
| :- | :- | :- |
| расстояние | double | Ширина буферной области (в единицах пространственной ссылки). |
| quadrant_segments | int | Количество сегментов, используемых для аппроксимации 90‑градусного изгиба.<br/>            Чем больше это число, тем лучше получается аппроксимация кривых.<br/>            По умолчанию 30. |

**Returns**

| Тип | Описание |
| :- | :- |
| [IGeometry](/psd/python-net/aspose.gis.geometries/igeometry) | Геометрия, представляющая все точки, находящиеся на заданном расстоянии от<br/>            этой геометрии.<br/>            Тип результата может быть либо [Geometry.null](/psd/python-net/aspose.gis.geometries/geometry/), [IPolygon](/psd/python-net/aspose.gis.geometries/ipolygon/), либо [IMultiPolygon](/psd/python-net/aspose.gis.geometries/imultipolygon/). |


### Method: get_centroid() {#get_centroid__22}


```
 get_centroid() 
```

Вычисляет центр масс этой геометрии.

**Returns**

| Тип | Описание |
| :- | :- |
| [IPoint](/psd/python-net/aspose.gis.geometries/ipoint) | Центроид этой геометрии. Если геометрия пуста, возвращается пустая точка.<br/>            Центроид равен центроиду геометрий наивысшего измерения в этой геометрии<br/>            (например, если в геометрии содержатся как точки, так и линии, к центроиду учитываются только линии). |


### Method: get_convex_hull() {#get_convex_hull__23}


```
 get_convex_hull() 
```

Вычисляет выпуклую оболочку этой геометрии.

**Returns**

| Тип | Описание |
| :- | :- |
| [IGeometry](/psd/python-net/aspose.gis.geometries/igeometry) | Геометрия, представляющая выпуклую оболочку этой геометрии.<br/>            Если в этой геометрии нет точек, результатом будет [Geometry.null](/psd/python-net/aspose.gis.geometries/geometry/).<br/>            Если в геометрии только одна точка, результатом будет эта точка.<br/>            Если в геометрии две точки, результатом будет [ILineString](/psd/python-net/aspose.gis.geometries/ilinestring/) с этими точками.<br/>            Если в геометрии три и более точек, результатом будет [ILinearRing](/psd/python-net/aspose.gis.geometries/ilinearring/), представляющий выпуклую<br/>            оболочку вокруг всех точек геометрии. |


### Method: get_distance_to(other) {#get_distance_to_other_24}


```
 get_distance_to(other) 
```

Вычисляет минимальное расстояние между этой геометрией и указанной геометрией.

**Parameters:**

| Параметр | Тип | Описание |
| :- | :- | :- |
| other | [IGeometry](/psd/python-net/aspose.gis.geometries/igeometry) | Геометрия, до которой нужно найти расстояние. |

**Returns**

| Тип | Описание |
| :- | :- |
| double | Если обе геометрии не являются [IGeometry.is_empty](/psd/python-net/aspose.gis.geometries/igeometry/), возвращается расстояние между ближайшими точками геометрий.<br/> Если хотя бы одна геометрия пуста, возвращается -1. |


### Method: get_extent() {#get_extent__25}


```
 get_extent() 
```

Вычисляет и возвращает ограничивающий прямоугольник этой геометрии.

**Returns**

| Тип | Описание |
| :- | :- |
| [Extent](/psd/python-net/aspose.gis/extent) | Граничный охват этой геометрии. |


### Method: get_length() {#get_length__26}


```
 get_length() 
```

Вычисляет длину этой геометрии.

**Returns**

| Тип | Описание |
| :- | :- |
| double | Длина этой геометрии.<br/>            Периметр, если это [Polygon](/psd/python-net/aspose.gis.geometries/polygon/).<br/>            Сумма длин элементов этой геометрии, если она является [GeometryCollection](/psd/python-net/aspose.gis.geometries/geometrycollection/). |


### Method: intersection(other) {#intersection_other_27}


```
 intersection(other) 
```

Строит пересечение между этой геометрией и указанной геометрией.

**Parameters:**

| Параметр | Тип | Описание |
| :- | :- | :- |
| other | [IGeometry](/psd/python-net/aspose.gis.geometries/igeometry) | Геометрия, с которой вычисляется пересечение. |

**Returns**

| Тип | Описание |
| :- | :- |
| [IGeometry](/psd/python-net/aspose.gis.geometries/igeometry) | Геометрия, представляющая пересечение этой геометрии и аргумента. Результирующая геометрия содержит<br/>            набор точек, присутствующих как в этой геометрии, так и в аргументе. |


### Method: intersects(extent) {#intersects_extent_28}


```
 intersects(extent) 
```

Определяет, пересекает ли эта геометрия указанный охват.

**Parameters:**

| Параметр | Тип | Описание |
| :- | :- | :- |
| extent | [Extent](/psd/python-net/aspose.gis/extent) | Охват. |

**Returns**

| Тип | Описание |
| :- | :- |
| bool | <see langword="true" /> если эта геометрия пересекает область; <see langword="false" /> иначе. |


### Method: intersects(other) {#intersects_other_29}


```
 intersects(other) 
```

Определяет, пересекаются ли эта геометрия и указанная геометрия.

**Parameters:**

| Параметр | Тип | Описание |
| :- | :- | :- |
| other | [IGeometry](/psd/python-net/aspose.gis.geometries/igeometry) | Геометрия. |

**Returns**

| Тип | Описание |
| :- | :- |
| bool | <see langword="true" /> если эта геометрия "пространственно пересекает" другую геометрию. <see langword="false" /> иначе. |


### Method: overlaps(other) {#overlaps_other_30}


```
 overlaps(other) 
```

Определяет, перекрывается ли эта геометрия с указанной геометрией.

**Parameters:**

| Параметр | Тип | Описание |
| :- | :- | :- |
| other | [IGeometry](/psd/python-net/aspose.gis.geometries/igeometry) | Геометрия. |

**Returns**

| Тип | Описание |
| :- | :- |
| bool | <see langword="true" /> если эта геометрия "пространственно перекрывает" другую геометрию. <see langword="false" /> иначе. |


### Method: relate(other, intersection_pattern_matrix) {#relate_other_intersection_pattern_matrix_31}


```
 relate(other, intersection_pattern_matrix) 
```

Определяет, соответствует ли матрица пересечения DE-9IM этой геометрии и указанной геометрии предоставленному шаблону.

**Parameters:**

| Параметр | Тип | Описание |
| :- | :- | :- |
| other | [IGeometry](/psd/python-net/aspose.gis.geometries/igeometry) | Геометрия. |
| intersection_pattern_matrix | string | Шаблон для сопоставления.<br/>            Это должна быть строка длиной 9 символов.<br/>            Каждый символ строки представляет ожидаемое измерение пересечения:<br/>            <ul><br/>            <li>символ 0 – между внутренними областями геометрий.</li><br/>            <li>символ 1 – между внутренней областью этой геометрии и границей другой геометрии.</li><br/>            <li>символ 2 – между внутренней областью этой геометрии и внешней областью другой геометрии.</li><br/>            <li>символ 3 – между границей этой геометрии и внутренней областью другой геометрии.</li><br/>            <li>символ 4 – между границами геометрий.</li><br/>            <li>символ 5 – между границей этой геометрии и внешней областью другой геометрии.</li><br/>            <li>символ 6 – между внешней областью этой геометрии и внутренней областью другой геометрии.</li><br/>            <li>символ 7 – между внешней областью этой геометрии и границей другой геометрии.</li><br/>            <li>символ 8 – между внешними областями геометрий.</li><br/>            </ul><br/>            Возможные значения каждого символа:<br/>            <ul><br/>            <li>* – любое значение;</li><br/>            <li>F – отсутствие пересечения;</li><br/>            <li>T – любое пересечение;</li><br/>            <li>0 – точечное пересечение (например, общая точка);</li><br/>            <li>1 – линейное пересечение (например, общий отрезок линии);</li><br/>            <li>2 – площадное пересечение (например, общая часть полигона);</li><br/>            </ul><br/>            Например, шаблон пересечения "F0*******" означает, что не должно быть пересечения между внутренними областями геометрий,<br/>            а пересечение границ геометрий должно быть точкой.<br/>            См. спецификацию OpenGIS Simple Features для получения более подробной информации о шаблонах матрицы пересечения. |

**Returns**

| Тип | Описание |
| :- | :- |
| bool | <see langword="true" /> если эта матрица пересечения соответствует шаблону; <see langword="false" /> иначе. |


### Method: replace_polygons_by_lines() {#replace_polygons_by_lines__32}


```
 replace_polygons_by_lines() 
```

Получает полигоны, представленные в виде линий этой геометрии.

**Returns**

| Тип | Описание |
| :- | :- |
| [IGeometry](/psd/python-net/aspose.gis.geometries/igeometry) | Геометрия, не содержащая полигональных геометрий. Применяются следующие преобразования:<br/>            <ul><br/>            <li> [GeometryType.POLYGON](/psd/python-net/aspose.gis.geometries/geometrytype/) преобразуются в линейные<br/>            (преобразуются в [GeometryType.LINE_STRING](/psd/python-net/aspose.gis.geometries/geometrytype/))</li><br/>            <li>[GeometryType.MULTI_POLYGON](/psd/python-net/aspose.gis.geometries/geometrytype/) объединяются в [GeometryType.MULTI_LINE_STRING](/psd/python-net/aspose.gis.geometries/geometrytype/)</li><br/>            </ul> |


### Method: round_m(digits) {#round_m_digits_33}


```
 round_m(digits) 
```

Округляет координату M до указанного количества знаков после запятой.

**Parameters:**

| Параметр | Тип | Описание |
| :- | :- | :- |
| цифры | int | Количество знаков после запятой. |

### Method: round_xy(digits) {#round_xy_digits_34}


```
 round_xy(digits) 
```

Округляет координаты X и Y до указанного количества знаков после запятой.

**Parameters:**

| Параметр | Тип | Описание |
| :- | :- | :- |
| цифры | int | Количество знаков после запятой. |

### Method: round_z(digits) {#round_z_digits_35}


```
 round_z(digits) 
```

Округляет координату Z до указанного количества знаков после запятой.

**Parameters:**

| Параметр | Тип | Описание |
| :- | :- | :- |
| цифры | int | Количество знаков после запятой. |

### Method: spatially_contains(other) {#spatially_contains_other_36}


```
 spatially_contains(other) 
```

Определяет, содержит ли эта геометрия указанную геометрию в пространстве.

**Parameters:**

| Параметр | Тип | Описание |
| :- | :- | :- |
| other | [IGeometry](/psd/python-net/aspose.gis.geometries/igeometry) | Геометрия. |

**Returns**

| Тип | Описание |
| :- | :- |
| bool | <see langword="true" /> если эта геометрия "пространственно содержит" другую геометрию. <see langword="false" /> иначе. |


### Method: spatially_equals(other) {#spatially_equals_other_37}


```
 spatially_equals(other) 
```

Определяет, равна ли эта геометрия указанной геометрии в пространственном отношении.

**Parameters:**

| Параметр | Тип | Описание |
| :- | :- | :- |
| other | [IGeometry](/psd/python-net/aspose.gis.geometries/igeometry) | Геометрия. |

**Returns**

| Тип | Описание |
| :- | :- |
| bool | <see langword="true" /> если эта геометрия "пространственно равна" указанной геометрии. <see langword="false" /> иначе. |


### Method: sym_difference(other) {#sym_difference_other_38}


```
 sym_difference(other) 
```

Создаёт симметричную разность между этой геометрией и указанной геометрией.

**Parameters:**

| Параметр | Тип | Описание |
| :- | :- | :- |
| other | [IGeometry](/psd/python-net/aspose.gis.geometries/igeometry) | Геометрия, с которой вычисляется симметричная разность. |

**Returns**

| Тип | Описание |
| :- | :- |
| [IGeometry](/psd/python-net/aspose.gis.geometries/igeometry) | Геометрия, представляющая симметричную разность этой геометрии и аргумента. Результирующая геометрия содержит<br/>            набор точек, присутствующих в одной из геометрий, но не в обеих. |


### Method: to_editable() {#to_editable__39}


```
 to_editable() 
```

Получает редактируемую копию этой геометрии.

**Returns**

| Тип | Описание |
| :- | :- |
| [CompoundCurve](/psd/python-net/aspose.gis.geometries/compoundcurve) | Редактируемая копия этой геометрии. |


### Method: to_linear_geometry() {#to_linear_geometry__40}


```
 to_linear_geometry() 
```

Получает приближённую или эквивалентную некриволинейную версию этой геометрии, используя значение <c>tolerance</c> по умолчанию.

**Returns**

| Тип | Описание |
| :- | :- |
| [ILineString](/psd/python-net/aspose.gis.geometries/ilinestring) | [ILineString](/psd/python-net/aspose.gis.geometries/ilinestring/) который приближает или эквивалентен этой кривой.<br/> Это эквивалент <DOM Element: class at 0x2a1791540d0>.ICurve.to_linear_geometry()(float) с<br/> значением по умолчанию <c>tolerance</c>. Значение <c>tolerance</c> по умолчанию зависит от [SpatialReferenceSystem](/psd/python-net/aspose.gis.spatialreferencing/spatialreferencesystem/)<br/> этой геометрии:<br/> <ul><br/> <li> Для проецируемой СРС допускается 0.001 метра (в единицах СРС) </li><br/> <li> Для географической СРС допускается <c>1e-5</c> градусов (в единицах СРС) </li><br/> <li> Для неизвестной СРС допускается <c>1e-5</c> </li><br/> </ul><br/> Для получения более подробной информации о применяемых преобразованиях см. спецификацию <DOM Element: class at 0x2a1791540d0>.ICurve.to_linear_geometry()(float). |


### Method: to_linear_geometry(tolerance) {#to_linear_geometry_tolerance_41}


```
 to_linear_geometry(tolerance) 
```

Получает приближённую или эквивалентную некриволинейную версию этой геометрии, используя указанное значение <c>tolerance</c>.

**Parameters:**

| Параметр | Тип | Описание |
| :- | :- | :- |
| допуск | double | Значение <c>tolerance</c>, которое следует использовать. Результат гарантировано будет находиться на расстоянии менее <c>tolerance</c> от<br/> изогнутой геометрии, если только количество точек, необходимых для линеаризации геометрии, не превысит максимально допустимое количество на квадрант,<br/> в настоящее время равное 10000 точек. |

**Returns**

| Тип | Описание |
| :- | :- |
| [ILineString](/psd/python-net/aspose.gis.geometries/ilinestring) | [ILineString](/psd/python-net/aspose.gis.geometries/ilinestring/) который приближает или эквивалентен этой кривой:<br/> <ul><br/> Если этот объект является [ILineString](/psd/python-net/aspose.gis.geometries/ilinestring/) сам, результат эквивалентен этому объекту<br/> Если этот объект является [ICircularString](/psd/python-net/aspose.gis.geometries/icircularstring/) результат — линейзация круговой строки с указанным <paramref name="tolerance" /><br/> Если этот объект является [ICompoundCurve](/psd/python-net/aspose.gis.geometries/icompoundcurve/) — все кривые из него линейзируются и затем объединяются в [ILineString](/psd/python-net/aspose.gis.geometries/ilinestring/)<br/> </ul> |


### Method: to_svg(extent) {#to_svg_extent_42}


```
 to_svg(extent) 
```

Переводит эту геометрию в представление Svg.

**Parameters:**

| Параметр | Тип | Описание |
| :- | :- | :- |
| extent | [Extent](/psd/python-net/aspose.gis/extent) | Охват для преобразования этой геометрии в SVG |

**Returns**

| Тип | Описание |
| :- | :- |
| string | SVG-представление. |


### Method: touches(other) {#touches_other_43}


```
 touches(other) 
```

Определяет, соприкасаются ли эта геометрия и указанная геометрия.

**Parameters:**

| Параметр | Тип | Описание |
| :- | :- | :- |
| other | [IGeometry](/psd/python-net/aspose.gis.geometries/igeometry) | Геометрия. |

**Returns**

| Тип | Описание |
| :- | :- |
| bool | <see langword=\"true\" /> если эта геометрия \"пространственно касается\" другой геометрии. <see langword=\"false\" /> иначе. |


### Method: union(other) {#union_other_44}


```
 union(other) 
```

Объединяет эту геометрию и указанную геометрию.

**Parameters:**

| Параметр | Тип | Описание |
| :- | :- | :- |
| other | [IGeometry](/psd/python-net/aspose.gis.geometries/igeometry) | Геометрия для объединения. |

**Returns**

| Тип | Описание |
| :- | :- |
| [IGeometry](/psd/python-net/aspose.gis.geometries/igeometry) | Геометрия, представляющая объединение этой геометрии и аргумента. Результирующая геометрия содержит<br/> набор точек, присутствующих в этой геометрии или в аргументе. |


### Method: union(other) {#union_other_45}


```
 union(other) 
```

Объединяет эту геометрию и указанную геометрию.

**Parameters:**

| Параметр | Тип | Описание |
| :- | :- | :- |
| other | [IGeometry[]](/psd/python-net/aspose.gis.geometries/igeometry) | Геометрия для объединения. |

**Returns**

| Тип | Описание |
| :- | :- |
| [IGeometry](/psd/python-net/aspose.gis.geometries/igeometry) | Геометрия, представляющая объединение этой геометрии и аргумента. Результирующая геометрия содержит<br/> набор точек, присутствующих в этой геометрии или в аргументе. |


### Method: within(extent) {#within_extent_46}


```
 within(extent) 
```

Определяет, находится ли эта геометрия внутри указанного охвата.

**Parameters:**

| Параметр | Тип | Описание |
| :- | :- | :- |
| extent | [Extent](/psd/python-net/aspose.gis/extent) | Охват. |

**Returns**

| Тип | Описание |
| :- | :- |
| bool | <see langword=\"true\" /> если эта геометрия находится в пределах охвата; <see langword=\"false\" /> иначе. |


### Method: within(other) {#within_other_47}


```
 within(other) 
```

Определяет, находится ли эта геометрия внутри указанной геометрии.

**Parameters:**

| Параметр | Тип | Описание |
| :- | :- | :- |
| other | [IGeometry](/psd/python-net/aspose.gis.geometries/igeometry) | Геометрия. |

**Returns**

| Тип | Описание |
| :- | :- |
| bool | <see langword=\"true\" /> если эта геометрия \"пространственно находится внутри\" другой геометрии. <see langword=\"false\" /> иначе. |


