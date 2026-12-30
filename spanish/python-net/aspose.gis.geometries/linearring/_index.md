---
title: "Clase LinearRing"
type: docs
weight: 240
url: /es/python-net/aspose.gis.geometries/linearring/
---

**Summary:** A [LinearRing](/psd/python-net/aspose.gis.geometries/linearring/) is a [LineString](/psd/python-net/aspose.gis.geometries/linestring/) that is both closed and simple.

**Module:** [aspose.gis.geometries](/psd/python-net/aspose.gis.geometries/)

**Full Name:** aspose.gis.geometries.LinearRing

**Inheritance:** IGeometry, ICurve, ILineString, ILinearRing, LineString

**Aspose.PSD Version:** 25.9.0

## **Constructors**
| **Name** | **Description** |
| :- | :- |
| [LinearRing()](#LinearRing__1) | Inicializa una nueva instancia de la clase [LinearRing](/psd/python-net/aspose.gis.geometries/linearring/). |
| [LinearRing(collection)](#LinearRing_collection_2) | Inicializa una nueva instancia de la clase [LinearRing](/psd/python-net/aspose.gis.geometries/linearring/). |
| [LinearRing(other)](#LinearRing_other_3) | Inicializa una nueva instancia de la clase [LinearRing](/psd/python-net/aspose.gis.geometries/linearring/). |
## **Properties**
| **Name** | **Type** | **Access** | **Description** |
| :- | :- | :- | :- |
| coordinate_dimension | int | r | Obtiene el número de dimensiones de coordenadas para este [Geometry](/psd/python-net/aspose.gis.geometries/geometry/). |
| dimension | [GeometryDimension](/psd/python-net/aspose.gis.geometries/geometrydimension) | r | Obtiene la dimensión topológica de este [IGeometry](/psd/python-net/aspose.gis.geometries/igeometry/).<br/>            Si la dimensión es desconocida (p.ej., para una GEOMETRYCOLLECTION vacía) se devuelve [GeometryDimension.POINT](/psd/python-net/aspose.gis.geometries/geometrydimension/) |
| end_point | [IPoint](/psd/python-net/aspose.gis.geometries/ipoint) | r | Devuelve una copia del punto final de la curva. |
| geometry_type | [GeometryType](/psd/python-net/aspose.gis.geometries/geometrytype) | r | Obtiene el tipo de la geometría. |
| has_curve_geometry | bool | r | Obtiene un valor que indica si esta geometría es o contiene geometría curva (no lineal). |
| has_m | bool | r/w | Obtiene un valor que indica si esta instancia tiene coordenada M. |
| has_z | bool | r/w | Obtiene un valor que indica si esta instancia tiene coordenada Z. |
| is_closed | bool | r | Obtiene un valor que indica si una curva está cerrada.<br/>            Una curva está cerrada si su punto inicial es igual a su punto final. |
| is_empty | bool | r | Obtiene un valor que indica si esta instancia está vacía. |
| is_simple | bool | r | Obtiene un valor que indica si esta instancia es simple desde el punto de vista de SFA. |
| is_valid | bool | r | Obtiene un valor que indica si esta instancia es válida. |
| null [static] | [IGeometry](/psd/python-net/aspose.gis.geometries/igeometry) | r | Obtiene una instancia de geometría nula. |
| spatial_reference_system | [SpatialReferenceSystem](/psd/python-net/aspose.gis.spatialreferencing/spatialreferencesystem/) | r/w | Obtiene el SpatialReferenceSystem de esta instancia.<br/>            Esta propiedad puede ser <see langword=\"null\" />, si el SpatialReferenceSystem no está establecido.<br/>            Asignar un nuevo SpatialReferenceSystem no realizará ninguna transformación de coordenadas, solo cambiará la referencia. |
| start_point | [IPoint](/psd/python-net/aspose.gis.geometries/ipoint) | r | Devuelve una copia del punto de inicio de la curva. |
## **Methods**
| **Name** | **Description** |
| :- | :- |
| [add_point(point)](#add_point_point_1) | Agrega un punto al final de la línea. |
| [add_point(x, y)](#add_point_x_y_2) | Agrega un punto al final de la línea. |
| [add_point(x, y, z)](#add_point_x_y_z_3) | Agrega un punto al final de la línea. |
| [add_point(x, y, z, m)](#add_point_x_y_z_m_4) | Agrega un punto al final de la línea. |
| [as_binary()](#as_binary__5) | Traduce esta geometría a su representación Well-Known Binary. |
| [as_binary(variant)](#as_binary_variant_6) | Traduce esta geometría a su representación Well-Known Binary. |
| [as_image(output_path, width, height, renderer, symbolizer)](#as_image_output_path_width_height_renderer_symbolizer_7) | Exporta esta geometría a una representación de imagen. |
| [as_image(output_path, width, height, renderer, symbolizer)](#as_image_output_path_width_height_renderer_symbolizer_8) | Exporta esta geometría a una representación de imagen. |
| [as_image(width, height, renderer, symbolizer)](#as_image_width_height_renderer_symbolizer_9) | Exporta esta geometría a una representación de imagen. |
| [as_text()](#as_text__10) | Traduce esta geometría a su representación Well-Known Text. |
| [as_text(variant)](#as_text_variant_11) | Traduce esta geometría a su representación Well-Known Text. |
| [as_text(variant, format)](#as_text_variant_format_12) | Traduce esta geometría a su representación Well-Known Text. |
| [clone()](#clone__13) | Clona esta instancia. |
| [covered_by(other)](#covered_by_other_14) | Determina si esta geometría está cubierta por una geometría especificada. |
| [covers(other)](#covers_other_15) | Determina si esta geometría cubre una geometría especificada. |
| [crosses(other)](#crosses_other_16) | Determina si esta geometría y una geometría especificada se cruzan. |
| [difference(other)](#difference_other_17) | Resta una geometría especificada de esta geometría. |
| [disjoint(other)](#disjoint_other_18) | Determina si esta geometría está disjunta de una geometría especificada. |
| [from_binary(wkb)](#from_binary_wkb_19) | Crea una geometría a partir de su representación Well-Known Binary. |
| [from_binary(wkb, spatial_reference_system)](#from_binary_wkb_spatial_reference_system_20) | Crea una geometría a partir de su representación Well-Known Binary. |
| [from_text(wkt)](#from_text_wkt_21) | Crea una geometría a partir de su representación Well-Known Text. |
| [from_text(wkt, spatial_reference_system)](#from_text_wkt_spatial_reference_system_22) | Crea una geometría a partir de su representación Well-Known Text. |
| [get_area()](#get_area__23) | Calcula el área de esta geometría. |
| [get_buffer(distance, quadrant_segments)](#get_buffer_distance_quadrant_segments_24) | Calcula una región de buffer alrededor de esta geometría. |
| [get_centroid()](#get_centroid__25) | Calcula el centroide de esta geometría. |
| [get_convex_hull()](#get_convex_hull__26) | Calcula la envolvente convexa de esta geometría. |
| [get_distance_to(other)](#get_distance_to_other_27) | Calcula la distancia mínima entre esta geometría y una geometría especificada. |
| [get_extent()](#get_extent__28) | Calcula y devuelve una extensión delimitadora de esta geometría. |
| [get_length()](#get_length__29) | Calcula la longitud de esta geometría. |
| [intersection(other)](#intersection_other_30) | Construye una intersección entre esta geometría y una geometría especificada. |
| [intersects(extent)](#intersects_extent_31) | Determina si esta geometría intersecta una extensión especificada. |
| [intersects(other)](#intersects_other_32) | Determina si esta geometría y una geometría especificada intersectan. |
| [is_clockwise()](#is_clockwise__33) | Determina si el anillo tiene un enrollado horario. |
| [overlaps(other)](#overlaps_other_34) | Determina si esta geometría se superpone con una geometría especificada. |
| [relate(other, intersection_pattern_matrix)](#relate_other_intersection_pattern_matrix_35) | Determina si la matriz de intersección DE-9IM de esta geometría y una geometría especificada coincide con el patrón proporcionado. |
| [replace_polygons_by_lines()](#replace_polygons_by_lines__36) | Obtiene los polígonos representados como líneas de esta geometría. |
| reverse() | Invierte el orden de los puntos en este [LineString](/psd/python-net/aspose.gis.geometries/linestring/). |
| [round_m(digits)](#round_m_digits_37) | Redondea la coordenada M a un número especificado de dígitos fraccionarios. |
| [round_xy(digits)](#round_xy_digits_38) | Redondea las coordenadas X e Y a un número especificado de dígitos fraccionarios. |
| [round_z(digits)](#round_z_digits_39) | Redondea la coordenada Z a un número especificado de dígitos fraccionarios. |
| set_empty() | Hace que esta [Geometry](/psd/python-net/aspose.gis.geometries/geometry/) esté vacía. |
| [spatially_contains(other)](#spatially_contains_other_40) | Determina si esta geometría contiene espacialmente una geometría especificada. |
| [spatially_equals(other)](#spatially_equals_other_41) | Determina si esta geometría es espacialmente igual a una geometría especificada. |
| [sym_difference(other)](#sym_difference_other_42) | Construye una diferencia simétrica entre esta geometría y una geometría especificada. |
| [to_editable()](#to_editable__43) | Obtiene una copia editable de esta geometría. |
| [to_linear_geometry()](#to_linear_geometry__44) | Obtiene una versión aproximada o equivalente sin curvas de esta geometría usando la <c>tolerance</c> predeterminada. |
| [to_linear_geometry(tolerance)](#to_linear_geometry_tolerance_45) | Obtiene una versión aproximada o equivalente sin curvas de esta geometría usando la <c>tolerance</c> especificada. |
| [to_svg(extent)](#to_svg_extent_46) | Traduce esta geometría a representación Svg. |
| [touches(other)](#touches_other_47) | Determina si esta geometría y una geometría especificada se tocan. |
| [union(other)](#union_other_48) | Une esta geometría y una geometría especificada. |
| [union(other)](#union_other_49) | Une esta geometría y una geometría especificada. |
| [within(extent)](#within_extent_50) | Determina si esta geometría está dentro de una extensión especificada. |
| [within(other)](#within_other_51) | Determina si esta geometría está dentro de una geometría especificada. |


### Constructor: LinearRing() {#LinearRing__1}


```
 LinearRing() 
```

Inicializa una nueva instancia de la clase [LinearRing](/psd/python-net/aspose.gis.geometries/linearring/).

### Constructor: LinearRing(collection) {#LinearRing_collection_2}


```
 LinearRing(collection) 
```

Inicializa una nueva instancia de la clase [LinearRing](/psd/python-net/aspose.gis.geometries/linearring/).

**Parameters:**

| Parámetro | Tipo | Descripción |
| :- | :- | :- |
| colección | System.Collections.Generic.IEnumerable<IPoint> | La colección de puntos. |

### Constructor: LinearRing(other) {#LinearRing_other_3}


```
 LinearRing(other) 
```

Inicializa una nueva instancia de la clase [LinearRing](/psd/python-net/aspose.gis.geometries/linearring/).

**Parameters:**

| Parámetro | Tipo | Descripción |
| :- | :- | :- |
| other | [ILineString](/psd/python-net/aspose.gis.geometries/ilinestring) | La otra línea de la cual copiar datos. |

### Method: add_point(point) {#add_point_point_1}


```
 add_point(point) 
```

Agrega un punto al final de la línea.

**Parameters:**

| Parámetro | Tipo | Descripción |
| :- | :- | :- |
| point | [IPoint](/psd/python-net/aspose.gis.geometries/ipoint) | El punto a agregar. |

### Method: add_point(x, y) {#add_point_x_y_2}


```
 add_point(x, y) 
```

Agrega un punto al final de la línea.

**Parameters:**

| Parámetro | Tipo | Descripción |
| :- | :- | :- |
| x | double | El valor para la coordenada X. |
| y | double | El valor para la coordenada Y. |

### Method: add_point(x, y, z) {#add_point_x_y_z_3}


```
 add_point(x, y, z) 
```

Agrega un punto al final de la línea.

**Parameters:**

| Parámetro | Tipo | Descripción |
| :- | :- | :- |
| x | double | El valor para la coordenada X. |
| y | double | El valor para la coordenada Y. |
| z | double | El valor para la coordenada Z. |

### Method: add_point(x, y, z, m) {#add_point_x_y_z_m_4}


```
 add_point(x, y, z, m) 
```

Agrega un punto al final de la línea.

**Parameters:**

| Parámetro | Tipo | Descripción |
| :- | :- | :- |
| x | double | El valor para la coordenada X. |
| y | double | El valor para la coordenada Y. |
| z | double | El valor para la coordenada Z. |
| m | double | El valor para la coordenada M. |

### Method: as_binary() {#as_binary__5}


```
 as_binary() 
```

Traduce esta geometría a su representación Well-Known Binary.

**Returns**

| Tipo | Descripción |
| :- | :- |
| byte | Representación Well-Known Binary de esta geometría. |


### Method: as_binary(variant) {#as_binary_variant_6}


```
 as_binary(variant) 
```

Traduce esta geometría a su representación Well-Known Binary.

**Parameters:**

| Parámetro | Tipo | Descripción |
| :- | :- | :- |
| variant | [WkbVariant](/psd/python-net/aspose.gis.geometries/wkbvariant) | Variante Well-Known Binary a usar. |

**Returns**

| Tipo | Descripción |
| :- | :- |
| byte | Representación Well-Known Binary de esta geometría. |


### Method: as_image(output_path, width, height, renderer, symbolizer) {#as_image_output_path_width_height_renderer_symbolizer_7}


```
 as_image(output_path, width, height, renderer, symbolizer) 
```

Exporta esta geometría a una representación de imagen.

**Parameters:**

| Parámetro | Tipo | Descripción |
| :- | :- | :- |
| output_path | [AbstractPath](/psd/python-net/aspose.gis/abstractpath) | Ruta a la imagen de salida. |
| width | [Measurement](/psd/python-net/aspose.gis.rendering/measurement/) | Ancho del mapa. |
| height | [Measurement](/psd/python-net/aspose.gis.rendering/measurement/) | Altura del mapa. |
| renderer | [Renderer](/psd/python-net/aspose.gis.rendering/renderer/) | Renderizador a usar. |
| symbolizer | [VectorSymbolizer](/psd/python-net/aspose.gis.rendering.symbolizers/vectorsymbolizer/) | Un simbolizador a usar para renderizar. Si <see langword=\"null\" />, se usa el simbolizador predeterminado. |

### Method: as_image(output_path, width, height, renderer, symbolizer) {#as_image_output_path_width_height_renderer_symbolizer_8}


```
 as_image(output_path, width, height, renderer, symbolizer) 
```

Exporta esta geometría a una representación de imagen.

**Parameters:**

| Parámetro | Tipo | Descripción |
| :- | :- | :- |
| output_path | string | Ruta a la imagen de salida. |
| width | [Measurement](/psd/python-net/aspose.gis.rendering/measurement/) | Ancho del mapa. |
| height | [Measurement](/psd/python-net/aspose.gis.rendering/measurement/) | Altura del mapa. |
| renderer | [Renderer](/psd/python-net/aspose.gis.rendering/renderer/) | Renderizador a usar. |
| symbolizer | [VectorSymbolizer](/psd/python-net/aspose.gis.rendering.symbolizers/vectorsymbolizer/) | Un simbolizador a usar para renderizar. Si <see langword=\"null\" />, se usa el simbolizador predeterminado. |

### Method: as_image(width, height, renderer, symbolizer) {#as_image_width_height_renderer_symbolizer_9}


```
 as_image(width, height, renderer, symbolizer) 
```

Exporta esta geometría a una representación de imagen.

**Parameters:**

| Parámetro | Tipo | Descripción |
| :- | :- | :- |
| width | [Measurement](/psd/python-net/aspose.gis.rendering/measurement/) | Ancho del mapa. |
| height | [Measurement](/psd/python-net/aspose.gis.rendering/measurement/) | Altura del mapa. |
| renderer | [Renderer](/psd/python-net/aspose.gis.rendering/renderer/) | Renderizador a usar. |
| symbolizer | [VectorSymbolizer](/psd/python-net/aspose.gis.rendering.symbolizers/vectorsymbolizer/) | Un simbolizador a usar para renderizar. Si <see langword=\"null\" />, se usa el simbolizador predeterminado. |

**Returns**

| Tipo | Descripción |
| :- | :- |
| _io.BufferedRandom | La imagen como flujo |


### Method: as_text() {#as_text__10}


```
 as_text() 
```

Traduce esta geometría a su representación Well-Known Text.

**Returns**

| Tipo | Descripción |
| :- | :- |
| string | Representación Well-Known Text de esta geometría. |


### Method: as_text(variant) {#as_text_variant_11}


```
 as_text(variant) 
```

Traduce esta geometría a su representación Well-Known Text.

**Parameters:**

| Parámetro | Tipo | Descripción |
| :- | :- | :- |
| variant | [WktVariant](/psd/python-net/aspose.gis.geometries/wktvariant) | Variante Well-Known Text a usar. |

**Returns**

| Tipo | Descripción |
| :- | :- |
| string | Representación Well-Known Text de esta geometría. |


### Method: as_text(variant, format) {#as_text_variant_format_12}


```
 as_text(variant, format) 
```

Traduce esta geometría a su representación Well-Known Text.

**Parameters:**

| Parámetro | Tipo | Descripción |
| :- | :- | :- |
| variant | [WktVariant](/psd/python-net/aspose.gis.geometries/wktvariant) | Variante Well-Known Text a usar. |
| format | [NumericFormat](/psd/python-net/aspose.gis/numericformat) | Formato de coordenadas para conversión a cadena. Consulte el [NumericFormat](/psd/python-net/aspose.gis/numericformat/) para obtenerlo. |

**Returns**

| Tipo | Descripción |
| :- | :- |
| string | Representación Well-Known Text de esta geometría. |


### Method: clone() {#clone__13}


```
 clone() 
```

Clona esta instancia.

**Returns**

| Tipo | Descripción |
| :- | :- |
| [Geometry](/psd/python-net/aspose.gis.geometries/geometry) | El clon de esta instancia |


### Method: covered_by(other) {#covered_by_other_14}


```
 covered_by(other) 
```

Determina si esta geometría está cubierta por una geometría especificada.

**Parameters:**

| Parámetro | Tipo | Descripción |
| :- | :- | :- |
| other | [IGeometry](/psd/python-net/aspose.gis.geometries/igeometry) | Una geometría. |

**Returns**

| Tipo | Descripción |
| :- | :- |
| bool | <see langword=\"true\" /> si esta geometría está \"spatially covered by\" otra geometría. <see langword=\"false\" /> de lo contrario. |


### Method: covers(other) {#covers_other_15}


```
 covers(other) 
```

Determina si esta geometría cubre una geometría especificada.

**Parameters:**

| Parámetro | Tipo | Descripción |
| :- | :- | :- |
| other | [IGeometry](/psd/python-net/aspose.gis.geometries/igeometry) | Una geometría. |

**Returns**

| Tipo | Descripción |
| :- | :- |
| bool | <see langword=\"true\" /> si esta geometría \"spatially covers\" otra geometría. <see langword=\"false\" /> de lo contrario. |


### Method: crosses(other) {#crosses_other_16}


```
 crosses(other) 
```

Determina si esta geometría y una geometría especificada se cruzan.

**Parameters:**

| Parámetro | Tipo | Descripción |
| :- | :- | :- |
| other | [IGeometry](/psd/python-net/aspose.gis.geometries/igeometry) | Una geometría. |

**Returns**

| Tipo | Descripción |
| :- | :- |
| bool | <see langword=\"true\" /> si esta geometría \"spatially crosses\" otra geometría. <see langword=\"false\" /> de lo contrario. |


### Method: difference(other) {#difference_other_17}


```
 difference(other) 
```

Resta una geometría especificada de esta geometría.

**Parameters:**

| Parámetro | Tipo | Descripción |
| :- | :- | :- |
| other | [IGeometry](/psd/python-net/aspose.gis.geometries/igeometry) | Una geometría para restar. |

**Returns**

| Tipo | Descripción |
| :- | :- |
| [IGeometry](/psd/python-net/aspose.gis.geometries/igeometry) | Una geometría que representa la diferencia de esta geometría y un argumento. La geometría resultante contiene<br/>            el conjunto de puntos que están presentes en esta geometría pero no en el argumento. |


### Method: disjoint(other) {#disjoint_other_18}


```
 disjoint(other) 
```

Determina si esta geometría está disjunta de una geometría especificada.

**Parameters:**

| Parámetro | Tipo | Descripción |
| :- | :- | :- |
| other | [IGeometry](/psd/python-net/aspose.gis.geometries/igeometry) | Una geometría. |

**Returns**

| Tipo | Descripción |
| :- | :- |
| bool | <see langword="true" /> si esta geometría está "espacialmente disjunta" de otra geometría. <see langword="false" /> de lo contrario. |


### Method: from_binary(wkb)  [static] {#from_binary_wkb_19}


```
 from_binary(wkb) 
```

Crea una geometría a partir de su representación Well-Known Binary.

**Parameters:**

| Parámetro | Tipo | Descripción |
| :- | :- | :- |
| wkb | byte | Representación Well-Known Binary de una geometría. |

**Returns**

| Tipo | Descripción |
| :- | :- |
| [IGeometry](/psd/python-net/aspose.gis.geometries/igeometry) | Una geometría representada por el argumento. |


### Method: from_binary(wkb, spatial_reference_system)  [static] {#from_binary_wkb_spatial_reference_system_20}


```
 from_binary(wkb, spatial_reference_system) 
```

Crea una geometría a partir de su representación Well-Known Binary.

**Parameters:**

| Parámetro | Tipo | Descripción |
| :- | :- | :- |
| wkb | byte | Representación Well-Known Binary de una geometría. |
| spatial_reference_system | [SpatialReferenceSystem](/psd/python-net/aspose.gis.spatialreferencing/spatialreferencesystem/) | Sistema de referencia espacial que se asignará a la geometría. |

**Returns**

| Tipo | Descripción |
| :- | :- |
| [IGeometry](/psd/python-net/aspose.gis.geometries/igeometry) | Una geometría representada por el argumento. |


### Method: from_text(wkt)  [static] {#from_text_wkt_21}


```
 from_text(wkt) 
```

Crea una geometría a partir de su representación Well-Known Text.

**Parameters:**

| Parámetro | Tipo | Descripción |
| :- | :- | :- |
| wkt | string | Representación Well-Known Text de una geometría. |

**Returns**

| Tipo | Descripción |
| :- | :- |
| [IGeometry](/psd/python-net/aspose.gis.geometries/igeometry) | Una geometría representada por el argumento. |


### Method: from_text(wkt, spatial_reference_system)  [static] {#from_text_wkt_spatial_reference_system_22}


```
 from_text(wkt, spatial_reference_system) 
```

Crea una geometría a partir de su representación Well-Known Text.

**Parameters:**

| Parámetro | Tipo | Descripción |
| :- | :- | :- |
| wkt | string | Representación Well-Known Text de una geometría. |
| spatial_reference_system | [SpatialReferenceSystem](/psd/python-net/aspose.gis.spatialreferencing/spatialreferencesystem/) | Sistema de referencia espacial que se asignará a la geometría. |

**Returns**

| Tipo | Descripción |
| :- | :- |
| [IGeometry](/psd/python-net/aspose.gis.geometries/igeometry) | Una geometría representada por el argumento. |


### Method: get_area() {#get_area__23}


```
 get_area() 
```

Calcula el área de esta geometría.

**Returns**

| Tipo | Descripción |
| :- | :- |
| double | El área de esta geometría.<br/>            Suma de áreas de los elementos de esta geometría si esta geometría es una [GeometryCollection](/psd/python-net/aspose.gis.geometries/geometrycollection/). |


### Method: get_buffer(distance, quadrant_segments) {#get_buffer_distance_quadrant_segments_24}


```
 get_buffer(distance, quadrant_segments) 
```

Calcula una región de buffer alrededor de esta geometría.

**Parameters:**

| Parámetro | Tipo | Descripción |
| :- | :- | :- |
| distancia | double | El ancho de la región de buffer (en unidades de referencia espacial). |
| quadrant_segments | int | Número de segmentos utilizados para aproximar una curvatura de 90 grados.<br/>            Cuanto mayor sea este número, mejor será la aproximación de las curvas.<br/>            El valor predeterminado es 30. |

**Returns**

| Tipo | Descripción |
| :- | :- |
| [IGeometry](/psd/python-net/aspose.gis.geometries/igeometry) | Una geometría que representa todos los puntos que están dentro de una distancia especificada de<br/>            esta geometría.<br/>            El tipo de resultado es [Geometry.null](/psd/python-net/aspose.gis.geometries/geometry/), [IPolygon](/psd/python-net/aspose.gis.geometries/ipolygon/) o [IMultiPolygon](/psd/python-net/aspose.gis.geometries/imultipolygon/). |


### Method: get_centroid() {#get_centroid__25}


```
 get_centroid() 
```

Calcula el centroide de esta geometría.

**Returns**

| Tipo | Descripción |
| :- | :- |
| [IPoint](/psd/python-net/aspose.gis.geometries/ipoint) | El centroide de esta geometría. Si esta geometría está vacía se devuelve un punto vacío.<br/>            El centroide es igual al centroide de las geometrías de mayor dimensión en esta geometría<br/>            (p. ej., si la geometría contiene tanto puntos como líneas, solo las líneas contribuyen al centroide). |


### Method: get_convex_hull() {#get_convex_hull__26}


```
 get_convex_hull() 
```

Calcula la envolvente convexa de esta geometría.

**Returns**

| Tipo | Descripción |
| :- | :- |
| [IGeometry](/psd/python-net/aspose.gis.geometries/igeometry) | Una geometría que representa la envolvente convexa de esta geometría.<br/>            Si esta geometría no tiene puntos, el resultado es [Geometry.null](/psd/python-net/aspose.gis.geometries/geometry/).<br/>            Si esta geometría tiene solo un punto, el resultado es ese punto.<br/>            Si esta geometría tiene solo dos puntos, el resultado es [ILineString](/psd/python-net/aspose.gis.geometries/ilinestring/) con los puntos.<br/>            Si esta geometría tiene tres o más puntos, el resultado es [ILinearRing](/psd/python-net/aspose.gis.geometries/ilinearring/) que representa una envolvente convexa<br/>            alrededor de todos los puntos de la geometría. |


### Method: get_distance_to(other) {#get_distance_to_other_27}


```
 get_distance_to(other) 
```

Calcula la distancia mínima entre esta geometría y una geometría especificada.

**Parameters:**

| Parámetro | Tipo | Descripción |
| :- | :- | :- |
| other | [IGeometry](/psd/python-net/aspose.gis.geometries/igeometry) | Una geometría para encontrar la distancia. |

**Returns**

| Tipo | Descripción |
| :- | :- |
| double | Si ambas geometrías no son [IGeometry.is_empty](/psd/python-net/aspose.gis.geometries/igeometry/) - una distancia entre los puntos más cercanos de las geometrías.<br/>            Si al menos una geometría está vacía se devuelve -1. |


### Method: get_extent() {#get_extent__28}


```
 get_extent() 
```

Calcula y devuelve una extensión delimitadora de esta geometría.

**Returns**

| Tipo | Descripción |
| :- | :- |
| [Extent](/psd/python-net/aspose.gis/extent) | Una extensión delimitadora de esta geometría. |


### Method: get_length() {#get_length__29}


```
 get_length() 
```

Calcula la longitud de esta geometría.

**Returns**

| Tipo | Descripción |
| :- | :- |
| double | La longitud de esta geometría.<br/>            Perímetro si se trata de un [Polygon](/psd/python-net/aspose.gis.geometries/polygon/).<br/>            Suma de longitudes de los elementos de esta geometría si esta geometría es una [GeometryCollection](/psd/python-net/aspose.gis.geometries/geometrycollection/). |


### Method: intersection(other) {#intersection_other_30}


```
 intersection(other) 
```

Construye una intersección entre esta geometría y una geometría especificada.

**Parameters:**

| Parámetro | Tipo | Descripción |
| :- | :- | :- |
| other | [IGeometry](/psd/python-net/aspose.gis.geometries/igeometry) | Una geometría con la que calcular la intersección. |

**Returns**

| Tipo | Descripción |
| :- | :- |
| [IGeometry](/psd/python-net/aspose.gis.geometries/igeometry) | Una geometría que representa la intersección de esta geometría y un argumento. La geometría resultante contiene<br/>            el conjunto de puntos que están presentes tanto en esta geometría como en el argumento. |


### Method: intersects(extent) {#intersects_extent_31}


```
 intersects(extent) 
```

Determina si esta geometría intersecta una extensión especificada.

**Parameters:**

| Parámetro | Tipo | Descripción |
| :- | :- | :- |
| extent | [Extent](/psd/python-net/aspose.gis/extent) | La extensión. |

**Returns**

| Tipo | Descripción |
| :- | :- |
| bool | <see langword=\"true\" /> si esta geometría intersecta la extensión; <see langword=\"false\" /> de lo contrario. |


### Method: intersects(other) {#intersects_other_32}


```
 intersects(other) 
```

Determina si esta geometría y una geometría especificada intersectan.

**Parameters:**

| Parámetro | Tipo | Descripción |
| :- | :- | :- |
| other | [IGeometry](/psd/python-net/aspose.gis.geometries/igeometry) | Una geometría. |

**Returns**

| Tipo | Descripción |
| :- | :- |
| bool | <see langword=\"true\" /> si esta geometría \"intersecta espacialmente\" otra geometría. <see langword=\"false\" /> de lo contrario. |


### Method: is_clockwise() {#is_clockwise__33}


```
 is_clockwise() 
```

Determina si el anillo tiene un enrollado horario.

**Returns**

| Tipo | Descripción |
| :- | :- |
| bool | <see langword=\"true\" /> si es horario; de lo contrario <see langword=\"false\" />. |


### Method: overlaps(other) {#overlaps_other_34}


```
 overlaps(other) 
```

Determina si esta geometría se superpone con una geometría especificada.

**Parameters:**

| Parámetro | Tipo | Descripción |
| :- | :- | :- |
| other | [IGeometry](/psd/python-net/aspose.gis.geometries/igeometry) | Una geometría. |

**Returns**

| Tipo | Descripción |
| :- | :- |
| bool | <see langword=\"true\" /> si esta geometría \"se superpone espacialmente\" otra geometría. <see langword=\"false\" /> de lo contrario. |


### Method: relate(other, intersection_pattern_matrix) {#relate_other_intersection_pattern_matrix_35}


```
 relate(other, intersection_pattern_matrix) 
```

Determina si la matriz de intersección DE-9IM de esta geometría y una geometría especificada coincide con el patrón proporcionado.

**Parameters:**

| Parámetro | Tipo | Descripción |
| :- | :- | :- |
| other | [IGeometry](/psd/python-net/aspose.gis.geometries/igeometry) | Una geometría. |
| intersection_pattern_matrix | string | Un patrón con el que coincidir.<br/>            Esto debe ser una cadena con longitud igual a 9.<br/>            Cada carácter de la cadena representa la dimensión esperada de una intersección:<br/>            <ul><br/>            <li>carácter 0 - entre los interiores de las geometrías.</li><br/>            <li>carácter 1 - entre el interior de esta geometría y el límite de otra geometría.</li><br/>            <li>carácter 2 - entre el interior de esta geometría y el exterior de otra geometría.</li><br/>            <li>carácter 3 - entre el límite de esta geometría y el interior de otra geometría.</li><br/>            <li>carácter 4 - entre los límites de las geometrías.</li><br/>            <li>carácter 5 - entre el límite de esta geometría y el exterior de otra geometría.</li><br/>            <li>carácter 6 - entre el exterior de esta geometría y el interior de otra geometría.</li><br/>            <li>carácter 7 - entre el exterior de esta geometría y el límite de otra geometría.</li><br/>            <li>carácter 8 - entre los exteriores de las geometrías.</li><br/>            </ul><br/>            Los valores posibles de cada carácter son:<br/>            <ul><br/>            <li>* - cualquier valor;</li><br/>            <li>F - sin intersección;</li><br/>            <li>T - cualquier intersección;</li><br/>            <li>0 - intersección de punto (p.ej., punto compartido);</li><br/>            <li>1 - intersección de línea (p.ej., segmento de línea compartido);</li><br/>            <li>2 - intersección de área (p.ej., parte compartida de polígono);</li><br/>            </ul><br/>            Por ejemplo, un patrón de intersección \"F0*******\" significa que no debe haber intersección entre los interiores de las geometrías<br/>            y la intersección entre los límites de las geometrías debe ser un punto.<br/>            Consulte la especificación OpenGIS Simple Features para más detalles sobre el patrón de la matriz de intersección. |

**Returns**

| Tipo | Descripción |
| :- | :- |
| bool | <see langword=\"true\" /> si esta matriz de intersección coincide con el patrón; <see langword=\"false\" /> de lo contrario. |


### Method: replace_polygons_by_lines() {#replace_polygons_by_lines__36}


```
 replace_polygons_by_lines() 
```

Obtiene los polígonos representados como líneas de esta geometría.

**Returns**

| Tipo | Descripción |
| :- | :- |
| [IGeometry](/psd/python-net/aspose.gis.geometries/igeometry) | Una geometría que no tiene geometrías poligonales. Se aplican las siguientes transformaciones:<br/>            <ul><br/>            <li>Los [GeometryType.POLYGON](/psd/python-net/aspose.gis.geometries/geometrytype/) se linealizan<br/>            (transformados en [GeometryType.LINE_STRING](/psd/python-net/aspose.gis.geometries/geometrytype/))</li><br/>            <li>Los [GeometryType.MULTI_POLYGON](/psd/python-net/aspose.gis.geometries/geometrytype/) se unen en [GeometryType.MULTI_LINE_STRING](/psd/python-net/aspose.gis.geometries/geometrytype/)</li><br/>            </ul> |


### Method: round_m(digits) {#round_m_digits_37}


```
 round_m(digits) 
```

Redondea la coordenada M a un número especificado de dígitos fraccionarios.

**Parameters:**

| Parámetro | Tipo | Descripción |
| :- | :- | :- |
| dígitos | int | Número de dígitos fraccionarios. |

### Method: round_xy(digits) {#round_xy_digits_38}


```
 round_xy(digits) 
```

Redondea las coordenadas X e Y a un número especificado de dígitos fraccionarios.

**Parameters:**

| Parámetro | Tipo | Descripción |
| :- | :- | :- |
| dígitos | int | Número de dígitos fraccionarios. |

### Method: round_z(digits) {#round_z_digits_39}


```
 round_z(digits) 
```

Redondea la coordenada Z a un número especificado de dígitos fraccionarios.

**Parameters:**

| Parámetro | Tipo | Descripción |
| :- | :- | :- |
| dígitos | int | Número de dígitos fraccionarios. |

### Method: spatially_contains(other) {#spatially_contains_other_40}


```
 spatially_contains(other) 
```

Determina si esta geometría contiene espacialmente una geometría especificada.

**Parameters:**

| Parámetro | Tipo | Descripción |
| :- | :- | :- |
| other | [IGeometry](/psd/python-net/aspose.gis.geometries/igeometry) | Una geometría. |

**Returns**

| Tipo | Descripción |
| :- | :- |
| bool | <see langword=\"true\" /> si esta geometría \"contiene espacialmente\" otra geometría. <see langword=\"false\" /> de lo contrario. |


### Method: spatially_equals(other) {#spatially_equals_other_41}


```
 spatially_equals(other) 
```

Determina si esta geometría es espacialmente igual a una geometría especificada.

**Parameters:**

| Parámetro | Tipo | Descripción |
| :- | :- | :- |
| other | [IGeometry](/psd/python-net/aspose.gis.geometries/igeometry) | Una geometría. |

**Returns**

| Tipo | Descripción |
| :- | :- |
| bool | <see langword=\"true\" /> si esta geometría \"es espacialmente igual\" a la geometría especificada. <see langword=\"false\" /> de lo contrario. |


### Method: sym_difference(other) {#sym_difference_other_42}


```
 sym_difference(other) 
```

Construye una diferencia simétrica entre esta geometría y una geometría especificada.

**Parameters:**

| Parámetro | Tipo | Descripción |
| :- | :- | :- |
| other | [IGeometry](/psd/python-net/aspose.gis.geometries/igeometry) | Una geometría con la que calcular la diferencia simétrica. |

**Returns**

| Tipo | Descripción |
| :- | :- |
| [IGeometry](/psd/python-net/aspose.gis.geometries/igeometry) | Una geometría que representa la diferencia simétrica de esta geometría y un argumento. La geometría resultante contiene<br/>            el conjunto de puntos que está presente en una de las geometrías pero no en ambas. |


### Method: to_editable() {#to_editable__43}


```
 to_editable() 
```

Obtiene una copia editable de esta geometría.

**Returns**

| Tipo | Descripción |
| :- | :- |
| [LinearRing](/psd/python-net/aspose.gis.geometries/linearring) | Una copia editable de esta geometría. |


### Method: to_linear_geometry() {#to_linear_geometry__44}


```
 to_linear_geometry() 
```

Obtiene una versión aproximada o equivalente sin curvas de esta geometría usando la <c>tolerance</c> predeterminada.

**Returns**

| Tipo | Descripción |
| :- | :- |
| [ILineString](/psd/python-net/aspose.gis.geometries/ilinestring) | Una [ILineString](/psd/python-net/aspose.gis.geometries/ilinestring/) que aproxima o es equivalente a esta curva.<br/>            Esta es la equivalente de <DOM Element: class at 0x2a1791540d0>.ICurve.to_linear_geometry()(float) con<br/>            tolerancia predeterminada <c>tolerance</c>. El valor predeterminado de <c>tolerance</c> depende de [SpatialReferenceSystem](/psd/python-net/aspose.gis.spatialreferencing/spatialreferencesystem/)<br/>            de esta geometría:<br/>            <ul><br/>            <li> Para SRS proyectado la tolerancia es 0.001 metros (en unidades del SRS) </li><br/>            <li> Para SRS geográfico la tolerancia es <c>1e-5</c> grados (en unidades del SRS) </li><br/>            <li> Para SRS desconocido la tolerancia es <c>1e-5</c> </li><br/>            </ul><br/>            Para más detalles sobre qué transformaciones se aplican, consulte <DOM Element: class at 0x2a1791540d0>.ICurve.to_linear_geometry()(float) especificación. |


### Method: to_linear_geometry(tolerance) {#to_linear_geometry_tolerance_45}


```
 to_linear_geometry(tolerance) 
```

Obtiene una versión aproximada o equivalente sin curvas de esta geometría usando la <c>tolerance</c> especificada.

**Parameters:**

| Parámetro | Tipo | Descripción |
| :- | :- | :- |
| tolerancia | double | La <c>tolerance</c> a usar. El resultado está garantizado a ser menor que <c>tolerance</c> de la geometría curvada, a menos que la cantidad de puntos necesarios para linearizar la geometría exceda el máximo por cuadrante, actualmente igual a 10000 puntos. |

**Returns**

| Tipo | Descripción |
| :- | :- |
| [ILineString](/psd/python-net/aspose.gis.geometries/ilinestring) | Una [ILineString](/psd/python-net/aspose.gis.geometries/ilinestring/) que aproxima o es equivalente a esta curva:<br/>             <ul><br/>             Si este objeto es [ILineString](/psd/python-net/aspose.gis.geometries/ilinestring/) en sí mismo, el resultado es equivalente a este objeto<br/>             Si este objeto es [ICircularString](/psd/python-net/aspose.gis.geometries/icircularstring/) el resultado es la cadena circular linealizada con la <paramref name=\"tolerance\" /> especificada<br/>             Si este objeto es [ICompoundCurve](/psd/python-net/aspose.gis.geometries/icompoundcurve/) - todas las curvas de él se linealizan y luego se unen en una [ILineString](/psd/python-net/aspose.gis.geometries/ilinestring/)<br/>            </ul> |


### Method: to_svg(extent) {#to_svg_extent_46}


```
 to_svg(extent) 
```

Traduce esta geometría a representación Svg.

**Parameters:**

| Parámetro | Tipo | Descripción |
| :- | :- | :- |
| extent | [Extent](/psd/python-net/aspose.gis/extent) | Extensión para traducir esta geometría a Svg |

**Returns**

| Tipo | Descripción |
| :- | :- |
| string | La representación Svg. |


### Method: touches(other) {#touches_other_47}


```
 touches(other) 
```

Determina si esta geometría y una geometría especificada se tocan.

**Parameters:**

| Parámetro | Tipo | Descripción |
| :- | :- | :- |
| other | [IGeometry](/psd/python-net/aspose.gis.geometries/igeometry) | Una geometría. |

**Returns**

| Tipo | Descripción |
| :- | :- |
| bool | <see langword=\"true\" /> si esta geometría \"toca espacialmente\" a otra geometría. <see langword=\"false\" /> de lo contrario. |


### Method: union(other) {#union_other_48}


```
 union(other) 
```

Une esta geometría y una geometría especificada.

**Parameters:**

| Parámetro | Tipo | Descripción |
| :- | :- | :- |
| other | [IGeometry](/psd/python-net/aspose.gis.geometries/igeometry) | Una geometría con la que unirse. |

**Returns**

| Tipo | Descripción |
| :- | :- |
| [IGeometry](/psd/python-net/aspose.gis.geometries/igeometry) | Una geometría que representa la unión de esta geometría y un argumento. La geometría resultante contiene<br/>            el conjunto de puntos que están presentes en esta geometría o en el argumento. |


### Method: union(other) {#union_other_49}


```
 union(other) 
```

Une esta geometría y una geometría especificada.

**Parameters:**

| Parámetro | Tipo | Descripción |
| :- | :- | :- |
| other | [IGeometry[]](/psd/python-net/aspose.gis.geometries/igeometry) | Una geometría con la que unirse. |

**Returns**

| Tipo | Descripción |
| :- | :- |
| [IGeometry](/psd/python-net/aspose.gis.geometries/igeometry) | Una geometría que representa la unión de esta geometría y un argumento. La geometría resultante contiene<br/>            el conjunto de puntos que están presentes en esta geometría o en el argumento. |


### Method: within(extent) {#within_extent_50}


```
 within(extent) 
```

Determina si esta geometría está dentro de una extensión especificada.

**Parameters:**

| Parámetro | Tipo | Descripción |
| :- | :- | :- |
| extent | [Extent](/psd/python-net/aspose.gis/extent) | La extensión. |

**Returns**

| Tipo | Descripción |
| :- | :- |
| bool | <see langword=\"true\" /> si esta geometría está dentro de la extensión; <see langword=\"false\" /> de lo contrario. |


### Method: within(other) {#within_other_51}


```
 within(other) 
```

Determina si esta geometría está dentro de una geometría especificada.

**Parameters:**

| Parámetro | Tipo | Descripción |
| :- | :- | :- |
| other | [IGeometry](/psd/python-net/aspose.gis.geometries/igeometry) | Una geometría. |

**Returns**

| Tipo | Descripción |
| :- | :- |
| bool | <see langword=\"true\" /> si esta geometría está \"espacialmente dentro\" de otra geometría. <see langword=\"false\" /> de lo contrario. |


