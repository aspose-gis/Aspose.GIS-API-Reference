---
title: "LinearRing Klasse"
type: docs
weight: 240
url: /de/python-net/aspose.gis.geometries/linearring/
---

**Summary:** A [LinearRing](/psd/python-net/aspose.gis.geometries/linearring/) is a [LineString](/psd/python-net/aspose.gis.geometries/linestring/) that is both closed and simple.

**Module:** [aspose.gis.geometries](/psd/python-net/aspose.gis.geometries/)

**Full Name:** aspose.gis.geometries.LinearRing

**Inheritance:** IGeometry, ICurve, ILineString, ILinearRing, LineString

**Aspose.PSD Version:** 25.9.0

## **Constructors**
| **Name** | **Beschreibung** |
| :- | :- |
| [LinearRing()](#LinearRing__1) | Initialisiert eine neue Instanz der [LinearRing](/psd/python-net/aspose.gis.geometries/linearring/) Klasse. |
| [LinearRing(collection)](#LinearRing_collection_2) | Initialisiert eine neue Instanz der [LinearRing](/psd/python-net/aspose.gis.geometries/linearring/) Klasse. |
| [LinearRing(other)](#LinearRing_other_3) | Initialisiert eine neue Instanz der [LinearRing](/psd/python-net/aspose.gis.geometries/linearring/) Klasse. |
## **Properties**
| **Name** | **Type** | **Access** | **Beschreibung** |
| :- | :- | :- | :- |
| coordinate_dimension | int | r | Gibt die Anzahl der Koordinatendimensionen für diese [Geometry](/psd/python-net/aspose.gis.geometries/geometry/) zurück. |
| dimension | [GeometryDimension](/psd/python-net/aspose.gis.geometries/geometrydimension) | r | Ermittelt die topologische Dimension dieses [IGeometry](/psd/python-net/aspose.gis.geometries/igeometry/).<br/>            Wenn die Dimension unbekannt ist (z. B. für eine leere GEOMETRYCOLLECTION), wird [GeometryDimension.POINT](/psd/python-net/aspose.gis.geometries/geometrydimension/) zurückgegeben. |
| end_point | [IPoint](/psd/python-net/aspose.gis.geometries/ipoint) | r | Gibt eine Kopie des Endpunkts der Kurve zurück. |
| geometry_type | [GeometryType](/psd/python-net/aspose.gis.geometries/geometrytype) | r | Gibt den Typ der Geometrie zurück. |
| has_curve_geometry | bool | r | Gibt einen Wert zurück, der angibt, ob diese Geometrie Kurvengeometrie (nicht linear) ist oder enthält. |
| has_m | bool | r/w | Gibt einen Wert zurück, der angibt, ob diese Instanz eine M-Koordinate hat. |
| has_z | bool | r/w | Gibt einen Wert zurück, der angibt, ob diese Instanz eine Z-Koordinate hat. |
| is_closed | bool | r | Gibt einen Wert zurück, der angibt, ob eine Kurve geschlossen ist.<br/> Eine Kurve ist geschlossen, wenn ihr Startpunkt dem Endpunkt entspricht. |
| is_empty | bool | r | Gibt einen Wert zurück, der angibt, ob diese Instanz leer ist. |
| is_simple | bool | r | Gibt einen Wert zurück, der angibt, ob diese Instanz aus Sicht von SFA einfach ist. |
| ist_gültig | bool | r | Gibt einen Wert zurück, der angibt, ob diese Instanz gültig ist. |
| null [static] | [IGeometry](/psd/python-net/aspose.gis.geometries/igeometry) | r | Gibt eine Instanz einer Nullgeometrie zurück. |
| spatial_reference_system | [SpatialReferenceSystem](/psd/python-net/aspose.gis.spatialreferencing/spatialreferencesystem/) | r/w | Gibt das SpatialReferenceSystem dieser Instanz zurück.<br/>            Diese Eigenschaft kann <see langword="null" /> sein, wenn das SpatialReferenceSystem nicht gesetzt ist.<br/>            Das Zuweisen eines neuen SpatialReferenceSystem führt keine Koordinatentransformation durch, nur die Referenz wird geändert. |
| start_point | [IPoint](/psd/python-net/aspose.gis.geometries/ipoint) | r | Gibt eine Kopie des Startpunkts der Kurve zurück. |
## **Methods**
| **Name** | **Beschreibung** |
| :- | :- |
| [add_point(point)](#add_point_point_1) | Fügt einen Punkt am Ende der Linie hinzu. |
| [add_point(x, y)](#add_point_x_y_2) | Fügt einen Punkt am Ende der Linie hinzu. |
| [add_point(x, y, z)](#add_point_x_y_z_3) | Fügt einen Punkt am Ende der Linie hinzu. |
| [add_point(x, y, z, m)](#add_point_x_y_z_m_4) | Fügt einen Punkt am Ende der Linie hinzu. |
| [as_binary()](#as_binary__5) | Übersetzt diese Geometrie in ihre Well-Known Binary-Darstellung. |
| [as_binary(variant)](#as_binary_variant_6) | Übersetzt diese Geometrie in ihre Well-Known Binary-Darstellung. |
| [as_image(output_path, width, height, renderer, symbolizer)](#as_image_output_path_width_height_renderer_symbolizer_7) | Exportiert diese Geometrie in eine Bilddarstellung. |
| [as_image(output_path, width, height, renderer, symbolizer)](#as_image_output_path_width_height_renderer_symbolizer_8) | Exportiert diese Geometrie in eine Bilddarstellung. |
| [as_image(width, height, renderer, symbolizer)](#as_image_width_height_renderer_symbolizer_9) | Exportiert diese Geometrie in eine Bilddarstellung. |
| [as_text()](#as_text__10) | Übersetzt diese Geometrie in ihre Well-Known Text-Darstellung. |
| [as_text(variant)](#as_text_variant_11) | Übersetzt diese Geometrie in ihre Well-Known Text-Darstellung. |
| [as_text(variant, format)](#as_text_variant_format_12) | Übersetzt diese Geometrie in ihre Well-Known Text-Darstellung. |
| [clone()](#clone__13) | Klont diese Instanz. |
| [covered_by(other)](#covered_by_other_14) | Bestimmt, ob diese Geometrie von einer angegebenen Geometrie abgedeckt wird. |
| [covers(other)](#covers_other_15) | Bestimmt, ob diese Geometrie eine angegebene Geometrie abdeckt. |
| [crosses(other)](#crosses_other_16) | Bestimmt, ob diese Geometrie und eine angegebene Geometrie sich kreuzen. |
| [difference(other)](#difference_other_17) | Subtrahiert eine angegebene Geometrie von dieser Geometrie. |
| [disjoint(other)](#disjoint_other_18) | Bestimmt, ob diese Geometrie von einer angegebenen Geometrie disjunkt ist. |
| [from_binary(wkb)](#from_binary_wkb_19) | Erstellt eine Geometrie aus ihrer Well-Known Binary-Darstellung. |
| [from_binary(wkb, spatial_reference_system)](#from_binary_wkb_spatial_reference_system_20) | Erstellt eine Geometrie aus ihrer Well-Known Binary-Darstellung. |
| [from_text(wkt)](#from_text_wkt_21) | Erstellt eine Geometrie aus ihrer Well-Known Text-Darstellung. |
| [from_text(wkt, spatial_reference_system)](#from_text_wkt_spatial_reference_system_22) | Erstellt eine Geometrie aus ihrer Well-Known Text-Darstellung. |
| [get_area()](#get_area__23) | Berechnet die Fläche dieser Geometrie. |
| [get_buffer(distance, quadrant_segments)](#get_buffer_distance_quadrant_segments_24) | Berechnet einen Pufferbereich um diese Geometrie. |
| [get_centroid()](#get_centroid__25) | Berechnet den Schwerpunkt dieser Geometrie. |
| [get_convex_hull()](#get_convex_hull__26) | Berechnet die konvexe Hülle dieser Geometrie. |
| [get_distance_to(other)](#get_distance_to_other_27) | Berechnet den minimalen Abstand zwischen dieser Geometrie und einer angegebenen Geometrie. |
| [get_extent()](#get_extent__28) | Berechnet und gibt den Begrenzungsbereich dieser Geometrie zurück. |
| [get_length()](#get_length__29) | Berechnet die Länge dieser Geometrie. |
| [intersection(other)](#intersection_other_30) | Erstellt eine Schnittmenge zwischen dieser Geometrie und einer angegebenen Geometrie. |
| [intersects(extent)](#intersects_extent_31) | Bestimmt, ob diese Geometrie einen angegebenen Ausdehnungsbereich schneidet. |
| [intersects(other)](#intersects_other_32) | Bestimmt, ob diese Geometrie und eine angegebene Geometrie sich schneiden. |
| [is_clockwise()](#is_clockwise__33) | Bestimmt, ob der Ring im Uhrzeigersinn gewunden ist. |
| [overlaps(other)](#overlaps_other_34) | Bestimmt, ob diese Geometrie mit einer angegebenen Geometrie überlappt. |
| [relate(other, intersection_pattern_matrix)](#relate_other_intersection_pattern_matrix_35) | Bestimmt, ob die DE-9IM-Schnittmatrix dieser Geometrie und einer angegebenen Geometrie dem bereitgestellten Muster entspricht. |
| [replace_polygons_by_lines()](#replace_polygons_by_lines__36) | Liefert Polygone, die als Linien dieser Geometrie dargestellt werden. |
| reverse() | Kehrt die Reihenfolge der Punkte in diesem [LineString](/psd/python-net/aspose.gis.geometries/linestring/) um. |
| [round_m(digits)](#round_m_digits_37) | Rundet die M-Koordinate auf eine angegebene Anzahl von Nachkommastellen. |
| [round_xy(digits)](#round_xy_digits_38) | Rundet die X- und Y-Koordinaten auf eine angegebene Anzahl von Nachkommastellen. |
| [round_z(digits)](#round_z_digits_39) | Rundet die Z-Koordinate auf eine angegebene Anzahl von Nachkommastellen. |
| set_empty() | Macht diese [Geometry](/psd/python-net/aspose.gis.geometries/geometry/) leer. |
| [spatially_contains(other)](#spatially_contains_other_40) | Bestimmt, ob diese Geometrie räumlich eine angegebene Geometrie enthält. |
| [spatially_equals(other)](#spatially_equals_other_41) | Bestimmt, ob diese Geometrie räumlich gleich einer angegebenen Geometrie ist. |
| [sym_difference(other)](#sym_difference_other_42) | Erstellt die symmetrische Differenz zwischen dieser Geometrie und einer angegebenen Geometrie. |
| [to_editable()](#to_editable__43) | Liefert eine editierbare Kopie dieser Geometrie. |
| [to_linear_geometry()](#to_linear_geometry__44) | Liefert eine approximative oder äquivalente nichtkurvige Version dieser Geometrie unter Verwendung der Standard-<c>tolerance</c>. |
| [to_linear_geometry(tolerance)](#to_linear_geometry_tolerance_45) | Liefert eine approximative oder äquivalente nichtkurvige Version dieser Geometrie unter Verwendung der angegebenen <c>tolerance</c>. |
| [to_svg(extent)](#to_svg_extent_46) | Übersetzt diese Geometrie in eine Svg-Darstellung. |
| [touches(other)](#touches_other_47) | Bestimmt, ob diese Geometrie und eine angegebene Geometrie sich berühren. |
| [union(other)](#union_other_48) | Vereint diese Geometrie mit einer angegebenen Geometrie. |
| [union(other)](#union_other_49) | Vereint diese Geometrie mit einer angegebenen Geometrie. |
| [within(extent)](#within_extent_50) | Bestimmt, ob diese Geometrie innerhalb eines angegebenen Ausdehnungsbereichs liegt. |
| [within(other)](#within_other_51) | Bestimmt, ob diese Geometrie innerhalb einer angegebenen Geometrie liegt. |


### Constructor: LinearRing() {#LinearRing__1}


```
 LinearRing() 
```

Initialisiert eine neue Instanz der [LinearRing](/psd/python-net/aspose.gis.geometries/linearring/) Klasse.

### Constructor: LinearRing(collection) {#LinearRing_collection_2}


```
 LinearRing(collection) 
```

Initialisiert eine neue Instanz der [LinearRing](/psd/python-net/aspose.gis.geometries/linearring/) Klasse.

**Parameters:**

| Parameter | Typ | Beschreibung |
| :- | :- | :- |
| Sammlung | System.Collections.Generic.IEnumerable<IPoint> | Die Sammlung von Punkten. |

### Constructor: LinearRing(other) {#LinearRing_other_3}


```
 LinearRing(other) 
```

Initialisiert eine neue Instanz der [LinearRing](/psd/python-net/aspose.gis.geometries/linearring/) Klasse.

**Parameters:**

| Parameter | Typ | Beschreibung |
| :- | :- | :- |
| other | [ILineString](/psd/python-net/aspose.gis.geometries/ilinestring) | Die andere Zeile, aus der Daten kopiert werden. |

### Method: add_point(point) {#add_point_point_1}


```
 add_point(point) 
```

Fügt einen Punkt am Ende der Linie hinzu.

**Parameters:**

| Parameter | Typ | Beschreibung |
| :- | :- | :- |
| point | [IPoint](/psd/python-net/aspose.gis.geometries/ipoint) | Der Punkt zum Hinzufügen. |

### Method: add_point(x, y) {#add_point_x_y_2}


```
 add_point(x, y) 
```

Fügt einen Punkt am Ende der Linie hinzu.

**Parameters:**

| Parameter | Typ | Beschreibung |
| :- | :- | :- |
| x | double | Der Wert für die X-Koordinate. |
| y | double | Der Wert für die Y-Koordinate. |

### Method: add_point(x, y, z) {#add_point_x_y_z_3}


```
 add_point(x, y, z) 
```

Fügt einen Punkt am Ende der Linie hinzu.

**Parameters:**

| Parameter | Typ | Beschreibung |
| :- | :- | :- |
| x | double | Der Wert für die X-Koordinate. |
| y | double | Der Wert für die Y-Koordinate. |
| z | double | Der Wert für die Z-Koordinate. |

### Method: add_point(x, y, z, m) {#add_point_x_y_z_m_4}


```
 add_point(x, y, z, m) 
```

Fügt einen Punkt am Ende der Linie hinzu.

**Parameters:**

| Parameter | Typ | Beschreibung |
| :- | :- | :- |
| x | double | Der Wert für die X-Koordinate. |
| y | double | Der Wert für die Y-Koordinate. |
| z | double | Der Wert für die Z-Koordinate. |
| m | double | Der Wert für die M-Koordinate. |

### Method: as_binary() {#as_binary__5}


```
 as_binary() 
```

Übersetzt diese Geometrie in ihre Well-Known Binary-Darstellung.

**Returns**

| Typ | Beschreibung |
| :- | :- |
| byte | Well-Known-Binary-Darstellung dieser Geometrie. |


### Method: as_binary(variant) {#as_binary_variant_6}


```
 as_binary(variant) 
```

Übersetzt diese Geometrie in ihre Well-Known Binary-Darstellung.

**Parameters:**

| Parameter | Typ | Beschreibung |
| :- | :- | :- |
| variant | [WkbVariant](/psd/python-net/aspose.gis.geometries/wkbvariant) | Well-Known-Binary-Variante zur Verwendung. |

**Returns**

| Typ | Beschreibung |
| :- | :- |
| byte | Well-Known-Binary-Darstellung dieser Geometrie. |


### Method: as_image(output_path, width, height, renderer, symbolizer) {#as_image_output_path_width_height_renderer_symbolizer_7}


```
 as_image(output_path, width, height, renderer, symbolizer) 
```

Exportiert diese Geometrie in eine Bilddarstellung.

**Parameters:**

| Parameter | Typ | Beschreibung |
| :- | :- | :- |
| output_path | [AbstractPath](/psd/python-net/aspose.gis/abstractpath) | Pfad zum Ausgabebild. |
| width | [Measurement](/psd/python-net/aspose.gis.rendering/measurement/) | Breite der Karte. |
| height | [Measurement](/psd/python-net/aspose.gis.rendering/measurement/) | Höhe der Karte. |
| renderer | [Renderer](/psd/python-net/aspose.gis.rendering/renderer/) | Renderer zur Verwendung. |
| symbolizer | [VectorSymbolizer](/psd/python-net/aspose.gis.rendering.symbolizers/vectorsymbolizer/) | Ein Symbolisierer zur Verwendung beim Rendern. Wenn <see langword="null" />, wird der Standardsymbolisierer verwendet. |

### Method: as_image(output_path, width, height, renderer, symbolizer) {#as_image_output_path_width_height_renderer_symbolizer_8}


```
 as_image(output_path, width, height, renderer, symbolizer) 
```

Exportiert diese Geometrie in eine Bilddarstellung.

**Parameters:**

| Parameter | Typ | Beschreibung |
| :- | :- | :- |
| output_path | string | Pfad zum Ausgabebild. |
| width | [Measurement](/psd/python-net/aspose.gis.rendering/measurement/) | Breite der Karte. |
| height | [Measurement](/psd/python-net/aspose.gis.rendering/measurement/) | Höhe der Karte. |
| renderer | [Renderer](/psd/python-net/aspose.gis.rendering/renderer/) | Renderer zur Verwendung. |
| symbolizer | [VectorSymbolizer](/psd/python-net/aspose.gis.rendering.symbolizers/vectorsymbolizer/) | Ein Symbolisierer zur Verwendung beim Rendern. Wenn <see langword="null" />, wird der Standardsymbolisierer verwendet. |

### Method: as_image(width, height, renderer, symbolizer) {#as_image_width_height_renderer_symbolizer_9}


```
 as_image(width, height, renderer, symbolizer) 
```

Exportiert diese Geometrie in eine Bilddarstellung.

**Parameters:**

| Parameter | Typ | Beschreibung |
| :- | :- | :- |
| width | [Measurement](/psd/python-net/aspose.gis.rendering/measurement/) | Breite der Karte. |
| height | [Measurement](/psd/python-net/aspose.gis.rendering/measurement/) | Höhe der Karte. |
| renderer | [Renderer](/psd/python-net/aspose.gis.rendering/renderer/) | Renderer zur Verwendung. |
| symbolizer | [VectorSymbolizer](/psd/python-net/aspose.gis.rendering.symbolizers/vectorsymbolizer/) | Ein Symbolisierer zur Verwendung beim Rendern. Wenn <see langword="null" />, wird der Standardsymbolisierer verwendet. |

**Returns**

| Typ | Beschreibung |
| :- | :- |
| _io.BufferedRandom | Das Bild als Stream |


### Method: as_text() {#as_text__10}


```
 as_text() 
```

Übersetzt diese Geometrie in ihre Well-Known Text-Darstellung.

**Returns**

| Typ | Beschreibung |
| :- | :- |
| string | Well-Known-Text-Darstellung dieser Geometrie. |


### Method: as_text(variant) {#as_text_variant_11}


```
 as_text(variant) 
```

Übersetzt diese Geometrie in ihre Well-Known Text-Darstellung.

**Parameters:**

| Parameter | Typ | Beschreibung |
| :- | :- | :- |
| variant | [WktVariant](/psd/python-net/aspose.gis.geometries/wktvariant) | Zu verwendende Well-Known-Text-Variante. |

**Returns**

| Typ | Beschreibung |
| :- | :- |
| string | Well-Known-Text-Darstellung dieser Geometrie. |


### Method: as_text(variant, format) {#as_text_variant_format_12}


```
 as_text(variant, format) 
```

Übersetzt diese Geometrie in ihre Well-Known Text-Darstellung.

**Parameters:**

| Parameter | Typ | Beschreibung |
| :- | :- | :- |
| variant | [WktVariant](/psd/python-net/aspose.gis.geometries/wktvariant) | Zu verwendende Well-Known-Text-Variante. |
| format | [NumericFormat](/psd/python-net/aspose.gis/numericformat) | Koordinatenformat für die Umwandlung in einen String. Siehe die [NumericFormat](/psd/python-net/aspose.gis/numericformat/) für weitere Informationen. |

**Returns**

| Typ | Beschreibung |
| :- | :- |
| string | Well-Known-Text-Darstellung dieser Geometrie. |


### Method: clone() {#clone__13}


```
 clone() 
```

Klont diese Instanz.

**Returns**

| Typ | Beschreibung |
| :- | :- |
| [Geometry](/psd/python-net/aspose.gis.geometries/geometry) | Die Kopie dieser Instanz |


### Method: covered_by(other) {#covered_by_other_14}


```
 covered_by(other) 
```

Bestimmt, ob diese Geometrie von einer angegebenen Geometrie abgedeckt wird.

**Parameters:**

| Parameter | Typ | Beschreibung |
| :- | :- | :- |
| other | [IGeometry](/psd/python-net/aspose.gis.geometries/igeometry) | Eine Geometrie. |

**Returns**

| Typ | Beschreibung |
| :- | :- |
| bool | <see langword=\"true\" /> wenn diese Geometrie von einer anderen Geometrie \"räumlich bedeckt\" wird. <see langword=\"false\" /> andernfalls. |


### Method: covers(other) {#covers_other_15}


```
 covers(other) 
```

Bestimmt, ob diese Geometrie eine angegebene Geometrie abdeckt.

**Parameters:**

| Parameter | Typ | Beschreibung |
| :- | :- | :- |
| other | [IGeometry](/psd/python-net/aspose.gis.geometries/igeometry) | Eine Geometrie. |

**Returns**

| Typ | Beschreibung |
| :- | :- |
| bool | <see langword=\"true\" /> wenn diese Geometrie eine andere Geometrie \"räumlich deckt\". <see langword=\"false\" /> andernfalls. |


### Method: crosses(other) {#crosses_other_16}


```
 crosses(other) 
```

Bestimmt, ob diese Geometrie und eine angegebene Geometrie sich kreuzen.

**Parameters:**

| Parameter | Typ | Beschreibung |
| :- | :- | :- |
| other | [IGeometry](/psd/python-net/aspose.gis.geometries/igeometry) | Eine Geometrie. |

**Returns**

| Typ | Beschreibung |
| :- | :- |
| bool | <see langword=\"true\" /> wenn diese Geometrie eine andere Geometrie \"räumlich schneidet\". <see langword=\"false\" /> andernfalls. |


### Method: difference(other) {#difference_other_17}


```
 difference(other) 
```

Subtrahiert eine angegebene Geometrie von dieser Geometrie.

**Parameters:**

| Parameter | Typ | Beschreibung |
| :- | :- | :- |
| other | [IGeometry](/psd/python-net/aspose.gis.geometries/igeometry) | Eine Geometrie zum Subtrahieren. |

**Returns**

| Typ | Beschreibung |
| :- | :- |
| [IGeometry](/psd/python-net/aspose.gis.geometries/igeometry) | Eine Geometrie, die die Differenz dieser Geometrie und eines Arguments darstellt. Die Ergebnisgeometrie enthält<br/>            Punktmenge, die in dieser Geometrie vorhanden ist, aber nicht im Argument. |


### Method: disjoint(other) {#disjoint_other_18}


```
 disjoint(other) 
```

Bestimmt, ob diese Geometrie von einer angegebenen Geometrie disjunkt ist.

**Parameters:**

| Parameter | Typ | Beschreibung |
| :- | :- | :- |
| other | [IGeometry](/psd/python-net/aspose.gis.geometries/igeometry) | Eine Geometrie. |

**Returns**

| Typ | Beschreibung |
| :- | :- |
| bool | <see langword=\"true\" /> wenn diese Geometrie von einer anderen Geometrie \"räumlich disjunkt\" ist. <see langword=\"false\" /> andernfalls. |


### Method: from_binary(wkb)  [static] {#from_binary_wkb_19}


```
 from_binary(wkb) 
```

Erstellt eine Geometrie aus ihrer Well-Known Binary-Darstellung.

**Parameters:**

| Parameter | Typ | Beschreibung |
| :- | :- | :- |
| wkb | byte | Well-Known-Binary-Darstellung einer Geometrie. |

**Returns**

| Typ | Beschreibung |
| :- | :- |
| [IGeometry](/psd/python-net/aspose.gis.geometries/igeometry) | Eine Geometrie, die durch das Argument dargestellt wird. |


### Method: from_binary(wkb, spatial_reference_system)  [static] {#from_binary_wkb_spatial_reference_system_20}


```
 from_binary(wkb, spatial_reference_system) 
```

Erstellt eine Geometrie aus ihrer Well-Known Binary-Darstellung.

**Parameters:**

| Parameter | Typ | Beschreibung |
| :- | :- | :- |
| wkb | byte | Well-Known-Binary-Darstellung einer Geometrie. |
| spatial_reference_system | [SpatialReferenceSystem](/psd/python-net/aspose.gis.spatialreferencing/spatialreferencesystem/) | Räumliches Referenzsystem, das der Geometrie zugewiesen werden soll. |

**Returns**

| Typ | Beschreibung |
| :- | :- |
| [IGeometry](/psd/python-net/aspose.gis.geometries/igeometry) | Eine Geometrie, die durch das Argument dargestellt wird. |


### Method: from_text(wkt)  [static] {#from_text_wkt_21}


```
 from_text(wkt) 
```

Erstellt eine Geometrie aus ihrer Well-Known Text-Darstellung.

**Parameters:**

| Parameter | Typ | Beschreibung |
| :- | :- | :- |
| wkt | string | Well-Known-Text-Darstellung einer Geometrie. |

**Returns**

| Typ | Beschreibung |
| :- | :- |
| [IGeometry](/psd/python-net/aspose.gis.geometries/igeometry) | Eine Geometrie, die durch das Argument dargestellt wird. |


### Method: from_text(wkt, spatial_reference_system)  [static] {#from_text_wkt_spatial_reference_system_22}


```
 from_text(wkt, spatial_reference_system) 
```

Erstellt eine Geometrie aus ihrer Well-Known Text-Darstellung.

**Parameters:**

| Parameter | Typ | Beschreibung |
| :- | :- | :- |
| wkt | string | Well-Known-Text-Darstellung einer Geometrie. |
| spatial_reference_system | [SpatialReferenceSystem](/psd/python-net/aspose.gis.spatialreferencing/spatialreferencesystem/) | Räumliches Referenzsystem, das der Geometrie zugewiesen werden soll. |

**Returns**

| Typ | Beschreibung |
| :- | :- |
| [IGeometry](/psd/python-net/aspose.gis.geometries/igeometry) | Eine Geometrie, die durch das Argument dargestellt wird. |


### Method: get_area() {#get_area__23}


```
 get_area() 
```

Berechnet die Fläche dieser Geometrie.

**Returns**

| Typ | Beschreibung |
| :- | :- |
| double | Die Fläche dieser Geometrie.<br/>            Summe der Flächen der Elemente dieser Geometrie, wenn diese Geometrie eine [GeometryCollection](/psd/python-net/aspose.gis.geometries/geometrycollection/) ist. |


### Method: get_buffer(distance, quadrant_segments) {#get_buffer_distance_quadrant_segments_24}


```
 get_buffer(distance, quadrant_segments) 
```

Berechnet einen Pufferbereich um diese Geometrie.

**Parameters:**

| Parameter | Typ | Beschreibung |
| :- | :- | :- |
| Abstand | double | Die Breite des Pufferbereichs (in Spatial Reference-Einheiten). |
| quadrant_segments | int | Anzahl der Segmente, die verwendet werden, um eine Krümmung von 90 Grad zu approximieren.<br/>            Je größer diese Zahl ist, desto besser wird die Annäherung an Kurven erzeugt.<br/>            Standardwert ist 30. |

**Returns**

| Typ | Beschreibung |
| :- | :- |
| [IGeometry](/psd/python-net/aspose.gis.geometries/igeometry) | Eine Geometrie, die alle Punkte darstellt, die innerhalb einer angegebenen Entfernung von<br/>            dieser Geometrie liegen.<br/>            Der Typ des Ergebnisses ist entweder [Geometry.null](/psd/python-net/aspose.gis.geometries/geometry/), [IPolygon](/psd/python-net/aspose.gis.geometries/ipolygon/) oder [IMultiPolygon](/psd/python-net/aspose.gis.geometries/imultipolygon/). |


### Method: get_centroid() {#get_centroid__25}


```
 get_centroid() 
```

Berechnet den Schwerpunkt dieser Geometrie.

**Returns**

| Typ | Beschreibung |
| :- | :- |
| [IPoint](/psd/python-net/aspose.gis.geometries/ipoint) | Der Schwerpunkt dieser Geometrie. Wenn diese Geometrie leer ist, wird ein leerer Punkt zurückgegeben.<br/>            Der Schwerpunkt entspricht dem Schwerpunkt der Geometrien höchster Dimension in dieser Geometrie<br/>            (z. B. wenn sowohl Punkte als auch Linien in der Geometrie enthalten sind, tragen nur Linien zum Schwerpunkt bei). |


### Method: get_convex_hull() {#get_convex_hull__26}


```
 get_convex_hull() 
```

Berechnet die konvexe Hülle dieser Geometrie.

**Returns**

| Typ | Beschreibung |
| :- | :- |
| [IGeometry](/psd/python-net/aspose.gis.geometries/igeometry) | Eine Geometrie, die die konvexe Hülle dieser Geometrie darstellt.<br/>            Wenn diese Geometrie keine Punkte hat, ist das Ergebnis [Geometry.null](/psd/python-net/aspose.gis.geometries/geometry/).<br/>            Wenn diese Geometrie nur einen Punkt hat, ist das Ergebnis dieser Punkt.<br/>            Wenn diese Geometrie nur zwei Punkte hat, ist das Ergebnis ein [ILineString](/psd/python-net/aspose.gis.geometries/ilinestring/) mit den Punkten.<br/>            Wenn diese Geometrie drei oder mehr Punkte hat, ist das Ergebnis ein [ILinearRing](/psd/python-net/aspose.gis.geometries/ilinearring/), das eine konvexe<br/>            Hülle um alle Punkte der Geometrien darstellt. |


### Method: get_distance_to(other) {#get_distance_to_other_27}


```
 get_distance_to(other) 
```

Berechnet den minimalen Abstand zwischen dieser Geometrie und einer angegebenen Geometrie.

**Parameters:**

| Parameter | Typ | Beschreibung |
| :- | :- | :- |
| other | [IGeometry](/psd/python-net/aspose.gis.geometries/igeometry) | Eine Geometrie, zu der der Abstand ermittelt werden soll. |

**Returns**

| Typ | Beschreibung |
| :- | :- |
| double | Wenn beide Geometrien nicht [IGeometry.is_empty](/psd/python-net/aspose.gis.geometries/igeometry/) sind – ein Abstand zwischen den nächsten Punkten der Geometrien.<br/>            Wenn mindestens eine Geometrie leer ist, wird -1 zurückgegeben. |


### Method: get_extent() {#get_extent__28}


```
 get_extent() 
```

Berechnet und gibt den Begrenzungsbereich dieser Geometrie zurück.

**Returns**

| Typ | Beschreibung |
| :- | :- |
| [Extent](/psd/python-net/aspose.gis/extent) | A bounding extent of this geometry. |


### Method: get_length() {#get_length__29}


```
 get_length() 
```

Berechnet die Länge dieser Geometrie.

**Returns**

| Typ | Beschreibung |
| :- | :- |
| double | The length of this geometry.<br/>            Perimeter if this is a [Polygon](/psd/python-net/aspose.gis.geometries/polygon/).<br/>            Sum of lengths of elements of this geometry if this geometry is a [GeometryCollection](/psd/python-net/aspose.gis.geometries/geometrycollection/). |


### Method: intersection(other) {#intersection_other_30}


```
 intersection(other) 
```

Erstellt eine Schnittmenge zwischen dieser Geometrie und einer angegebenen Geometrie.

**Parameters:**

| Parameter | Typ | Beschreibung |
| :- | :- | :- |
| other | [IGeometry](/psd/python-net/aspose.gis.geometries/igeometry) | A geometry to compute intersection with. |

**Returns**

| Typ | Beschreibung |
| :- | :- |
| [IGeometry](/psd/python-net/aspose.gis.geometries/igeometry) | A geometry that represents an intersection of this geometry and an argument. The result geometry contain<br/>            point set that present in both this geometry and an argument. |


### Method: intersects(extent) {#intersects_extent_31}


```
 intersects(extent) 
```

Bestimmt, ob diese Geometrie einen angegebenen Ausdehnungsbereich schneidet.

**Parameters:**

| Parameter | Typ | Beschreibung |
| :- | :- | :- |
| extent | [Extent](/psd/python-net/aspose.gis/extent) | The extent. |

**Returns**

| Typ | Beschreibung |
| :- | :- |
| bool | <see langword="true" /> if this geometry intersects the extent; <see langword="false" /> otherwise. |


### Method: intersects(other) {#intersects_other_32}


```
 intersects(other) 
```

Bestimmt, ob diese Geometrie und eine angegebene Geometrie sich schneiden.

**Parameters:**

| Parameter | Typ | Beschreibung |
| :- | :- | :- |
| other | [IGeometry](/psd/python-net/aspose.gis.geometries/igeometry) | Eine Geometrie. |

**Returns**

| Typ | Beschreibung |
| :- | :- |
| bool | <see langword="true" /> if this geometry "spatially intersects" another geometry. <see langword="false" /> otherwise. |


### Method: is_clockwise() {#is_clockwise__33}


```
 is_clockwise() 
```

Bestimmt, ob der Ring im Uhrzeigersinn gewunden ist.

**Returns**

| Typ | Beschreibung |
| :- | :- |
| bool | <see langword="true" /> wenn im Uhrzeigersinn; andernfalls <see langword="false" />. |


### Method: overlaps(other) {#overlaps_other_34}


```
 overlaps(other) 
```

Bestimmt, ob diese Geometrie mit einer angegebenen Geometrie überlappt.

**Parameters:**

| Parameter | Typ | Beschreibung |
| :- | :- | :- |
| other | [IGeometry](/psd/python-net/aspose.gis.geometries/igeometry) | Eine Geometrie. |

**Returns**

| Typ | Beschreibung |
| :- | :- |
| bool | <see langword="true" /> if this geometry is "spatially overlaps" another geometry. <see langword="false" /> otherwise. |


### Method: relate(other, intersection_pattern_matrix) {#relate_other_intersection_pattern_matrix_35}


```
 relate(other, intersection_pattern_matrix) 
```

Bestimmt, ob die DE-9IM-Schnittmatrix dieser Geometrie und einer angegebenen Geometrie dem bereitgestellten Muster entspricht.

**Parameters:**

| Parameter | Typ | Beschreibung |
| :- | :- | :- |
| other | [IGeometry](/psd/python-net/aspose.gis.geometries/igeometry) | Eine Geometrie. |
| intersection_pattern_matrix | string | Ein Muster zum Abgleichen.<br/>            Dies sollte ein String mit einer Länge von 9 sein.<br/>            Jedes Zeichen des Strings stellt die erwartete Dimension einer Schnittmenge dar:<br/>            <ul><br/>            <li>Zeichen 0 – zwischen den Innenräumen der Geometrien.</li><br/>            <li>Zeichen 1 – zwischen dem Innenraum dieser Geometrie und der Grenze einer anderen Geometrie.</li><br/>            <li>Zeichen 2 – zwischen dem Innenraum dieser Geometrie und dem Äußeren einer anderen Geometrie.</li><br/>            <li>Zeichen 3 – zwischen der Grenze dieser Geometrie und dem Innenraum einer anderen Geometrie.</li><br/>            <li>Zeichen 4 – zwischen den Grenzen der Geometrien.</li><br/>            <li>Zeichen 5 – zwischen der Grenze dieser Geometrie und dem Äußeren einer anderen Geometrie.</li><br/>            <li>Zeichen 6 – zwischen dem Äußeren dieser Geometrie und dem Innenraum einer anderen Geometrie.</li><br/>            <li>Zeichen 7 – zwischen dem Äußeren dieser Geometrie und der Grenze einer anderen Geometrie.</li><br/>            <li>Zeichen 8 – zwischen den Äußeren der Geometrien.</li><br/>            </ul><br/>            Mögliche Werte jedes Zeichens sind:<br/>            <ul><br/>            <li>* – beliebiger Wert;</li><br/>            <li>F – keine Schnittmenge;</li><br/>            <li>T – irgendeine Schnittmenge;</li><br/>            <li>0 – Punkt‑Schnittmenge (z. B. gemeinsamer Punkt);</li><br/>            <li>1 – Linien‑Schnittmenge (z. B. gemeinsames Liniensegment);</li><br/>            <li>2 – Flächen‑Schnittmenge (z. B. gemeinsamer Teil eines Polygons);</li><br/>            </ul><br/>            Zum Beispiel bedeutet das Schnittmuster "F0*******", dass keine Schnittmenge zwischen den Innenräumen der Geometrien bestehen darf<br/>            und die Schnittmenge zwischen den Grenzen der Geometrien ein Punkt sein muss.<br/>            Siehe OpenGIS Simple Features Specification für weitere Details zum Schnittmengematrix‑Muster. |

**Returns**

| Typ | Beschreibung |
| :- | :- |
| bool | <see langword=\"true\" /> wenn diese Schnittmengematrix dem Muster entspricht; <see langword=\"false\" /> andernfalls. |


### Method: replace_polygons_by_lines() {#replace_polygons_by_lines__36}


```
 replace_polygons_by_lines() 
```

Liefert Polygone, die als Linien dieser Geometrie dargestellt werden.

**Returns**

| Typ | Beschreibung |
| :- | :- |
| [IGeometry](/psd/python-net/aspose.gis.geometries/igeometry) | Eine Geometrie, die keine Polygon-Geometrien enthält. Die folgenden Transformationen werden angewendet:<br/>            <ul><br/>            <li> [GeometryType.POLYGON](/psd/python-net/aspose.gis.geometries/geometrytype/)s werden linearisiert<br/>            (umgewandelt in [GeometryType.LINE_STRING](/psd/python-net/aspose.gis.geometries/geometrytype/)s)</li><br/>            <li>[GeometryType.MULTI_POLYGON](/psd/python-net/aspose.gis.geometries/geometrytype/)s werden zu [GeometryType.MULTI_LINE_STRING](/psd/python-net/aspose.gis.geometries/geometrytype/)s zusammengeführt</li><br/>            </ul> |


### Method: round_m(digits) {#round_m_digits_37}


```
 round_m(digits) 
```

Rundet die M-Koordinate auf eine angegebene Anzahl von Nachkommastellen.

**Parameters:**

| Parameter | Typ | Beschreibung |
| :- | :- | :- |
| Ziffern | int | Anzahl der Nachkommastellen. |

### Method: round_xy(digits) {#round_xy_digits_38}


```
 round_xy(digits) 
```

Rundet die X- und Y-Koordinaten auf eine angegebene Anzahl von Nachkommastellen.

**Parameters:**

| Parameter | Typ | Beschreibung |
| :- | :- | :- |
| Ziffern | int | Anzahl der Nachkommastellen. |

### Method: round_z(digits) {#round_z_digits_39}


```
 round_z(digits) 
```

Rundet die Z-Koordinate auf eine angegebene Anzahl von Nachkommastellen.

**Parameters:**

| Parameter | Typ | Beschreibung |
| :- | :- | :- |
| Ziffern | int | Anzahl der Nachkommastellen. |

### Method: spatially_contains(other) {#spatially_contains_other_40}


```
 spatially_contains(other) 
```

Bestimmt, ob diese Geometrie räumlich eine angegebene Geometrie enthält.

**Parameters:**

| Parameter | Typ | Beschreibung |
| :- | :- | :- |
| other | [IGeometry](/psd/python-net/aspose.gis.geometries/igeometry) | Eine Geometrie. |

**Returns**

| Typ | Beschreibung |
| :- | :- |
| bool | <see langword=\"true\" /> wenn diese Geometrie eine andere Geometrie \"räumlich enthält\". <see langword=\"false\" /> andernfalls. |


### Method: spatially_equals(other) {#spatially_equals_other_41}


```
 spatially_equals(other) 
```

Bestimmt, ob diese Geometrie räumlich gleich einer angegebenen Geometrie ist.

**Parameters:**

| Parameter | Typ | Beschreibung |
| :- | :- | :- |
| other | [IGeometry](/psd/python-net/aspose.gis.geometries/igeometry) | Eine Geometrie. |

**Returns**

| Typ | Beschreibung |
| :- | :- |
| bool | <see langword=\"true\" /> wenn diese Geometrie \"räumlich gleich\" der angegebenen Geometrie ist. <see langword=\"false\" /> andernfalls. |


### Method: sym_difference(other) {#sym_difference_other_42}


```
 sym_difference(other) 
```

Erstellt die symmetrische Differenz zwischen dieser Geometrie und einer angegebenen Geometrie.

**Parameters:**

| Parameter | Typ | Beschreibung |
| :- | :- | :- |
| other | [IGeometry](/psd/python-net/aspose.gis.geometries/igeometry) | Eine Geometrie, mit der die symmetrische Differenz berechnet wird. |

**Returns**

| Typ | Beschreibung |
| :- | :- |
| [IGeometry](/psd/python-net/aspose.gis.geometries/igeometry) | Eine Geometrie, die die symmetrische Differenz dieser Geometrie und eines Arguments darstellt. Die Ergebnisgeometrie enthält<br/>            Punktmenge, die in einer der Geometrien vorhanden ist, aber nicht in beiden. |


### Method: to_editable() {#to_editable__43}


```
 to_editable() 
```

Liefert eine editierbare Kopie dieser Geometrie.

**Returns**

| Typ | Beschreibung |
| :- | :- |
| [LinearRing](/psd/python-net/aspose.gis.geometries/linearring) | Eine editierbare Kopie dieser Geometrie. |


### Method: to_linear_geometry() {#to_linear_geometry__44}


```
 to_linear_geometry() 
```

Liefert eine approximative oder äquivalente nichtkurvige Version dieser Geometrie unter Verwendung der Standard-<c>tolerance</c>.

**Returns**

| Typ | Beschreibung |
| :- | :- |
| [ILineString](/psd/python-net/aspose.gis.geometries/ilinestring) | Ein [ILineString](/psd/python-net/aspose.gis.geometries/ilinestring/) das dieser Kurve approximiert oder gleichwertig ist.<br/>            Dies ist das Äquivalent zu <DOM Element: class at 0x2a1791540d0>.ICurve.to_linear_geometry()(float) mit<br/>            Standard <c>tolerance</c>. Der Wert des Standard-<c>tolerance</c> ist abhängig von [SpatialReferenceSystem](/psd/python-net/aspose.gis.spatialreferencing/spatialreferencesystem/)<br/>            dieser Geometrie:<br/>            <ul><br/>            <li> Für projizierte SRS beträgt die Toleranz 0,001 Meter (in SRS-Einheiten) </li><br/>            <li> Für geografische SRS beträgt die Toleranz <c>1e-5</c> Grad (in SRS-Einheiten) </li><br/>            <li> Für unbekannte SRS beträgt die Toleranz <c>1e-5</c> </li><br/>            </ul><br/>            Weitere Details zu den angewendeten Transformationen finden Sie in der Spezifikation von <DOM Element: class at 0x2a1791540d0>.ICurve.to_linear_geometry()(float). |


### Method: to_linear_geometry(tolerance) {#to_linear_geometry_tolerance_45}


```
 to_linear_geometry(tolerance) 
```

Liefert eine approximative oder äquivalente nichtkurvige Version dieser Geometrie unter Verwendung der angegebenen <c>tolerance</c>.

**Parameters:**

| Parameter | Typ | Beschreibung |
| :- | :- | :- |
| Toleranz | double | Das zu verwendende <c>tolerance</c>. Das Ergebnis ist garantiert weniger als <c>tolerance</c> von der<br/>             gekrümmten Geometrie entfernt, es sei denn, die für die Linearisation der Geometrie benötigte Punktzahl überschreitet das pro Quadranten‑Maximum,<br/>             das derzeit 10.000 Punkte beträgt. |

**Returns**

| Typ | Beschreibung |
| :- | :- |
| [ILineString](/psd/python-net/aspose.gis.geometries/ilinestring) | Ein [ILineString](/psd/python-net/aspose.gis.geometries/ilinestring/) das dieser Kurve approximiert oder gleichwertig ist:<br/>             <ul><br/>             Wenn dieses Objekt ein [ILineString](/psd/python-net/aspose.gis.geometries/ilinestring/) selbst ist, ist das Ergebnis diesem Objekt gleichwertig<br/>             Wenn dieses Objekt ein [ICircularString](/psd/python-net/aspose.gis.geometries/icircularstring/) ist, ist das Ergebnis die kreisförmige Zeichenkette, linearisiert mit dem angegebenen <paramref name="tolerance" /><br/>             Wenn dieses Objekt ein [ICompoundCurve](/psd/python-net/aspose.gis.geometries/icompoundcurve/) ist – alle Kurven davon werden linearisiert und dann zu einem [ILineString](/psd/python-net/aspose.gis.geometries/ilinestring/) zusammengeführt<br/>            </ul> |


### Method: to_svg(extent) {#to_svg_extent_46}


```
 to_svg(extent) 
```

Übersetzt diese Geometrie in eine Svg-Darstellung.

**Parameters:**

| Parameter | Typ | Beschreibung |
| :- | :- | :- |
| extent | [Extent](/psd/python-net/aspose.gis/extent) | Ausdehnung für die Übersetzung dieser Geometrie in SVG |

**Returns**

| Typ | Beschreibung |
| :- | :- |
| string | Die SVG-Darstellung. |


### Method: touches(other) {#touches_other_47}


```
 touches(other) 
```

Bestimmt, ob diese Geometrie und eine angegebene Geometrie sich berühren.

**Parameters:**

| Parameter | Typ | Beschreibung |
| :- | :- | :- |
| other | [IGeometry](/psd/python-net/aspose.gis.geometries/igeometry) | Eine Geometrie. |

**Returns**

| Typ | Beschreibung |
| :- | :- |
| bool | <see langword="true" /> wenn diese Geometrie eine andere Geometrie "räumlich berührt". <see langword="false" /> sonst. |


### Method: union(other) {#union_other_48}


```
 union(other) 
```

Vereint diese Geometrie mit einer angegebenen Geometrie.

**Parameters:**

| Parameter | Typ | Beschreibung |
| :- | :- | :- |
| other | [IGeometry](/psd/python-net/aspose.gis.geometries/igeometry) | Eine Geometrie, mit der vereinigt werden soll. |

**Returns**

| Typ | Beschreibung |
| :- | :- |
| [IGeometry](/psd/python-net/aspose.gis.geometries/igeometry) | Eine Geometrie, die die Vereinigung dieser Geometrie und eines Arguments darstellt. Die Ergebnisgeometrie enthält<br/>            Punktmenge, die in dieser Geometrie oder in einem Argument vorhanden ist. |


### Method: union(other) {#union_other_49}


```
 union(other) 
```

Vereint diese Geometrie mit einer angegebenen Geometrie.

**Parameters:**

| Parameter | Typ | Beschreibung |
| :- | :- | :- |
| other | [IGeometry[]](/psd/python-net/aspose.gis.geometries/igeometry) | Eine Geometrie, mit der vereinigt werden soll. |

**Returns**

| Typ | Beschreibung |
| :- | :- |
| [IGeometry](/psd/python-net/aspose.gis.geometries/igeometry) | Eine Geometrie, die die Vereinigung dieser Geometrie und eines Arguments darstellt. Die Ergebnisgeometrie enthält<br/>            Punktmenge, die in dieser Geometrie oder in einem Argument vorhanden ist. |


### Method: within(extent) {#within_extent_50}


```
 within(extent) 
```

Bestimmt, ob diese Geometrie innerhalb eines angegebenen Ausdehnungsbereichs liegt.

**Parameters:**

| Parameter | Typ | Beschreibung |
| :- | :- | :- |
| extent | [Extent](/psd/python-net/aspose.gis/extent) | The extent. |

**Returns**

| Typ | Beschreibung |
| :- | :- |
| bool | <see langword="true" /> wenn diese Geometrie innerhalb der Ausdehnung liegt; <see langword="false" /> sonst. |


### Method: within(other) {#within_other_51}


```
 within(other) 
```

Bestimmt, ob diese Geometrie innerhalb einer angegebenen Geometrie liegt.

**Parameters:**

| Parameter | Typ | Beschreibung |
| :- | :- | :- |
| other | [IGeometry](/psd/python-net/aspose.gis.geometries/igeometry) | Eine Geometrie. |

**Returns**

| Typ | Beschreibung |
| :- | :- |
| bool | <see langword="true" /> wenn diese Geometrie "räumlich innerhalb" einer anderen Geometrie liegt. <see langword="false" /> sonst. |


