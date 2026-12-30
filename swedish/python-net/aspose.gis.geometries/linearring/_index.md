---
title: "LinearRing-klass"
type: docs
weight: 240
url: /sv/python-net/aspose.gis.geometries/linearring/
---

**Summary:** A [LinearRing](/psd/python-net/aspose.gis.geometries/linearring/) is a [LineString](/psd/python-net/aspose.gis.geometries/linestring/) that is both closed and simple.

**Module:** [aspose.gis.geometries](/psd/python-net/aspose.gis.geometries/)

**Full Name:** aspose.gis.geometries.LinearRing

**Inheritance:** IGeometry, ICurve, ILineString, ILinearRing, LineString

**Aspose.PSD Version:** 25.9.0

## **Constructors**
| **Name** | **Beskrivning** |
| :- | :- |
| [LinearRing()](#LinearRing__1) | Initierar en ny instans av klassen [LinearRing](/psd/python-net/aspose.gis.geometries/linearring/). |
| [LinearRing(collection)](#LinearRing_collection_2) | Initierar en ny instans av klassen [LinearRing](/psd/python-net/aspose.gis.geometries/linearring/). |
| [LinearRing(other)](#LinearRing_other_3) | Initierar en ny instans av klassen [LinearRing](/psd/python-net/aspose.gis.geometries/linearring/). |
## **Properties**
| **Name** | **Type** | **Access** | **Beskrivning** |
| :- | :- | :- | :- |
| coordinate_dimension | int | r | Hämtar antalet koordinatdimensioner för detta [Geometry](/psd/python-net/aspose.gis.geometries/geometry/). |
| dimension | [GeometryDimension](/psd/python-net/aspose.gis.geometries/geometrydimension) | r | Hämtar den topologiska dimensionen för detta [IGeometry](/psd/python-net/aspose.gis.geometries/igeometry/).<br/>            Om dimensionen är okänd (t.ex. för en tom GEOMETRYCOLLECTION) returneras [GeometryDimension.POINT](/psd/python-net/aspose.gis.geometries/geometrydimension/). |
| end_point | [IPoint](/psd/python-net/aspose.gis.geometries/ipoint) | r | Returnerar en kopia av kurvans slutpunkt. |
| geometry_type | [GeometryType](/psd/python-net/aspose.gis.geometries/geometrytype) | r | Hämtar geometrins typ. |
| has_curve_geometry | bool | r | Hämtar ett värde som indikerar om denna geometri är eller innehåller kurvgeometri (inte linjär). |
| has_m | bool | r/w | Hämtar ett värde som indikerar om detta objekt har M-koordinat. |
| has_z | bool | r/w | Hämtar ett värde som indikerar om detta objekt har Z-koordinat. |
| is_closed | bool | r | Hämtar ett värde som indikerar om en kurva är sluten.<br/>            En kurva är sluten om dess startpunkt är lika med dess slutpunkt. |
| is_empty | bool | r | Hämtar ett värde som indikerar om detta objekt är tomt. |
| is_simple | bool | r | Hämtar ett värde som indikerar om detta objekt är enkel ur SFA:s synvinkel. |
| is_valid | bool | r | Hämtar ett värde som indikerar om detta objekt är giltigt. |
| null [static] | [IGeometry](/psd/python-net/aspose.gis.geometries/igeometry) | r | Hämtar en instans av null-geometri. |
| spatial_reference_system | [SpatialReferenceSystem](/psd/python-net/aspose.gis.spatialreferencing/spatialreferencesystem/) | r/w | Hämtar SpatialReferenceSystem för denna instans.<br/>            Denna egenskap kan vara <see langword=\"null\" />, om SpatialReferenceSystem inte är angivet.<br/>            Tilldelning av ett nytt SpatialReferenceSystem utför ingen koordinattransformation, endast referensen ändras. |
| start_point | [IPoint](/psd/python-net/aspose.gis.geometries/ipoint) | r | Returnerar en kopia av kurvans startpunkt. |
## **Methods**
| **Name** | **Beskrivning** |
| :- | :- |
| [add_point(point)](#add_point_point_1) | Lägger till en punkt i slutet av linjen. |
| [add_point(x, y)](#add_point_x_y_2) | Lägger till en punkt i slutet av linjen. |
| [add_point(x, y, z)](#add_point_x_y_z_3) | Lägger till en punkt i slutet av linjen. |
| [add_point(x, y, z, m)](#add_point_x_y_z_m_4) | Lägger till en punkt i slutet av linjen. |
| [as_binary()](#as_binary__5) | Översätter denna geometri till dess Well-Known Binary-representation. |
| [as_binary(variant)](#as_binary_variant_6) | Översätter denna geometri till dess Well-Known Binary-representation. |
| [as_image(output_path, width, height, renderer, symbolizer)](#as_image_output_path_width_height_renderer_symbolizer_7) | Exportera denna geometri till en bildrepresentation. |
| [as_image(output_path, width, height, renderer, symbolizer)](#as_image_output_path_width_height_renderer_symbolizer_8) | Exportera denna geometri till en bildrepresentation. |
| [as_image(width, height, renderer, symbolizer)](#as_image_width_height_renderer_symbolizer_9) | Exportera denna geometri till en bildrepresentation. |
| [as_text()](#as_text__10) | Översätter denna geometri till dess Well-Known Text-representation. |
| [as_text(variant)](#as_text_variant_11) | Översätter denna geometri till dess Well-Known Text-representation. |
| [as_text(variant, format)](#as_text_variant_format_12) | Översätter denna geometri till dess Well-Known Text-representation. |
| [clone()](#clone__13) | Klonar detta objekt. |
| [covered_by(other)](#covered_by_other_14) | Bestämmer om denna geometri täcks av en specificerad geometri. |
| [covers(other)](#covers_other_15) | Bestämmer om denna geometri täcker en specificerad geometri. |
| [crosses(other)](#crosses_other_16) | Bestämmer om denna geometri och en specificerad geometri skär varandra. |
| [difference(other)](#difference_other_17) | Subtraherar en specificerad geometri från denna geometri. |
| [disjoint(other)](#disjoint_other_18) | Bestämmer om denna geometri är disjunkt från en specificerad geometri. |
| [from_binary(wkb)](#from_binary_wkb_19) | Skapar en geometri från dess Well-Known Binary-representation. |
| [from_binary(wkb, spatial_reference_system)](#from_binary_wkb_spatial_reference_system_20) | Skapar en geometri från dess Well-Known Binary-representation. |
| [from_text(wkt)](#from_text_wkt_21) | Skapar en geometri från dess Well-Known Text-representation. |
| [from_text(wkt, spatial_reference_system)](#from_text_wkt_spatial_reference_system_22) | Skapar en geometri från dess Well-Known Text-representation. |
| [get_area()](#get_area__23) | Beräknar arean av denna geometri. |
| [get_buffer(distance, quadrant_segments)](#get_buffer_distance_quadrant_segments_24) | Beräknar ett buffertområde runt denna geometri. |
| [get_centroid()](#get_centroid__25) | Beräknar centroiden för denna geometri. |
| [get_convex_hull()](#get_convex_hull__26) | Beräknar den konvexa höljet för denna geometri. |
| [get_distance_to(other)](#get_distance_to_other_27) | Beräknar det minsta avståndet mellan denna geometri och en specificerad geometri. |
| [get_extent()](#get_extent__28) | Beräknar och returnerar ett omfång som avgränsar denna geometri. |
| [get_length()](#get_length__29) | Beräknar längden på denna geometri. |
| [intersection(other)](#intersection_other_30) | Bygger en skärning mellan denna geometri och en specificerad geometri. |
| [intersects(extent)](#intersects_extent_31) | Bestämmer om denna geometri skär ett specificerat omfång. |
| [intersects(other)](#intersects_other_32) | Bestämmer om denna geometri och en specificerad geometri skär varandra. |
| [is_clockwise()](#is_clockwise__33) | Bestämmer om ringen har medursvarvning. |
| [overlaps(other)](#overlaps_other_34) | Bestämmer om denna geometri överlappar med en specificerad geometri. |
| [relate(other, intersection_pattern_matrix)](#relate_other_intersection_pattern_matrix_35) | Bestämmer om DE-9IM-intersectionsmatrisen för denna geometri och en specificerad geometri matchar det angivna mönstret. |
| [replace_polygons_by_lines()](#replace_polygons_by_lines__36) | Hämtar polygoner som representeras som linjer i denna geometri. |
| reverse() | Vänder ordningen på punkterna i denna [LineString](/psd/python-net/aspose.gis.geometries/linestring/). |
| [round_m(digits)](#round_m_digits_37) | Avrundar M-koordinaten till ett specificerat antal decimaler. |
| [round_xy(digits)](#round_xy_digits_38) | Avrundar X- och Y-koordinaterna till ett specificerat antal decimaler. |
| [round_z(digits)](#round_z_digits_39) | Avrundar Z-koordinaten till ett specificerat antal decimaler. |
| set_empty() | Gör denna [Geometry](/psd/python-net/aspose.gis.geometries/geometry/) tom. |
| [spatially_contains(other)](#spatially_contains_other_40) | Bestämmer om denna geometri rumsligt innehåller en specificerad geometri. |
| [spatially_equals(other)](#spatially_equals_other_41) | Bestämmer om denna geometri är rumsligt lika med en specificerad geometri. |
| [sym_difference(other)](#sym_difference_other_42) | Skapar en symmetrisk differens mellan denna geometri och en specificerad geometri. |
| [to_editable()](#to_editable__43) | Hämtar en redigerbar kopia av denna geometri. |
| [to_linear_geometry()](#to_linear_geometry__44) | Hämtar en ungefärlig eller motsvarande icke‑kurv version av denna geometri med standard <c>tolerance</c>. |
| [to_linear_geometry(tolerance)](#to_linear_geometry_tolerance_45) | Hämtar en ungefärlig eller motsvarande icke‑kurv version av denna geometri med den specificerade <c>tolerance</c>. |
| [to_svg(extent)](#to_svg_extent_46) | Översätter denna geometri till Svg-representation. |
| [touches(other)](#touches_other_47) | Bestämmer om denna geometri och en specificerad geometri rör varandra. |
| [union(other)](#union_other_48) | Förenar denna geometri och en specificerad geometri. |
| [union(other)](#union_other_49) | Förenar denna geometri och en specificerad geometri. |
| [within(extent)](#within_extent_50) | Bestämmer om denna geometri ligger inom ett specificerat område. |
| [within(other)](#within_other_51) | Bestämmer om denna geometri ligger inom en specificerad geometri. |


### Constructor: LinearRing() {#LinearRing__1}


```
 LinearRing() 
```

Initierar en ny instans av klassen [LinearRing](/psd/python-net/aspose.gis.geometries/linearring/).

### Constructor: LinearRing(collection) {#LinearRing_collection_2}


```
 LinearRing(collection) 
```

Initierar en ny instans av klassen [LinearRing](/psd/python-net/aspose.gis.geometries/linearring/).

**Parameters:**

| Parameter | Typ | Beskrivning |
| :- | :- | :- |
| samling | System.Collections.Generic.IEnumerable<IPoint> | Samlingen av punkter. |

### Constructor: LinearRing(other) {#LinearRing_other_3}


```
 LinearRing(other) 
```

Initierar en ny instans av klassen [LinearRing](/psd/python-net/aspose.gis.geometries/linearring/).

**Parameters:**

| Parameter | Typ | Beskrivning |
| :- | :- | :- |
| other | [ILineString](/psd/python-net/aspose.gis.geometries/ilinestring) | Den andra linjen att kopiera data från. |

### Method: add_point(point) {#add_point_point_1}


```
 add_point(point) 
```

Lägger till en punkt i slutet av linjen.

**Parameters:**

| Parameter | Typ | Beskrivning |
| :- | :- | :- |
| point | [IPoint](/psd/python-net/aspose.gis.geometries/ipoint) | Punkten att lägga till. |

### Method: add_point(x, y) {#add_point_x_y_2}


```
 add_point(x, y) 
```

Lägger till en punkt i slutet av linjen.

**Parameters:**

| Parameter | Typ | Beskrivning |
| :- | :- | :- |
| x | double | Värdet för X-koordinaten. |
| y | double | Värdet för Y-koordinaten. |

### Method: add_point(x, y, z) {#add_point_x_y_z_3}


```
 add_point(x, y, z) 
```

Lägger till en punkt i slutet av linjen.

**Parameters:**

| Parameter | Typ | Beskrivning |
| :- | :- | :- |
| x | double | Värdet för X-koordinaten. |
| y | double | Värdet för Y-koordinaten. |
| z | double | Värdet för Z-koordinaten. |

### Method: add_point(x, y, z, m) {#add_point_x_y_z_m_4}


```
 add_point(x, y, z, m) 
```

Lägger till en punkt i slutet av linjen.

**Parameters:**

| Parameter | Typ | Beskrivning |
| :- | :- | :- |
| x | double | Värdet för X-koordinaten. |
| y | double | Värdet för Y-koordinaten. |
| z | double | Värdet för Z-koordinaten. |
| m | double | Värdet för M-koordinaten. |

### Method: as_binary() {#as_binary__5}


```
 as_binary() 
```

Översätter denna geometri till dess Well-Known Binary-representation.

**Returns**

| Typ | Beskrivning |
| :- | :- |
| byte | Well-Known Binary-representation av denna geometri. |


### Method: as_binary(variant) {#as_binary_variant_6}


```
 as_binary(variant) 
```

Översätter denna geometri till dess Well-Known Binary-representation.

**Parameters:**

| Parameter | Typ | Beskrivning |
| :- | :- | :- |
| variant | [WkbVariant](/psd/python-net/aspose.gis.geometries/wkbvariant) | Well-Known Binary-variant att använda. |

**Returns**

| Typ | Beskrivning |
| :- | :- |
| byte | Well-Known Binary-representation av denna geometri. |


### Method: as_image(output_path, width, height, renderer, symbolizer) {#as_image_output_path_width_height_renderer_symbolizer_7}


```
 as_image(output_path, width, height, renderer, symbolizer) 
```

Exportera denna geometri till en bildrepresentation.

**Parameters:**

| Parameter | Typ | Beskrivning |
| :- | :- | :- |
| output_path | [AbstractPath](/psd/python-net/aspose.gis/abstractpath) | Sökväg till den utgående bilden. |
| width | [Measurement](/psd/python-net/aspose.gis.rendering/measurement/) | Bredd på kartan. |
| height | [Measurement](/psd/python-net/aspose.gis.rendering/measurement/) | Höjd på kartan. |
| renderer | [Renderer](/psd/python-net/aspose.gis.rendering/renderer/) | Renderare att använda. |
| symbolizer | [VectorSymbolizer](/psd/python-net/aspose.gis.rendering.symbolizers/vectorsymbolizer/) | En symbolizer att använda för rendering. Om <see langword=\"null\" /> används standard‑symbolizer. |

### Method: as_image(output_path, width, height, renderer, symbolizer) {#as_image_output_path_width_height_renderer_symbolizer_8}


```
 as_image(output_path, width, height, renderer, symbolizer) 
```

Exportera denna geometri till en bildrepresentation.

**Parameters:**

| Parameter | Typ | Beskrivning |
| :- | :- | :- |
| output_path | string | Sökväg till den utgående bilden. |
| width | [Measurement](/psd/python-net/aspose.gis.rendering/measurement/) | Bredd på kartan. |
| height | [Measurement](/psd/python-net/aspose.gis.rendering/measurement/) | Höjd på kartan. |
| renderer | [Renderer](/psd/python-net/aspose.gis.rendering/renderer/) | Renderare att använda. |
| symbolizer | [VectorSymbolizer](/psd/python-net/aspose.gis.rendering.symbolizers/vectorsymbolizer/) | En symbolizer att använda för rendering. Om <see langword=\"null\" /> används standard‑symbolizer. |

### Method: as_image(width, height, renderer, symbolizer) {#as_image_width_height_renderer_symbolizer_9}


```
 as_image(width, height, renderer, symbolizer) 
```

Exportera denna geometri till en bildrepresentation.

**Parameters:**

| Parameter | Typ | Beskrivning |
| :- | :- | :- |
| width | [Measurement](/psd/python-net/aspose.gis.rendering/measurement/) | Bredd på kartan. |
| height | [Measurement](/psd/python-net/aspose.gis.rendering/measurement/) | Höjd på kartan. |
| renderer | [Renderer](/psd/python-net/aspose.gis.rendering/renderer/) | Renderare att använda. |
| symbolizer | [VectorSymbolizer](/psd/python-net/aspose.gis.rendering.symbolizers/vectorsymbolizer/) | En symbolizer att använda för rendering. Om <see langword=\"null\" /> används standard‑symbolizer. |

**Returns**

| Typ | Beskrivning |
| :- | :- |
| _io.BufferedRandom | Bilden som ström |


### Method: as_text() {#as_text__10}


```
 as_text() 
```

Översätter denna geometri till dess Well-Known Text-representation.

**Returns**

| Typ | Beskrivning |
| :- | :- |
| string | Well-Known Text-representation av denna geometri. |


### Method: as_text(variant) {#as_text_variant_11}


```
 as_text(variant) 
```

Översätter denna geometri till dess Well-Known Text-representation.

**Parameters:**

| Parameter | Typ | Beskrivning |
| :- | :- | :- |
| variant | [WktVariant](/psd/python-net/aspose.gis.geometries/wktvariant) | Well-Known Text-variant att använda. |

**Returns**

| Typ | Beskrivning |
| :- | :- |
| string | Well-Known Text-representation av denna geometri. |


### Method: as_text(variant, format) {#as_text_variant_format_12}


```
 as_text(variant, format) 
```

Översätter denna geometri till dess Well-Known Text-representation.

**Parameters:**

| Parameter | Typ | Beskrivning |
| :- | :- | :- |
| variant | [WktVariant](/psd/python-net/aspose.gis.geometries/wktvariant) | Well-Known Text-variant att använda. |
| format | [NumericFormat](/psd/python-net/aspose.gis/numericformat) | Koordinatformat för konvertering till sträng. Se [NumericFormat](/psd/python-net/aspose.gis/numericformat/) för att få det. |

**Returns**

| Typ | Beskrivning |
| :- | :- |
| string | Well-Known Text-representation av denna geometri. |


### Method: clone() {#clone__13}


```
 clone() 
```

Klonar detta objekt.

**Returns**

| Typ | Beskrivning |
| :- | :- |
| [Geometry](/psd/python-net/aspose.gis.geometries/geometry) | Klonen av detta objekt |


### Method: covered_by(other) {#covered_by_other_14}


```
 covered_by(other) 
```

Bestämmer om denna geometri täcks av en specificerad geometri.

**Parameters:**

| Parameter | Typ | Beskrivning |
| :- | :- | :- |
| other | [IGeometry](/psd/python-net/aspose.gis.geometries/igeometry) | En geometri. |

**Returns**

| Typ | Beskrivning |
| :- | :- |
| bool | <see langword=\"true\" /> om denna geometri är \"spatially covered by\" en annan geometri. <see langword=\"false\" /> annars. |


### Method: covers(other) {#covers_other_15}


```
 covers(other) 
```

Bestämmer om denna geometri täcker en specificerad geometri.

**Parameters:**

| Parameter | Typ | Beskrivning |
| :- | :- | :- |
| other | [IGeometry](/psd/python-net/aspose.gis.geometries/igeometry) | En geometri. |

**Returns**

| Typ | Beskrivning |
| :- | :- |
| bool | <see langword=\"true\" /> om denna geometri \"spatially covers\" en annan geometri. <see langword=\"false\" /> annars. |


### Method: crosses(other) {#crosses_other_16}


```
 crosses(other) 
```

Bestämmer om denna geometri och en specificerad geometri skär varandra.

**Parameters:**

| Parameter | Typ | Beskrivning |
| :- | :- | :- |
| other | [IGeometry](/psd/python-net/aspose.gis.geometries/igeometry) | En geometri. |

**Returns**

| Typ | Beskrivning |
| :- | :- |
| bool | <see langword=\"true\" /> om denna geometri \"spatially crosses\" en annan geometri. <see langword=\"false\" /> annars. |


### Method: difference(other) {#difference_other_17}


```
 difference(other) 
```

Subtraherar en specificerad geometri från denna geometri.

**Parameters:**

| Parameter | Typ | Beskrivning |
| :- | :- | :- |
| other | [IGeometry](/psd/python-net/aspose.gis.geometries/igeometry) | En geometri att subtrahera. |

**Returns**

| Typ | Beskrivning |
| :- | :- |
| [IGeometry](/psd/python-net/aspose.gis.geometries/igeometry) | En geometri som representerar skillnaden mellan denna geometri och ett argument. Resultatgeometrin innehåller<br/>            punktmängd som finns i denna geometri men inte i ett argument. |


### Method: disjoint(other) {#disjoint_other_18}


```
 disjoint(other) 
```

Bestämmer om denna geometri är disjunkt från en specificerad geometri.

**Parameters:**

| Parameter | Typ | Beskrivning |
| :- | :- | :- |
| other | [IGeometry](/psd/python-net/aspose.gis.geometries/igeometry) | En geometri. |

**Returns**

| Typ | Beskrivning |
| :- | :- |
| bool | <see langword=\"true\" /> om denna geometri är \"spatialt åtskild\" från en annan geometri. <see langword=\"false\" /> annars. |


### Method: from_binary(wkb)  [static] {#from_binary_wkb_19}


```
 from_binary(wkb) 
```

Skapar en geometri från dess Well-Known Binary-representation.

**Parameters:**

| Parameter | Typ | Beskrivning |
| :- | :- | :- |
| wkb | byte | Well-Known Binary-representation av en geometri. |

**Returns**

| Typ | Beskrivning |
| :- | :- |
| [IGeometry](/psd/python-net/aspose.gis.geometries/igeometry) | En geometri som representeras av argumentet. |


### Method: from_binary(wkb, spatial_reference_system)  [static] {#from_binary_wkb_spatial_reference_system_20}


```
 from_binary(wkb, spatial_reference_system) 
```

Skapar en geometri från dess Well-Known Binary-representation.

**Parameters:**

| Parameter | Typ | Beskrivning |
| :- | :- | :- |
| wkb | byte | Well-Known Binary-representation av en geometri. |
| spatial_reference_system | [SpatialReferenceSystem](/psd/python-net/aspose.gis.spatialreferencing/spatialreferencesystem/) | Spatialt referenssystem som ska tilldelas geometrin. |

**Returns**

| Typ | Beskrivning |
| :- | :- |
| [IGeometry](/psd/python-net/aspose.gis.geometries/igeometry) | En geometri som representeras av argumentet. |


### Method: from_text(wkt)  [static] {#from_text_wkt_21}


```
 from_text(wkt) 
```

Skapar en geometri från dess Well-Known Text-representation.

**Parameters:**

| Parameter | Typ | Beskrivning |
| :- | :- | :- |
| wkt | string | Well-Known Text-representation av en geometri. |

**Returns**

| Typ | Beskrivning |
| :- | :- |
| [IGeometry](/psd/python-net/aspose.gis.geometries/igeometry) | En geometri som representeras av argumentet. |


### Method: from_text(wkt, spatial_reference_system)  [static] {#from_text_wkt_spatial_reference_system_22}


```
 from_text(wkt, spatial_reference_system) 
```

Skapar en geometri från dess Well-Known Text-representation.

**Parameters:**

| Parameter | Typ | Beskrivning |
| :- | :- | :- |
| wkt | string | Well-Known Text-representation av en geometri. |
| spatial_reference_system | [SpatialReferenceSystem](/psd/python-net/aspose.gis.spatialreferencing/spatialreferencesystem/) | Spatialt referenssystem som ska tilldelas geometrin. |

**Returns**

| Typ | Beskrivning |
| :- | :- |
| [IGeometry](/psd/python-net/aspose.gis.geometries/igeometry) | En geometri som representeras av argumentet. |


### Method: get_area() {#get_area__23}


```
 get_area() 
```

Beräknar arean av denna geometri.

**Returns**

| Typ | Beskrivning |
| :- | :- |
| double | Arean av denna geometri.<br/>            Summan av områdena för elementen i denna geometri om denna geometri är en [GeometryCollection](/psd/python-net/aspose.gis.geometries/geometrycollection/). |


### Method: get_buffer(distance, quadrant_segments) {#get_buffer_distance_quadrant_segments_24}


```
 get_buffer(distance, quadrant_segments) 
```

Beräknar ett buffertområde runt denna geometri.

**Parameters:**

| Parameter | Typ | Beskrivning |
| :- | :- | :- |
| avstånd | double | Bredden på buffertregionen (i enheter för rumslig referens). |
| quadrant_segments | int | Antal segment som används för att approximera en 90-graders krökning.<br/>            Ju större detta tal är, desto bättre blir approximationen av kurvor.<br/>            Standardvärdet är 30. |

**Returns**

| Typ | Beskrivning |
| :- | :- |
| [IGeometry](/psd/python-net/aspose.gis.geometries/igeometry) | En geometri som representerar alla punkter som ligger inom ett specificerat avstånd från<br/>            denna geometri.<br/>            Resultattypen är antingen [Geometry.null](/psd/python-net/aspose.gis.geometries/geometry/), [IPolygon](/psd/python-net/aspose.gis.geometries/ipolygon/) eller [IMultiPolygon](/psd/python-net/aspose.gis.geometries/imultipolygon/). |


### Method: get_centroid() {#get_centroid__25}


```
 get_centroid() 
```

Beräknar centroiden för denna geometri.

**Returns**

| Typ | Beskrivning |
| :- | :- |
| [IPoint](/psd/python-net/aspose.gis.geometries/ipoint) | Centroiden för denna geometri. Om denna geometri är tom returneras en tom punkt.<br/>            Centroiden är lika med centroiden för de geometrier med högst dimension i denna geometri<br/>            (t.ex. om både punkter och linjer finns i geometrin, bidrar endast linjer till centroiden). |


### Method: get_convex_hull() {#get_convex_hull__26}


```
 get_convex_hull() 
```

Beräknar den konvexa höljet för denna geometri.

**Returns**

| Typ | Beskrivning |
| :- | :- |
| [IGeometry](/psd/python-net/aspose.gis.geometries/igeometry) | En geometri som representerar ett konvext hölje av denna geometri.<br/>            Om denna geometri saknar punkter är resultatet [Geometry.null](/psd/python-net/aspose.gis.geometries/geometry/).<br/>            Om denna geometri har endast en punkt är resultatet den punkten.<br/>            Om denna geometri har två punkter är resultatet en [ILineString](/psd/python-net/aspose.gis.geometries/ilinestring/) med punkterna.<br/>            Om denna geometri har tre eller fler punkter är resultatet en [ILinearRing](/psd/python-net/aspose.gis.geometries/ilinearring/) som representerar ett konvext<br/>            hölje runt alla geometripunkter. |


### Method: get_distance_to(other) {#get_distance_to_other_27}


```
 get_distance_to(other) 
```

Beräknar det minsta avståndet mellan denna geometri och en specificerad geometri.

**Parameters:**

| Parameter | Typ | Beskrivning |
| :- | :- | :- |
| other | [IGeometry](/psd/python-net/aspose.gis.geometries/igeometry) | En geometri att hitta avstånd till. |

**Returns**

| Typ | Beskrivning |
| :- | :- |
| double | Om båda geometrierna inte är [IGeometry.is_empty](/psd/python-net/aspose.gis.geometries/igeometry/) - ett avstånd mellan de närmaste punkterna i geometrierna.<br/>            Om minst en geometri är tom returneras -1. |


### Method: get_extent() {#get_extent__28}


```
 get_extent() 
```

Beräknar och returnerar ett omfång som avgränsar denna geometri.

**Returns**

| Typ | Beskrivning |
| :- | :- |
| [Extent](/psd/python-net/aspose.gis/extent) | En avgränsande omfattning av denna geometri. |


### Method: get_length() {#get_length__29}


```
 get_length() 
```

Beräknar längden på denna geometri.

**Returns**

| Typ | Beskrivning |
| :- | :- |
| double | Längden på denna geometri.<br/>            Omkretsen om detta är en [Polygon](/psd/python-net/aspose.gis.geometries/polygon/).<br/>            Summan av längderna för elementen i denna geometri om denna geometri är en [GeometryCollection](/psd/python-net/aspose.gis.geometries/geometrycollection/). |


### Method: intersection(other) {#intersection_other_30}


```
 intersection(other) 
```

Bygger en skärning mellan denna geometri och en specificerad geometri.

**Parameters:**

| Parameter | Typ | Beskrivning |
| :- | :- | :- |
| other | [IGeometry](/psd/python-net/aspose.gis.geometries/igeometry) | En geometri att beräkna skärning med. |

**Returns**

| Typ | Beskrivning |
| :- | :- |
| [IGeometry](/psd/python-net/aspose.gis.geometries/igeometry) | En geometri som representerar en skärning av denna geometri och ett argument. Resultatgeometrin innehåller<br/>            punktmängd som finns i både denna geometri och ett argument. |


### Method: intersects(extent) {#intersects_extent_31}


```
 intersects(extent) 
```

Bestämmer om denna geometri skär ett specificerat omfång.

**Parameters:**

| Parameter | Typ | Beskrivning |
| :- | :- | :- |
| extent | [Extent](/psd/python-net/aspose.gis/extent) | Omfattningen. |

**Returns**

| Typ | Beskrivning |
| :- | :- |
| bool | <see langword="true" /> om denna geometri skär avgränsningen; <see langword="false" /> annars. |


### Method: intersects(other) {#intersects_other_32}


```
 intersects(other) 
```

Bestämmer om denna geometri och en specificerad geometri skär varandra.

**Parameters:**

| Parameter | Typ | Beskrivning |
| :- | :- | :- |
| other | [IGeometry](/psd/python-net/aspose.gis.geometries/igeometry) | En geometri. |

**Returns**

| Typ | Beskrivning |
| :- | :- |
| bool | <see langword="true" /> om denna geometri "spatialt skär" en annan geometri. <see langword="false" /> annars. |


### Method: is_clockwise() {#is_clockwise__33}


```
 is_clockwise() 
```

Bestämmer om ringen har medursvarvning.

**Returns**

| Typ | Beskrivning |
| :- | :- |
| bool | <see langword="true" /> if clockwise; otherwise <see langword="false" />. |


### Method: overlaps(other) {#overlaps_other_34}


```
 overlaps(other) 
```

Bestämmer om denna geometri överlappar med en specificerad geometri.

**Parameters:**

| Parameter | Typ | Beskrivning |
| :- | :- | :- |
| other | [IGeometry](/psd/python-net/aspose.gis.geometries/igeometry) | En geometri. |

**Returns**

| Typ | Beskrivning |
| :- | :- |
| bool | <see langword="true" /> om denna geometri "spatialt överlappar" en annan geometri. <see langword="false" /> annars. |


### Method: relate(other, intersection_pattern_matrix) {#relate_other_intersection_pattern_matrix_35}


```
 relate(other, intersection_pattern_matrix) 
```

Bestämmer om DE-9IM-intersectionsmatrisen för denna geometri och en specificerad geometri matchar det angivna mönstret.

**Parameters:**

| Parameter | Typ | Beskrivning |
| :- | :- | :- |
| other | [IGeometry](/psd/python-net/aspose.gis.geometries/igeometry) | En geometri. |
| intersection_pattern_matrix | string | Ett mönster att matcha mot.<br/>            Detta bör vara en sträng med längd lika med 9.<br/>            Varje tecken i strängen representerar förväntad dimension av en skärning:<br/>            <ul><br/>            <li>tecken 0 - mellan geometriernas interiörer.</li><br/>            <li>tecken 1 - mellan interiören av denna geometri och gränsen av en annan geometri.</li><br/>            <li>tecken 2 - mellan interiören av denna geometri och exteriören av en annan geometri.</li><br/>            <li>tecken 3 - mellan gränsen av denna geometri och interiören av en annan geometri.</li><br/>            <li>tecken 4 - mellan geometriernas gränser.</li><br/>            <li>tecken 5 - mellan gränsen av denna geometri och exteriören av en annan geometri.</li><br/>            <li>tecken 6 - mellan exteriören av denna geometri och interiören av en annan geometri.</li><br/>            <li>tecken 7 - mellan exteriören av denna geometri och gränsen av en annan geometri.</li><br/>            <li>tecken 8 - mellan geometriernas exteriörer.</li><br/>            </ul><br/>            Möjliga värden för varje tecken är:<br/>            <ul><br/>            <li>* - vilket värde som helst;</li><br/>            <li>F - ingen skärning;</li><br/>            <li>T - någon skärning;</li><br/>            <li>0 - punktskärning (t.ex. gemensam punkt);</li><br/>            <li>1 - linjeskärning (t.ex. gemensam linjesegment);</li><br/>            <li>2 - områdesskärning (t.ex. gemensam del av polygon);</li><br/>            </ul><br/>            Till exempel betyder ett skärningsmönster "F0*******" att det inte får finnas någon skärning mellan geometriernas interiörer<br/>            och att skärningen mellan geometriernas gränser måste vara en punkt.<br/>            Se OpenGIS Simple Features Specification för mer detaljer om skärningsmatrisens mönster. |

**Returns**

| Typ | Beskrivning |
| :- | :- |
| bool | <see langword="true" /> om denna skärningsmatris matchar mönstret; <see langword="false" /> annars. |


### Method: replace_polygons_by_lines() {#replace_polygons_by_lines__36}


```
 replace_polygons_by_lines() 
```

Hämtar polygoner som representeras som linjer i denna geometri.

**Returns**

| Typ | Beskrivning |
| :- | :- |
| [IGeometry](/psd/python-net/aspose.gis.geometries/igeometry) | En geometri som inte har några polygongeometrier. Följande transformationer tillämpas:<br/>            <ul><br/>            <li> [GeometryType.POLYGON](/psd/python-net/aspose.gis.geometries/geometrytype/)s linjäriseras<br/>            (omvandlas till [GeometryType.LINE_STRING](/psd/python-net/aspose.gis.geometries/geometrytype/)s)</li><br/>            <li>[GeometryType.MULTI_POLYGON](/psd/python-net/aspose.gis.geometries/geometrytype/)s slås ihop till [GeometryType.MULTI_LINE_STRING](/psd/python-net/aspose.gis.geometries/geometrytype/)s</li><br/>            </ul> |


### Method: round_m(digits) {#round_m_digits_37}


```
 round_m(digits) 
```

Avrundar M-koordinaten till ett specificerat antal decimaler.

**Parameters:**

| Parameter | Typ | Beskrivning |
| :- | :- | :- |
| siffror | int | Antal decimaler. |

### Method: round_xy(digits) {#round_xy_digits_38}


```
 round_xy(digits) 
```

Avrundar X- och Y-koordinaterna till ett specificerat antal decimaler.

**Parameters:**

| Parameter | Typ | Beskrivning |
| :- | :- | :- |
| siffror | int | Antal decimaler. |

### Method: round_z(digits) {#round_z_digits_39}


```
 round_z(digits) 
```

Avrundar Z-koordinaten till ett specificerat antal decimaler.

**Parameters:**

| Parameter | Typ | Beskrivning |
| :- | :- | :- |
| siffror | int | Antal decimaler. |

### Method: spatially_contains(other) {#spatially_contains_other_40}


```
 spatially_contains(other) 
```

Bestämmer om denna geometri rumsligt innehåller en specificerad geometri.

**Parameters:**

| Parameter | Typ | Beskrivning |
| :- | :- | :- |
| other | [IGeometry](/psd/python-net/aspose.gis.geometries/igeometry) | En geometri. |

**Returns**

| Typ | Beskrivning |
| :- | :- |
| bool | <see langword="true" /> om denna geometri "spatialt innehåller" en annan geometri. <see langword="false" /> annars. |


### Method: spatially_equals(other) {#spatially_equals_other_41}


```
 spatially_equals(other) 
```

Bestämmer om denna geometri är rumsligt lika med en specificerad geometri.

**Parameters:**

| Parameter | Typ | Beskrivning |
| :- | :- | :- |
| other | [IGeometry](/psd/python-net/aspose.gis.geometries/igeometry) | En geometri. |

**Returns**

| Typ | Beskrivning |
| :- | :- |
| bool | <see langword="true" /> om denna geometri "spatialt är lika med" den angivna geometrin. <see langword="false" /> annars. |


### Method: sym_difference(other) {#sym_difference_other_42}


```
 sym_difference(other) 
```

Skapar en symmetrisk differens mellan denna geometri och en specificerad geometri.

**Parameters:**

| Parameter | Typ | Beskrivning |
| :- | :- | :- |
| other | [IGeometry](/psd/python-net/aspose.gis.geometries/igeometry) | En geometri att beräkna symmetrisk differens med. |

**Returns**

| Typ | Beskrivning |
| :- | :- |
| [IGeometry](/psd/python-net/aspose.gis.geometries/igeometry) | En geometri som representerar en symmetrisk differens av denna geometri och ett argument. Resultatgeometrin innehåller<br/>            punktmängd som finns i en av geometrierna men inte i båda. |


### Method: to_editable() {#to_editable__43}


```
 to_editable() 
```

Hämtar en redigerbar kopia av denna geometri.

**Returns**

| Typ | Beskrivning |
| :- | :- |
| [LinearRing](/psd/python-net/aspose.gis.geometries/linearring) | En redigerbar kopia av denna geometri. |


### Method: to_linear_geometry() {#to_linear_geometry__44}


```
 to_linear_geometry() 
```

Hämtar en ungefärlig eller motsvarande icke‑kurv version av denna geometri med standard <c>tolerance</c>.

**Returns**

| Typ | Beskrivning |
| :- | :- |
| [ILineString](/psd/python-net/aspose.gis.geometries/ilinestring) | En [ILineString](/psd/python-net/aspose.gis.geometries/ilinestring/) som approximerar eller är ekvivalent med denna kurva.<br/>            Detta är motsvarigheten till <DOM Element: class at 0x2a1791540d0>.ICurve.to_linear_geometry()(float) med<br/>            standard <c>tolerance</c>. Standardvärdet för <c>tolerance</c> beror på [SpatialReferenceSystem](/psd/python-net/aspose.gis.spatialreferencing/spatialreferencesystem/) för denna geometri:<br/>            <ul><br/>            <li> För projicerade SRS är toleransen 0.001 meter (i SRS-enheter) </li><br/>            <li> För geografiska SRS är toleransen <c>1e-5</c> grader (i SRS-enheter) </li><br/>            <li> För okända SRS är toleransen <c>1e-5</c> </li><br/>            </ul><br/>            För mer detaljer om vilka transformationer som tillämpas, se specifikationen för <DOM Element: class at 0x2a1791540d0>.ICurve.to_linear_geometry()(float). |


### Method: to_linear_geometry(tolerance) {#to_linear_geometry_tolerance_45}


```
 to_linear_geometry(tolerance) 
```

Hämtar en ungefärlig eller motsvarande icke‑kurv version av denna geometri med den specificerade <c>tolerance</c>.

**Parameters:**

| Parameter | Typ | Beskrivning |
| :- | :- | :- |
| tolerans | double | Den <c>tolerance</c> som ska användas. Resultatet garanteras vara mindre än <c>tolerance</c> från den<br/>             krökta geometrin, såvida inte antalet punkter som behövs för att linjärisera geometrin överstiger per‑kvadrant‑maximaltalet,<br/>             som för närvarande är 10000 punkter. |

**Returns**

| Typ | Beskrivning |
| :- | :- |
| [ILineString](/psd/python-net/aspose.gis.geometries/ilinestring) | En [ILineString](/psd/python-net/aspose.gis.geometries/ilinestring/) som approximerar eller är ekvivalent med denna kurva:<br/>             <ul><br/>             Om detta objekt är [ILineString](/psd/python-net/aspose.gis.geometries/ilinestring/) självt är resultatet ekvivalent med detta objekt<br/>             Om detta objekt är [ICircularString](/psd/python-net/aspose.gis.geometries/icircularstring/) är resultatet den cirkulära strängen linjäriserad med den angivna <paramref name=\"tolerance\" /><br/>             Om detta objekt är [ICompoundCurve](/psd/python-net/aspose.gis.geometries/icompoundcurve/) - alla kurvor från den linjäriseras och sedan sammanfogas till en [ILineString](/psd/python-net/aspose.gis.geometries/ilinestring/)<br/>            </ul> |


### Method: to_svg(extent) {#to_svg_extent_46}


```
 to_svg(extent) 
```

Översätter denna geometri till Svg-representation.

**Parameters:**

| Parameter | Typ | Beskrivning |
| :- | :- | :- |
| extent | [Extent](/psd/python-net/aspose.gis/extent) | Omfång för översättning av denna geometri till Svg |

**Returns**

| Typ | Beskrivning |
| :- | :- |
| string | Svg-representationen. |


### Method: touches(other) {#touches_other_47}


```
 touches(other) 
```

Bestämmer om denna geometri och en specificerad geometri rör varandra.

**Parameters:**

| Parameter | Typ | Beskrivning |
| :- | :- | :- |
| other | [IGeometry](/psd/python-net/aspose.gis.geometries/igeometry) | En geometri. |

**Returns**

| Typ | Beskrivning |
| :- | :- |
| bool | <see langword="true" /> om denna geometri "spatially touches" en annan geometri. <see langword="false" /> annars. |


### Method: union(other) {#union_other_48}


```
 union(other) 
```

Förenar denna geometri och en specificerad geometri.

**Parameters:**

| Parameter | Typ | Beskrivning |
| :- | :- | :- |
| other | [IGeometry](/psd/python-net/aspose.gis.geometries/igeometry) | En geometri att förena med. |

**Returns**

| Typ | Beskrivning |
| :- | :- |
| [IGeometry](/psd/python-net/aspose.gis.geometries/igeometry) | En geometri som representerar en union av denna geometri och ett argument. Resultatgeometrin innehåller<br/>            punktmängd som finns i denna geometri eller i ett argument. |


### Method: union(other) {#union_other_49}


```
 union(other) 
```

Förenar denna geometri och en specificerad geometri.

**Parameters:**

| Parameter | Typ | Beskrivning |
| :- | :- | :- |
| other | [IGeometry[]](/psd/python-net/aspose.gis.geometries/igeometry) | En geometri att förena med. |

**Returns**

| Typ | Beskrivning |
| :- | :- |
| [IGeometry](/psd/python-net/aspose.gis.geometries/igeometry) | En geometri som representerar en union av denna geometri och ett argument. Resultatgeometrin innehåller<br/>            punktmängd som finns i denna geometri eller i ett argument. |


### Method: within(extent) {#within_extent_50}


```
 within(extent) 
```

Bestämmer om denna geometri ligger inom ett specificerat område.

**Parameters:**

| Parameter | Typ | Beskrivning |
| :- | :- | :- |
| extent | [Extent](/psd/python-net/aspose.gis/extent) | Omfattningen. |

**Returns**

| Typ | Beskrivning |
| :- | :- |
| bool | <see langword="true" /> om denna geometri är inom omfånget; <see langword="false" /> annars. |


### Method: within(other) {#within_other_51}


```
 within(other) 
```

Bestämmer om denna geometri ligger inom en specificerad geometri.

**Parameters:**

| Parameter | Typ | Beskrivning |
| :- | :- | :- |
| other | [IGeometry](/psd/python-net/aspose.gis.geometries/igeometry) | En geometri. |

**Returns**

| Typ | Beskrivning |
| :- | :- |
| bool | <see langword="true" /> om denna geometri är "spatially within" en annan geometri. <see langword="false" /> annars. |


