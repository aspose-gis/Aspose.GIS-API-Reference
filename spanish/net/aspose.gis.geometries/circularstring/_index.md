---
title: "Clase CircularString"
second_title: "Referencia de la API de Aspose.GIS para .NET"
description: "Clase Aspose.Gis.Geometries.CircularString. Una curva multivértice con interpolación circular entre puntos"
type: docs
weight: 2660
url: /es/net/aspose.gis.geometries/circularstring/
---
## CircularString class

Una curva de múltiples vértices con interpolación circular entre puntos.

```csharp
public class CircularString : Curve, ICircularString
```

## Constructores

| Nombre | Descripción |
| --- | --- |
| [CircularString](circularstring/#constructor)() | Inicializa una nueva instancia de la clase `CircularString`. |
| [CircularString](circularstring/#constructor_1)(ICircularString) | Inicializa una nueva instancia de la clase `CircularString`. |
| [CircularString](circularstring/#constructor_2)(IEnumerable&lt;IPoint&gt;) | Inicializa una nueva instancia de la clase `CircularString`. |

## Propiedades

| Nombre | Descripción |
| --- | --- |
| [CoordinateDimension](../../aspose.gis.geometries/geometry/coordinatedimension/) { get; } | Obtiene el número de dimensiones de coordenadas para este [`Geometry`](../geometry/). |
| [Count](../../aspose.gis.geometries/circularstring/count/) { get; } | Obtiene el número de puntos en el `CircularString`. |
| [Dimension](../../aspose.gis.geometries/curve/dimension/) { get; } | Obtiene la dimensión topológica de este [`Geometry`](../geometry/). |
| override [EndPoint](../../aspose.gis.geometries/circularstring/endpoint/) { get; } | Devuelve una copia del punto final de la curva. |
| override [GeometryType](../../aspose.gis.geometries/circularstring/geometrytype/) { get; } | Obtiene el tipo de la geometría. |
| override [HasCurveGeometry](../../aspose.gis.geometries/circularstring/hascurvegeometry/) { get; } | Obtiene un valor que indica si esta geometría es o contiene geometría curva (no lineal). |
| [HasM](../../aspose.gis.geometries/circularstring/hasm/) { get; set; } | Obtiene un valor que indica si esta instancia tiene coordenada M. |
| [HasZ](../../aspose.gis.geometries/circularstring/hasz/) { get; set; } | Obtiene un valor que indica si esta instancia tiene coordenada Z. |
| [IsClosed](../../aspose.gis.geometries/curve/isclosed/) { get; } | Obtiene un valor que indica si una curva está cerrada. Una curva está cerrada si su punto inicial es igual al punto final. |
| override [IsEmpty](../../aspose.gis.geometries/circularstring/isempty/) { get; } | Obtiene un valor que indica si esta instancia está vacía. |
| [IsSimple](../../aspose.gis.geometries/geometry/issimple/) { get; } | Obtiene un valor que indica si esta instancia es simple desde el punto de vista de SFA. |
| [IsValid](../../aspose.gis.geometries/geometry/isvalid/) { get; } | Obtiene un valor que indica si esta instancia es válida. |
| [Item](../../aspose.gis.geometries/circularstring/item/) { get; set; } | Obtiene o establece el [`IPoint`](../ipoint/) en el índice especificado. |
| [SpatialReferenceSystem](../../aspose.gis.geometries/circularstring/spatialreferencesystem/) { get; set; } | Obtiene el SpatialReferenceSystem de esta instancia. Esta propiedad puede ser `null` si el SpatialReferenceSystem no está establecido. Asignar un nuevo SpatialReferenceSystem no realizará ninguna transformación de coordenadas, solo cambiará la referencia. |
| override [StartPoint](../../aspose.gis.geometries/circularstring/startpoint/) { get; } | Devuelve una copia del punto inicial de la curva. |

## Métodos

| Nombre | Descripción |
| --- | --- |
| [AddPoint](../../aspose.gis.geometries/circularstring/addpoint/#addpoint)(IPoint) | Agrega un punto al final de la cadena circular. |
| [AddPoint](../../aspose.gis.geometries/circularstring/addpoint/#addpoint_1)(double, double) | Agrega un punto al final de la cadena circular. |
| [AddPoint](../../aspose.gis.geometries/circularstring/addpoint/#addpoint_2)(double, double, double) | Agrega un punto al final de la cadena circular. |
| [AddPoint](../../aspose.gis.geometries/circularstring/addpoint/#addpoint_3)(double, double, double, double) | Agrega un punto al final de la cadena circular. |
| [AsBinary](../../aspose.gis.geometries/geometry/asbinary/)() | Traduce esta geometría a su representación Well-Known Binary. |
| [AsBinary](../../aspose.gis.geometries/geometry/asbinary/)(WkbVariant) | Traduce esta geometría a su representación Well-Known Binary. |
| [AsImage](../../aspose.gis.geometries/geometry/asimage/)(Measurement, Measurement, Renderer, VectorSymbolizer) | Exporta esta geometría a una representación de imagen. |
| [AsImage](../../aspose.gis.geometries/geometry/asimage/)(AbstractPath, Measurement, Measurement, Renderer, VectorSymbolizer) | Exporta esta geometría a una representación de imagen. |
| [AsImage](../../aspose.gis.geometries/geometry/asimage/)(string, Measurement, Measurement, Renderer, VectorSymbolizer) | Exporta esta geometría a una representación de imagen. |
| [AsText](../../aspose.gis.geometries/geometry/astext/)() | Traduce esta geometría a su representación Well-Known Text. |
| [AsText](../../aspose.gis.geometries/geometry/astext/)(WktVariant) | Traduce esta geometría a su representación Well-Known Text. |
| [AsText](../../aspose.gis.geometries/geometry/astext/)(WktVariant, NumericFormat) | Traduce esta geometría a su representación Well-Known Text. |
| override [Clone](../../aspose.gis.geometries/circularstring/clone/)() | Clona esta instancia. |
| [CoveredBy](../../aspose.gis.geometries/geometry/coveredby/)(IGeometry) | Determina si esta geometría está cubierta por una geometría especificada. |
| [Covers](../../aspose.gis.geometries/geometry/covers/)(IGeometry) | Determina si esta geometría cubre una geometría especificada. |
| [Crosses](../../aspose.gis.geometries/geometry/crosses/)(IGeometry) | Determina si esta geometría y una geometría especificada se cruzan. |
| [Difference](../../aspose.gis.geometries/geometry/difference/)(IGeometry) | Resta una geometría especificada de esta geometría. |
| [Disjoint](../../aspose.gis.geometries/geometry/disjoint/)(IGeometry) | Determina si esta geometría está disjunta de una geometría especificada. |
| [Equals](../../aspose.gis.geometries/circularstring/equals/#equals)(ICircularString) | Indica si el objeto actual es igual a otro objeto del mismo tipo. |
| override [Equals](../../aspose.gis.geometries/circularstring/equals/#equals_1)(object) | Determina si el objeto especificado es igual al objeto actual. |
| [GetArea](../../aspose.gis.geometries/geometry/getarea/)() | Calcula el área de esta geometría. |
| [GetBuffer](../../aspose.gis.geometries/geometry/getbuffer/)(double, int) | Calcula una zona de buffer alrededor de esta geometría. |
| [GetCentroid](../../aspose.gis.geometries/geometry/getcentroid/)() | Calcula el centroide de esta geometría. |
| [GetConvexHull](../../aspose.gis.geometries/geometry/getconvexhull/)() | Calcula la envolvente convexa de esta geometría. |
| [GetDistanceTo](../../aspose.gis.geometries/geometry/getdistanceto/)(IGeometry) | Calcula la distancia mínima entre esta geometría y una geometría especificada. |
| [GetEnumerator](../../aspose.gis.geometries/circularstring/getenumerator/)() | Devuelve un enumerador que itera a través de la colección. |
| [GetExtent](../../aspose.gis.geometries/geometry/getextent/)() | Calcula y devuelve una extensión delimitadora de esta geometría. |
| override [GetHashCode](../../aspose.gis.geometries/circularstring/gethashcode/)() | Sirve como la función hash predeterminada. |
| [GetLength](../../aspose.gis.geometries/geometry/getlength/)() | Calcula la longitud de esta geometría. |
| [Intersection](../../aspose.gis.geometries/geometry/intersection/)(IGeometry) | Construye una intersección entre esta geometría y una geometría especificada. |
| [Intersects](../../aspose.gis.geometries/geometry/intersects/)(Extent) | Determina si esta geometría intersecta una extensión especificada. |
| [Intersects](../../aspose.gis.geometries/geometry/intersects/)(IGeometry) | Determina si esta geometría y una geometría especificada intersectan. |
| [Overlaps](../../aspose.gis.geometries/geometry/overlaps/)(IGeometry) | Determina si esta geometría se superpone con una geometría especificada. |
| [Relate](../../aspose.gis.geometries/geometry/relate/)(IGeometry, string) | Determina si la matriz de intersección DE-9IM de esta geometría y una geometría especificada coincide con el patrón proporcionado. |
| [ReplacePolygonsByLines](../../aspose.gis.geometries/geometry/replacepolygonsbylines/)() | Obtiene los polígonos representados como líneas de esta geometría. |
| override [Reverse](../../aspose.gis.geometries/circularstring/reverse/)() | Invierte el orden de los puntos en este `CircularString`. |
| [RoundM](../../aspose.gis.geometries/geometry/roundm/)(int) | Redondea la coordenada M a un número especificado de dígitos fraccionarios. |
| [RoundXY](../../aspose.gis.geometries/geometry/roundxy/)(int) | Redondea las coordenadas X e Y a un número especificado de dígitos fraccionarios. |
| [RoundZ](../../aspose.gis.geometries/geometry/roundz/)(int) | Redondea la coordenada Z a un número especificado de dígitos fraccionarios. |
| override [SetEmpty](../../aspose.gis.geometries/circularstring/setempty/)() | Hace que esta [`Geometry`](../geometry/) esté vacía. |
| [SpatiallyContains](../../aspose.gis.geometries/geometry/spatiallycontains/)(IGeometry) | Determina si esta geometría contiene espacialmente una geometría especificada. |
| [SpatiallyEquals](../../aspose.gis.geometries/geometry/spatiallyequals/)(IGeometry) | Determina si esta geometría es espacialmente igual a una geometría especificada. |
| [SymDifference](../../aspose.gis.geometries/geometry/symdifference/)(IGeometry) | Construye una diferencia simétrica entre esta geometría y una geometría especificada. |
| [ToEditable](../../aspose.gis.geometries/circularstring/toeditable/#toeditable)() | Obtiene una copia editable de esta geometría. (3 métodos) |
| [ToEditable&lt;T&gt;](../../aspose.gis.geometries/geometry/toeditable/)() | Obtiene una copia editable de esta geometría. |
| [ToLinearGeometry](../../aspose.gis.geometries/curve/tolineargeometry/)() | Obtiene una versión aproximada o equivalente sin curvas de esta geometría usando la `tolerance` predeterminada. (2 métodos) |
| [ToLinearGeometry](../../aspose.gis.geometries/curve/tolineargeometry/)(double) | Obtiene una versión aproximada o equivalente sin curvas de esta geometría usando la `tolerance` especificada. (2 métodos) |
| override [ToString](../../aspose.gis.geometries/geometry/tostring/)() | Devuelve una cadena que representa el objeto actual. |
| [ToSvg](../../aspose.gis.geometries/geometry/tosvg/)(Extent) | Traduce esta geometría a representación Svg. |
| [Touches](../../aspose.gis.geometries/geometry/touches/)(IGeometry) | Determina si esta geometría y una geometría especificada se tocan. |
| [Union](../../aspose.gis.geometries/geometry/union/)(IGeometry) | Une esta geometría y una geometría especificada. |
| [Within](../../aspose.gis.geometries/geometry/within/)(Extent) | Determina si esta geometría está dentro de una extensión especificada. |
| [Within](../../aspose.gis.geometries/geometry/within/)(IGeometry) | Determina si esta geometría está dentro de una geometría especificada. |
| [operator ==](../../aspose.gis.geometries/circularstring/op_equality/) | Implementa el operador ==. |
| [operator !=](../../aspose.gis.geometries/circularstring/op_inequality/) | Implementa el operador !=. |

## Observaciones

El `CircularString` consta de uno o más segmentos de arco circular conectados de extremo a extremo. Los primeros tres puntos definen el primer segmento. El primer punto es el punto de inicio del arco. El segundo punto es cualquier punto intermedio del arco que no sea el punto de inicio o de fin. El tercer punto es el final del arco. Los arcos subsiguientes se definen solo por sus puntos intermedios y finales, ya que el punto de inicio se define implícitamente como el punto final del segmento anterior.

### Ver también

* class [Curve](../curve/)
* interface [ICircularString](../icircularstring/)
* namespace [Aspose.Gis.Geometries](../../aspose.gis.geometries/)
* assembly [Aspose.GIS](../../)


