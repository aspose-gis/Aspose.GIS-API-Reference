---
title: "Clase Extent"
second_title: "Referencia de la API de Aspose.GIS para .NET"
description: "Clase Aspose.Gis.Extent. Una caja delimitadora espacial bidimensional"
type: docs
weight: 1610
url: /es/net/aspose.gis/extent/
---
## Extent class

Una caja delimitadora espacial bidimensional.

```csharp
public class Extent : IEquatable<Extent>
```

## Constructores

| Nombre | Descripción |
| --- | --- |
| [Extent](extent/#constructor)() | Crea una nueva instancia. |
| [Extent](extent/#constructor_1)(SpatialReferenceSystem) | Crea una nueva instancia. |
| [Extent](extent/#constructor_2)(double, double, double, double, SpatialReferenceSystem) | Crea una nueva instancia. |

## Propiedades

| Nombre | Descripción |
| --- | --- |
| [Center](../../aspose.gis/extent/center/) { get; } | Centro del extent. |
| [Height](../../aspose.gis/extent/height/) { get; } | Altura del extent. |
| [IsValid](../../aspose.gis/extent/isvalid/) { get; } | Determina si este `Extent` es válido. |
| [SpatialReferenceSystem](../../aspose.gis/extent/spatialreferencesystem/) { get; set; } | [`SpatialReferenceSystem`](../../aspose.gis.spatialreferencing/spatialreferencesystem/) asociado con este extent. Puede ser `null` si [`SpatialReferenceSystem`](./spatialreferencesystem/) es desconocido. Use [`GetTransformed`](./gettransformed/) para transformar el extent entre diferentes sistemas de referencia espacial. |
| [Width](../../aspose.gis/extent/width/) { get; } | Ancho de la extensión. |
| [XMax](../../aspose.gis/extent/xmax/) { get; set; } | Valor máximo de la coordenada X. |
| [XMin](../../aspose.gis/extent/xmin/) { get; set; } | Valor mínimo de la coordenada X. |
| [YMax](../../aspose.gis/extent/ymax/) { get; set; } | Valor máximo de la coordenada Y. |
| [YMin](../../aspose.gis/extent/ymin/) { get; set; } | Valor mínimo de la coordenada Y. |

## Métodos

| Nombre | Descripción |
| --- | --- |
| [Clone](../../aspose.gis/extent/clone/)() | Clona esta instancia. |
| [Contains](../../aspose.gis/extent/contains/#contains)(Extent) | Determina si esta extensión contiene el argumento. |
| [Contains](../../aspose.gis/extent/contains/#contains_1)(IGeometry) | Determina si esta extensión contiene el argumento. |
| [Contains](../../aspose.gis/extent/contains/#contains_2)(double, double) | Determina si esta extensión contiene una coordenada definida por los argumentos. |
| [Equals](../../aspose.gis/extent/equals/#equals)(Extent) | Indica si el objeto actual es igual a otro objeto del mismo tipo. |
| override [Equals](../../aspose.gis/extent/equals/#equals_1)(object) | Determina si el objeto especificado es igual al objeto actual. |
| override [GetHashCode](../../aspose.gis/extent/gethashcode/)() | Sirve como la función hash predeterminada. |
| [GetTransformed](../../aspose.gis/extent/gettransformed/)(SpatialReferenceSystem) | Devuelve una nueva extensión en el [`SpatialReferenceSystem`](../../aspose.gis.spatialreferencing/spatialreferencesystem/) especificado que contiene esta extensión. |
| [Grow](../../aspose.gis/extent/grow/#grow)(Extent) | Amplía esta extensión para que incluya el argumento. |
| [Grow](../../aspose.gis/extent/grow/#grow_1)(double, double) | Amplía esta extensión para que incluya el punto especificado. |
| [GrowX](../../aspose.gis/extent/growx/)(double) | Amplía esta extensión a lo largo del eje X para que incluya el valor especificado. |
| [GrowY](../../aspose.gis/extent/growy/)(double) | Amplía esta extensión a lo largo del eje Y para que incluya el valor especificado. |
| [Intersects](../../aspose.gis/extent/intersects/#intersects)(Extent) | Determina si esta extensión intersecta con el argumento. |
| [Intersects](../../aspose.gis/extent/intersects/#intersects_1)(IGeometry) | Determina si esta extensión intersecta con el argumento. |
| [Normalize](../../aspose.gis/extent/normalize/)() | Intercambia [`XMin`](./xmin/) con [`XMax`](./xmax/) si [`Width`](./width/) es negativo y [`YMin`](./ymin/) con [`YMax`](./ymax/) si [`Height`](./height/) es negativo. |
| [ToPolygon](../../aspose.gis/extent/topolygon/)() | Convierte esta extensión en un polígono rectangular que la representa. |
| override [ToString](../../aspose.gis/extent/tostring/)() | Devuelve una cadena que representa el objeto actual. |
| [operator ==](../../aspose.gis/extent/op_equality/) | Implementa el operador '=='. |
| [operator !=](../../aspose.gis/extent/op_inequality/) | Implementa el operador '!='. |

### Ver también

* namespace [Aspose.Gis](../../aspose.gis/)
* assembly [Aspose.GIS](../../)


