---
title: "Point-klass"
type: docs
weight: 300
url: /sv/python-net/aspose.gis.geometries/point/
---

**Summary:** A [Point](/psd/python-net/aspose.gis.geometries/point/) represents a single location in coordinate space.

**Module:** [aspose.gis.geometries](/psd/python-net/aspose.gis.geometries/)

**Full Name:** aspose.gis.geometries.Point

**Inheritance:** IGeometry, IPoint, Geometry

**Aspose.PSD Version:** 25.9.0

## **Constructors**
| **Name** | **Beskrivning** |
| :- | :- |
| [Point()](#Point__1) | Initierar en ny instans av klassen [Point](/psd/python-net/aspose.gis.geometries/point/). |
| [Point(other)](#Point_other_2) | Initierar en ny instans av klassen [Point](/psd/python-net/aspose.gis.geometries/point/). |
| [Point(x, y)](#Point_x_y_3) | Initierar en ny instans av klassen [Point](/psd/python-net/aspose.gis.geometries/point/). |
| [Point(x, y, z)](#Point_x_y_z_4) | Initierar en ny instans av klassen [Point](/psd/python-net/aspose.gis.geometries/point/). |
| [Point(x, y, z, m)](#Point_x_y_z_m_5) | Initierar en ny instans av klassen [Point](/psd/python-net/aspose.gis.geometries/point/). |
## **Properties**
| **Name** | **Type** | **Access** | **Beskrivning** |
| :- | :- | :- | :- |
| coordinate_dimension | int | r | Hämtar antalet koordinatdimensioner för detta [Geometry](/psd/python-net/aspose.gis.geometries/geometry/). |
| dimension | [GeometryDimension](/psd/python-net/aspose.gis.geometries/geometrydimension) | r | Hämtar den topologiska dimensionen för detta [Geometry](/psd/python-net/aspose.gis.geometries/geometry/). |
| geometry_type | [GeometryType](/psd/python-net/aspose.gis.geometries/geometrytype) | r | Hämtar geometrins typ. |
| has_curve_geometry | bool | r | Hämtar ett värde som indikerar om denna geometri är eller innehåller kurvgeometri (inte linjär). |
| has_m | bool | r/w | Hämtar ett värde som indikerar om denna instans har en M-koordinat. |
| has_z | bool | r/w | Hämtar ett värde som indikerar om detta objekt har Z-koordinat. |
| is_empty | bool | r | Hämtar ett värde som indikerar om detta objekt är tomt. |
| is_simple | bool | r | Hämtar ett värde som indikerar om detta objekt är enkel ur SFA:s synvinkel. |
| is_valid | bool | r | Hämtar ett värde som indikerar om detta objekt är giltigt. |
| m | double | r/w | Hämtar eller anger ett värde för m-koordinaten. |
| null [static] | [IGeometry](/psd/python-net/aspose.gis.geometries/igeometry) | r | Hämtar en instans av null-geometri. |
| spatial_reference_system | [SpatialReferenceSystem](/psd/python-net/aspose.gis.spatialreferencing/spatialreferencesystem/) | r/w | Hämtar SpatialReferenceSystem för detta objekt.<br/>            Denna egenskap kan vara <see langword=\"null\" />, om SpatialReferenceSystem är okänt.<br/>            Tilldelning av ett nytt SpatialReferenceSystem kommer inte att utföra någon koordinattransformation, endast referensen kommer att ändras. |
| x | double | r/w | Hämtar eller anger ett värde för x-koordinaten. |
| y | double | r/w | Hämtar eller anger ett värde för y-koordinaten. |
| z | double | r/w | Hämtar eller anger ett värde för z-koordinaten. |
## **Methods**
| **Name** | **Beskrivning** |
| :- | :- |
| [as_binary()](#as_binary__1) | Översätter denna geometri till dess Well-Known Binary-representation. |
| [as_binary(variant)](#as_binary_variant_2) | Översätter denna geometri till dess Well-Known Binary-representation. |
| [as_image(output_path, width, height, renderer, symbolizer)](#as_image_output_path_width_height_renderer_symbolizer_3) | Exportera denna geometri till en bildrepresentation. |
| [as_image(output_path, width, height, renderer, symbolizer)](#as_image_output_path_width_height_renderer_symbolizer_4) | Exportera denna geometri till en bildrepresentation. |
| [as_image(width, height, renderer, symbolizer)](#as_image_width_height_renderer_symbolizer_5) | Exportera denna geometri till en bildrepresentation. |
| [as_text()](#as_text__6) | Översätter denna geometri till dess Well-Known Text-representation. |
| [as_text(variant)](#as_text_variant_7) | Översätter denna geometri till dess Well-Known Text-representation. |
| [as_text(variant, format)](#as_text_variant_format_8) | Översätter denna geometri till dess Well-Known Text-representation. |
| [clone()](#clone__9) | Klonar detta objekt. |
| [covered_by(other)](#covered_by_other_10) | Bestämmer om denna geometri täcks av en specificerad geometri. |
| [covers(other)](#covers_other_11) | Bestämmer om denna geometri täcker en specificerad geometri. |
| [crosses(other)](#crosses_other_12) | Bestämmer om denna geometri och en specificerad geometri skär varandra. |
| [difference(other)](#difference_other_13) | Subtraherar en specificerad geometri från denna geometri. |
| [disjoint(other)](#disjoint_other_14) | Bestämmer om denna geometri är disjunkt från en specificerad geometri. |
| [from_binary(wkb)](#from_binary_wkb_15) | Skapar en geometri från dess Well-Known Binary-representation. |
| [from_binary(wkb, spatial_reference_system)](#from_binary_wkb_spatial_reference_system_16) | Skapar en geometri från dess Well-Known Binary-representation. |
| [from_text(wkt)](#from_text_wkt_17) | Skapar en geometri från dess Well-Known Text-representation. |
| [from_text(wkt, spatial_reference_system)](#from_text_wkt_spatial_reference_system_18) | Skapar en geometri från dess Well-Known Text-representation. |
| [get_area()](#get_area__19) | Beräknar arean av denna geometri. |
| [get_buffer(distance, quadrant_segments)](#get_buffer_distance_quadrant_segments_20) | Beräknar ett buffertområde runt denna geometri. |
| [get_centroid()](#get_centroid__21) | Beräknar centroiden för denna geometri. |
| [get_convex_hull()](#get_convex_hull__22) | Beräknar den konvexa höljet för denna geometri. |
| [get_distance_to(other)](#get_distance_to_other_23) | Beräknar det minsta avståndet mellan denna geometri och en specificerad geometri. |
| [get_extent()](#get_extent__24) | Beräknar och returnerar ett omfång som avgränsar denna geometri. |
| [get_length()](#get_length__25) | Beräknar längden på denna geometri. |
| [intersection(other)](#intersection_other_26) | Bygger en skärning mellan denna geometri och en specificerad geometri. |
| [intersects(extent)](#intersects_extent_27) | Bestämmer om denna geometri skär ett specificerat omfång. |
| [intersects(other)](#intersects_other_28) | Bestämmer om denna geometri och en specificerad geometri skär varandra. |
| [overlaps(other)](#overlaps_other_29) | Bestämmer om denna geometri överlappar med en specificerad geometri. |
| [relate(other, intersection_pattern_matrix)](#relate_other_intersection_pattern_matrix_30) | Bestämmer om DE-9IM-intersectionsmatrisen för denna geometri och en specificerad geometri matchar det angivna mönstret. |
| [replace_polygons_by_lines()](#replace_polygons_by_lines__31) | Hämtar polygoner som representeras som linjer i denna geometri. |
| [round_m(digits)](#round_m_digits_32) | Avrundar M-koordinaten till ett specificerat antal decimaler. |
| [round_xy(digits)](#round_xy_digits_33) | Avrundar X- och Y-koordinaterna till ett specificerat antal decimaler. |
| [round_z(digits)](#round_z_digits_34) | Avrundar Z-koordinaten till ett specificerat antal decimaler. |
| set_empty() | Gör denna [Geometry](/psd/python-net/aspose.gis.geometries/geometry/) tom. |
| [spatially_contains(other)](#spatially_contains_other_35) | Bestämmer om denna geometri rumsligt innehåller en specificerad geometri. |
| [spatially_equals(other)](#spatially_equals_other_36) | Bestämmer om denna geometri är rumsligt lika med en specificerad geometri. |
| [sym_difference(other)](#sym_difference_other_37) | Skapar en symmetrisk differens mellan denna geometri och en specificerad geometri. |
| [to_editable()](#to_editable__38) | Hämtar en redigerbar kopia av denna geometri. |
| [to_linear_geometry()](#to_linear_geometry__39) | Hämtar en ungefärlig eller motsvarande icke‑kurv version av denna geometri med standard <c>tolerance</c>. |
| [to_linear_geometry(tolerance)](#to_linear_geometry_tolerance_40) | Hämtar en ungefärlig eller motsvarande icke‑kurv version av denna geometri med den specificerade <c>tolerance</c>. |
| [to_svg(extent)](#to_svg_extent_41) | Översätter denna geometri till Svg-representation. |
| [touches(other)](#touches_other_42) | Bestämmer om denna geometri och en specificerad geometri rör varandra. |
| [union(other)](#union_other_43) | Förenar denna geometri och en specificerad geometri. |
| [union(other)](#union_other_44) | Förenar denna geometri och en specificerad geometri. |
| [within(extent)](#within_extent_45) | Bestämmer om denna geometri ligger inom ett specificerat område. |
| [within(other)](#within_other_46) | Bestämmer om denna geometri ligger inom en specificerad geometri. |


### Constructor: Point() {#Point__1}


```
 Point() 
```

Initierar en ny instans av klassen [Point](/psd/python-net/aspose.gis.geometries/point/).

### Constructor: Point(other) {#Point_other_2}


```
 Point(other) 
```

Initierar en ny instans av klassen [Point](/psd/python-net/aspose.gis.geometries/point/).

**Parameters:**

| Parameter | Typ | Beskrivning |
| :- | :- | :- |
| other | [IPoint](/psd/python-net/aspose.gis.geometries/ipoint) | Den andra [IPoint](/psd/python-net/aspose.gis.geometries/ipoint/) att kopiera data från. |

### Constructor: Point(x, y) {#Point_x_y_3}


```
 Point(x, y) 
```

Initierar en ny instans av klassen [Point](/psd/python-net/aspose.gis.geometries/point/).

**Parameters:**

| Parameter | Typ | Beskrivning |
| :- | :- | :- |
| x | double | Värdet för X-koordinaten. |
| y | double | Värdet för Y-koordinaten. |

### Constructor: Point(x, y, z) {#Point_x_y_z_4}


```
 Point(x, y, z) 
```

Initierar en ny instans av klassen [Point](/psd/python-net/aspose.gis.geometries/point/).

**Parameters:**

| Parameter | Typ | Beskrivning |
| :- | :- | :- |
| x | double | Värdet för X-koordinaten. |
| y | double | Värdet för Y-koordinaten. |
| z | double | Värdet för Z-koordinaten. |

### Constructor: Point(x, y, z, m) {#Point_x_y_z_m_5}


```
 Point(x, y, z, m) 
```

Initierar en ny instans av klassen [Point](/psd/python-net/aspose.gis.geometries/point/).

**Parameters:**

| Parameter | Typ | Beskrivning |
| :- | :- | :- |
| x | double | Värdet för X-koordinaten. |
| y | double | Värdet för Y-koordinaten. |
| z | double | Värdet för Z-koordinaten. |
| m | double | Värdet för M-koordinaten. |

### Method: as_binary() {#as_binary__1}


```
 as_binary() 
```

Översätter denna geometri till dess Well-Known Binary-representation.

**Returns**

| Typ | Beskrivning |
| :- | :- |
| byte | Well-Known Binary-representation av denna geometri. |


### Method: as_binary(variant) {#as_binary_variant_2}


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


### Method: as_image(output_path, width, height, renderer, symbolizer) {#as_image_output_path_width_height_renderer_symbolizer_3}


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

### Method: as_image(output_path, width, height, renderer, symbolizer) {#as_image_output_path_width_height_renderer_symbolizer_4}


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

### Method: as_image(width, height, renderer, symbolizer) {#as_image_width_height_renderer_symbolizer_5}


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


### Method: as_text() {#as_text__6}


```
 as_text() 
```

Översätter denna geometri till dess Well-Known Text-representation.

**Returns**

| Typ | Beskrivning |
| :- | :- |
| string | Well-Known Text-representation av denna geometri. |


### Method: as_text(variant) {#as_text_variant_7}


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


### Method: as_text(variant, format) {#as_text_variant_format_8}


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


### Method: clone() {#clone__9}


```
 clone() 
```

Klonar detta objekt.

**Returns**

| Typ | Beskrivning |
| :- | :- |
| [Geometry](/psd/python-net/aspose.gis.geometries/geometry) | Klonen av detta objekt |


### Method: covered_by(other) {#covered_by_other_10}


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


### Method: covers(other) {#covers_other_11}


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


### Method: crosses(other) {#crosses_other_12}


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


### Method: difference(other) {#difference_other_13}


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


### Method: disjoint(other) {#disjoint_other_14}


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


### Method: from_binary(wkb)  [static] {#from_binary_wkb_15}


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


### Method: from_binary(wkb, spatial_reference_system)  [static] {#from_binary_wkb_spatial_reference_system_16}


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


### Method: from_text(wkt)  [static] {#from_text_wkt_17}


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


### Method: from_text(wkt, spatial_reference_system)  [static] {#from_text_wkt_spatial_reference_system_18}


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


### Method: get_area() {#get_area__19}


```
 get_area() 
```

Beräknar arean av denna geometri.

**Returns**

| Typ | Beskrivning |
| :- | :- |
| double | Arean av denna geometri.<br/>            Summan av områdena för elementen i denna geometri om denna geometri är en [GeometryCollection](/psd/python-net/aspose.gis.geometries/geometrycollection/). |


### Method: get_buffer(distance, quadrant_segments) {#get_buffer_distance_quadrant_segments_20}


```
 get_buffer(distance, quadrant_segments) 
```

Beräknar ett buffertområde runt denna geometri.

**Parameters:**

| Parameter | Typ | Beskrivning |
| :- | :- | :- |
| avstånd | double | Bredden på buffertregionen. |
| quadrant_segments | int | Antal segment som används för att approximera en 90-graders krökning.<br/>            Ju större detta tal är, desto bättre blir approximationen av kurvor.<br/>            Standardvärdet är 30. |

**Returns**

| Typ | Beskrivning |
| :- | :- |
| [IGeometry](/psd/python-net/aspose.gis.geometries/igeometry) | En geometri som representerar alla punkter som ligger inom ett specificerat avstånd från<br/>            denna geometri.<br/>            Resultattypen är antingen [Geometry.null](/psd/python-net/aspose.gis.geometries/geometry/), [IPolygon](/psd/python-net/aspose.gis.geometries/ipolygon/) eller [IMultiPolygon](/psd/python-net/aspose.gis.geometries/imultipolygon/). |


### Method: get_centroid() {#get_centroid__21}


```
 get_centroid() 
```

Beräknar centroiden för denna geometri.

**Returns**

| Typ | Beskrivning |
| :- | :- |
| [IPoint](/psd/python-net/aspose.gis.geometries/ipoint) | Centroiden för denna geometri. Om denna geometri är tom returneras en tom punkt.<br/>            Centroiden är lika med centroiden för de geometrier med högst dimension i denna geometri<br/>            (t.ex. om både punkter och linjer finns i geometrin, bidrar endast linjer till centroiden). |


### Method: get_convex_hull() {#get_convex_hull__22}


```
 get_convex_hull() 
```

Beräknar den konvexa höljet för denna geometri.

**Returns**

| Typ | Beskrivning |
| :- | :- |
| [IGeometry](/psd/python-net/aspose.gis.geometries/igeometry) | En geometri som representerar ett konvext hölje av denna geometri.<br/>            Om denna geometri saknar punkter är resultatet [Geometry.null](/psd/python-net/aspose.gis.geometries/geometry/).<br/>            Om denna geometri har endast en punkt är resultatet den punkten.<br/>            Om denna geometri har två punkter är resultatet en [ILineString](/psd/python-net/aspose.gis.geometries/ilinestring/) med punkterna.<br/>            Om denna geometri har tre eller fler punkter är resultatet en [ILinearRing](/psd/python-net/aspose.gis.geometries/ilinearring/) som representerar ett konvext<br/>            hölje runt alla geometripunkter. |


### Method: get_distance_to(other) {#get_distance_to_other_23}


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
| double | Om båda geometrierna inte är [Geometry.is_empty](/psd/python-net/aspose.gis.geometries/geometry/) - ett avstånd mellan de närmaste punkterna i geometrierna.<br/>            Om minst en geometri är tom returneras -1. |


### Method: get_extent() {#get_extent__24}


```
 get_extent() 
```

Beräknar och returnerar ett omfång som avgränsar denna geometri.

**Returns**

| Typ | Beskrivning |
| :- | :- |
| [Extent](/psd/python-net/aspose.gis/extent) | En avgränsande omfattning av denna geometri. |


### Method: get_length() {#get_length__25}


```
 get_length() 
```

Beräknar längden på denna geometri.

**Returns**

| Typ | Beskrivning |
| :- | :- |
| double | Längden på denna geometri.<br/>            Omkretsen om detta är en [Polygon](/psd/python-net/aspose.gis.geometries/polygon/).<br/>            Summan av längderna för elementen i denna geometri om denna geometri är en [GeometryCollection](/psd/python-net/aspose.gis.geometries/geometrycollection/). |


### Method: intersection(other) {#intersection_other_26}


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


### Method: intersects(extent) {#intersects_extent_27}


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


### Method: intersects(other) {#intersects_other_28}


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


### Method: overlaps(other) {#overlaps_other_29}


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


### Method: relate(other, intersection_pattern_matrix) {#relate_other_intersection_pattern_matrix_30}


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


### Method: replace_polygons_by_lines() {#replace_polygons_by_lines__31}


```
 replace_polygons_by_lines() 
```

Hämtar polygoner som representeras som linjer i denna geometri.

**Returns**

| Typ | Beskrivning |
| :- | :- |
| [IGeometry](/psd/python-net/aspose.gis.geometries/igeometry) | En geometri som inte har några polygongeometrier. Följande transformationer tillämpas:<br/>            <ul><br/>            <li> [GeometryType.POLYGON](/psd/python-net/aspose.gis.geometries/geometrytype/)s linjäriseras<br/>            (omvandlas till [GeometryType.LINE_STRING](/psd/python-net/aspose.gis.geometries/geometrytype/)s)</li><br/>            <li>[GeometryType.MULTI_POLYGON](/psd/python-net/aspose.gis.geometries/geometrytype/)s slås ihop till [GeometryType.MULTI_LINE_STRING](/psd/python-net/aspose.gis.geometries/geometrytype/)s</li><br/>            </ul> |


### Method: round_m(digits) {#round_m_digits_32}


```
 round_m(digits) 
```

Avrundar M-koordinaten till ett specificerat antal decimaler.

**Parameters:**

| Parameter | Typ | Beskrivning |
| :- | :- | :- |
| siffror | int | Antal decimaler. |

### Method: round_xy(digits) {#round_xy_digits_33}


```
 round_xy(digits) 
```

Avrundar X- och Y-koordinaterna till ett specificerat antal decimaler.

**Parameters:**

| Parameter | Typ | Beskrivning |
| :- | :- | :- |
| siffror | int | Antal decimaler. |

### Method: round_z(digits) {#round_z_digits_34}


```
 round_z(digits) 
```

Avrundar Z-koordinaten till ett specificerat antal decimaler.

**Parameters:**

| Parameter | Typ | Beskrivning |
| :- | :- | :- |
| siffror | int | Antal decimaler. |

### Method: spatially_contains(other) {#spatially_contains_other_35}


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


### Method: spatially_equals(other) {#spatially_equals_other_36}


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


### Method: sym_difference(other) {#sym_difference_other_37}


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


### Method: to_editable() {#to_editable__38}


```
 to_editable() 
```

Hämtar en redigerbar kopia av denna geometri.

**Returns**

| Typ | Beskrivning |
| :- | :- |
| [Point](/psd/python-net/aspose.gis.geometries/point) | En redigerbar kopia av denna geometri. |


### Method: to_linear_geometry() {#to_linear_geometry__39}


```
 to_linear_geometry() 
```

Hämtar en ungefärlig eller motsvarande icke‑kurv version av denna geometri med standard <c>tolerance</c>.

**Returns**

| Typ | Beskrivning |
| :- | :- |
| [IGeometry](/psd/python-net/aspose.gis.geometries/igeometry) | En geometri som saknar kurvgeometrier. Detta är motsvarande <DOM Element: class at 0x2a1791a70d0>.IGeometry.to_linear_geometry()(float) med<br/>            standard <c>tolerance</c>. Standard <c>tolerance</c> definieras av [IGeometry.spatial_reference_system](/psd/python-net/aspose.gis.geometries/igeometry/)<br/>            för denna geometri:<br/>            <ul><br/>            <li> För projicerade SRS är toleransen 0,001 meter (i SRS-enheter) </li><br/>            <li> För geografiska SRS är toleransen <c>1e-5</c> grader (i SRS-enheter) </li><br/>            <li> För okända SRS är toleransen <c>1e-5</c> </li><br/>            </ul><br/>            För mer detaljer om vilka transformationer som tillämpas, se <DOM Element: class at 0x2a1791a70d0>.IGeometry.to_linear_geometry()(float) specifikation. |


### Method: to_linear_geometry(tolerance) {#to_linear_geometry_tolerance_40}


```
 to_linear_geometry(tolerance) 
```

Hämtar en ungefärlig eller motsvarande icke‑kurv version av denna geometri med den specificerade <c>tolerance</c>.

**Parameters:**

| Parameter | Typ | Beskrivning |
| :- | :- | :- |
| tolerans | double | <c>tolerance</c> att använda. Resultatet är garanterat mindre än <c>tolerance</c> från den<br/>            kurviga geometrin, såvida inte antalet punkter som behövs för att linjärisera geometrin överstiger det maximala per kvadrant<br/>            som för närvarande är lika med 10000 punkter. |

**Returns**

| Typ | Beskrivning |
| :- | :- |
| [IGeometry](/psd/python-net/aspose.gis.geometries/igeometry) | En geometri som saknar kurvgeometrier. Följande transformationer tillämpas:<br/>            <ul><br/>            <li> [GeometryType.CIRCULAR_STRING](/psd/python-net/aspose.gis.geometries/geometrytype/)s linjäriseras<br/>            (omvandlas till [GeometryType.LINE_STRING](/psd/python-net/aspose.gis.geometries/geometrytype/)s med angivet <paramref name="tolerance" />) </li><br/>            <li> [GeometryType.COMPOUND_CURVE](/psd/python-net/aspose.gis.geometries/geometrytype/)s slås samman till <c>LineString</c>s </li><br/>            <li> [GeometryType.CURVE_POLYGON](/psd/python-net/aspose.gis.geometries/geometrytype/)s omvandlas till [GeometryType.POLYGON](/psd/python-net/aspose.gis.geometries/geometrytype/)s </li><br/>            <li> [GeometryType.MULTI_CURVE](/psd/python-net/aspose.gis.geometries/geometrytype/)s omvandlas till [GeometryType.MULTI_LINE_STRING](/psd/python-net/aspose.gis.geometries/geometrytype/)s </li><br/>            <li> [GeometryType.MULTI_SURFACE](/psd/python-net/aspose.gis.geometries/geometrytype/)s omvandlas till [GeometryType.MULTI_POLYGON](/psd/python-net/aspose.gis.geometries/geometrytype/)s </li><br/>            </ul><br/>            Som resultat är [IGeometry.has_curve_geometry](/psd/python-net/aspose.gis.geometries/igeometry/) för utdata-geometrin <see langword="false" />. |


### Method: to_svg(extent) {#to_svg_extent_41}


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


### Method: touches(other) {#touches_other_42}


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


### Method: union(other) {#union_other_43}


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


### Method: union(other) {#union_other_44}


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


### Method: within(extent) {#within_extent_45}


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


### Method: within(other) {#within_other_46}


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


