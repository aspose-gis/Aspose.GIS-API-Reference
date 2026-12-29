---
title: "Classe GeometryCollection"
second_title: "Aspose.GIS per .NET Riferimento API"
description: "Classe Aspose.Gis.Geometries.GeometryCollection. Una GeometryCollection è una Geometry che è una collezione di una o più geometrie"
type: docs
weight: 2710
url: /it/net/aspose.gis.geometries/geometrycollection/
---
## GeometryCollection class

Una `GeometryCollection` è una [`Geometry`](../geometry/) che è una collezione di una o più geometrie.

```csharp
public class GeometryCollection : Geometry, IGeometryCollection
```

## Costruttori

| Nome | Descrizione |
| --- | --- |
| [GeometryCollection](geometrycollection/)() | Inizializza una nuova istanza della classe `GeometryCollection`. |

## Proprietà

| Nome | Descrizione |
| --- | --- |
| [CoordinateDimension](../../aspose.gis.geometries/geometry/coordinatedimension/) { get; } | Restituisce il numero di dimensioni delle coordinate per questo [`Geometry`](../geometry/). |
| [Count](../../aspose.gis.geometries/geometrycollection/count/) { get; } | Restituisce il numero di geometrie in questa collezione. |
| override [Dimension](../../aspose.gis.geometries/geometrycollection/dimension/) { get; } | Restituisce la dimensione topologica di questa [`Geometry`](../geometry/). Se la collezione è vuota, viene restituito Point. |
| override [GeometryType](../../aspose.gis.geometries/geometrycollection/geometrytype/) { get; } | Ottiene il tipo della geometria. |
| override [HasCurveGeometry](../../aspose.gis.geometries/geometrycollection/hascurvegeometry/) { get; } | Restituisce un valore che indica se questa geometria è o contiene geometria curva (non lineare). |
| override [HasM](../../aspose.gis.geometries/geometrycollection/hasm/) { get; set; } | Restituisce un valore che indica se questa istanza ha la coordinata M. |
| override [HasZ](../../aspose.gis.geometries/geometrycollection/hasz/) { get; set; } | Restituisce un valore che indica se questa istanza ha la coordinata Z. |
| override [IsEmpty](../../aspose.gis.geometries/geometrycollection/isempty/) { get; } | Restituisce un valore che indica se questa istanza è vuota. |
| [IsSimple](../../aspose.gis.geometries/geometry/issimple/) { get; } | Restituisce un valore che indica se questa istanza è semplice dal punto di vista SFA. |
| [IsValid](../../aspose.gis.geometries/geometry/isvalid/) { get; } | Restituisce un valore che indica se questa istanza è valida. |
| [Item](../../aspose.gis.geometries/geometrycollection/item/) { get; } | Restituisce un [`IGeometry`](../igeometry/) all'indice specificato. |
| override [SpatialReferenceSystem](../../aspose.gis.geometries/geometrycollection/spatialreferencesystem/) { get; set; } | Ottiene il SpatialReferenceSystem di questa istanza. Questa proprietà può essere `null`, se il SpatialReferenceSystem è sconosciuto. Assegnare un nuovo SpatialReferenceSystem non eseguirà alcuna trasformazione delle coordinate, cambierà solo il riferimento. |

## Metodi

| Nome | Descrizione |
| --- | --- |
| [Add](../../aspose.gis.geometries/geometrycollection/add/)(IGeometry) | Aggiunge la geometria specificata alla collezione. |
| [AddRange](../../aspose.gis.geometries/geometrycollection/addrange/)(IEnumerable&lt;IGeometry&gt;) | Aggiunge le geometrie specificate alla collezione. |
| [AsBinary](../../aspose.gis.geometries/geometry/asbinary/)() | Trasforma questa geometria nella sua rappresentazione Well-Known Binary. |
| [AsBinary](../../aspose.gis.geometries/geometry/asbinary/)(WkbVariant) | Trasforma questa geometria nella sua rappresentazione Well-Known Binary. |
| [AsImage](../../aspose.gis.geometries/geometry/asimage/)(Measurement, Measurement, Renderer, VectorSymbolizer) | Esporta questa geometria in una rappresentazione immagine. |
| [AsImage](../../aspose.gis.geometries/geometry/asimage/)(AbstractPath, Measurement, Measurement, Renderer, VectorSymbolizer) | Esporta questa geometria in una rappresentazione immagine. |
| [AsImage](../../aspose.gis.geometries/geometry/asimage/)(string, Measurement, Measurement, Renderer, VectorSymbolizer) | Esporta questa geometria in una rappresentazione immagine. |
| [AsText](../../aspose.gis.geometries/geometry/astext/)() | Trasforma questa geometria nella sua rappresentazione Well-Known Text. |
| [AsText](../../aspose.gis.geometries/geometry/astext/)(WktVariant) | Trasforma questa geometria nella sua rappresentazione Well-Known Text. |
| [AsText](../../aspose.gis.geometries/geometry/astext/)(WktVariant, NumericFormat) | Trasforma questa geometria nella sua rappresentazione Well-Known Text. |
| override [Clone](../../aspose.gis.geometries/geometrycollection/clone/)() | Clona questa istanza. |
| [CoveredBy](../../aspose.gis.geometries/geometry/coveredby/)(IGeometry) | Determina se questa geometria è coperta da una geometria specificata. |
| [Covers](../../aspose.gis.geometries/geometry/covers/)(IGeometry) | Determina se questa geometria copre una geometria specificata. |
| [Crosses](../../aspose.gis.geometries/geometry/crosses/)(IGeometry) | Determina se questa geometria e una geometria specificata si intersecano. |
| [Difference](../../aspose.gis.geometries/geometry/difference/)(IGeometry) | Sottrae una geometria specificata da questa geometria. |
| [Disjoint](../../aspose.gis.geometries/geometry/disjoint/)(IGeometry) | Determina se questa geometria è disgiunta da una geometria specificata. |
| [Equals](../../aspose.gis.geometries/geometrycollection/equals/#equals)(IGeometryCollection) | Indica se l'oggetto corrente è uguale a un altro oggetto dello stesso tipo. |
| override [Equals](../../aspose.gis.geometries/geometrycollection/equals/#equals_1)(object) | Determina se l'oggetto specificato è uguale all'oggetto corrente. |
| [GetArea](../../aspose.gis.geometries/geometry/getarea/)() | Calcola l'area di questa geometria. |
| [GetBuffer](../../aspose.gis.geometries/geometry/getbuffer/)(double, int) | Calcola una zona buffer attorno a questa geometria. |
| [GetCentroid](../../aspose.gis.geometries/geometry/getcentroid/)() | Calcola il centroide di questa geometria. |
| [GetConvexHull](../../aspose.gis.geometries/geometry/getconvexhull/)() | Calcola l'involucro convesso di questa geometria. |
| [GetDistanceTo](../../aspose.gis.geometries/geometry/getdistanceto/)(IGeometry) | Calcola la distanza minima tra questa geometria e una geometria specificata. |
| [GetEnumerator](../../aspose.gis.geometries/geometrycollection/getenumerator/)() | Restituisce un enumeratore che itera attraverso la collezione. |
| [GetExtent](../../aspose.gis.geometries/geometry/getextent/)() | Calcola e restituisce l'estensione di delimitazione di questa geometria. |
| override [GetHashCode](../../aspose.gis.geometries/geometrycollection/gethashcode/)() | Funziona come funzione hash predefinita. |
| [GetLength](../../aspose.gis.geometries/geometry/getlength/)() | Calcola la lunghezza di questa geometria. |
| [GetPointOnSurface](../../aspose.gis.geometries/geometrycollection/getpointonsurface/)() | Trova un punto garantito essere su una delle superfici in questa collezione. |
| [Intersection](../../aspose.gis.geometries/geometry/intersection/)(IGeometry) | Crea un'intersezione tra questa geometria e una geometria specificata. |
| [Intersects](../../aspose.gis.geometries/geometry/intersects/)(Extent) | Determina se questa geometria interseca un'estensione specificata. |
| [Intersects](../../aspose.gis.geometries/geometry/intersects/)(IGeometry) | Determina se questa geometria e una geometria specificata si intersecano. |
| [Overlaps](../../aspose.gis.geometries/geometry/overlaps/)(IGeometry) | Determina se questa geometria si sovrappone a una geometria specificata. |
| [Relate](../../aspose.gis.geometries/geometry/relate/)(IGeometry, string) | Determina se la matrice di intersezione DE-9IM di questa geometria e di una geometria specificata corrisponde al modello fornito. |
| [RemoveAt](../../aspose.gis.geometries/geometrycollection/removeat/)(int) | Rimuove la geometria specificata dalla collezione. |
| [ReplacePolygonsByLines](../../aspose.gis.geometries/geometrycollection/replacepolygonsbylines/#replacepolygonsbylines_1)() | Restituisce i poligoni rappresentati come linee di questa geometria. (2 metodi) |
| [RoundM](../../aspose.gis.geometries/geometry/roundm/)(int) | Arrotonda la coordinata M a un numero specificato di cifre frazionarie. |
| [RoundXY](../../aspose.gis.geometries/geometry/roundxy/)(int) | Arrotonda le coordinate X e Y a un numero specificato di cifre frazionarie. |
| [RoundZ](../../aspose.gis.geometries/geometry/roundz/)(int) | Arrotonda la coordinata Z a un numero specificato di cifre frazionarie. |
| override [SetEmpty](../../aspose.gis.geometries/geometrycollection/setempty/)() | Rende questa [`Geometry`](../geometry/) vuota. |
| [SpatiallyContains](../../aspose.gis.geometries/geometry/spatiallycontains/)(IGeometry) | Determina se questa geometria contiene spazialmente una geometria specificata. |
| [SpatiallyEquals](../../aspose.gis.geometries/geometry/spatiallyequals/)(IGeometry) | Determina se questa geometria è spazialmente uguale a una geometria specificata. |
| [SymDifference](../../aspose.gis.geometries/geometry/symdifference/)(IGeometry) | Crea una differenza simmetrica tra questa geometria e una geometria specificata. |
| [ToEditable](../../aspose.gis.geometries/geometrycollection/toeditable/#toeditable_1)() | Ottiene una copia modificabile di questa geometria. (2 metodi) |
| [ToEditable&lt;T&gt;](../../aspose.gis.geometries/geometry/toeditable/)() | Ottiene una copia modificabile di questa geometria. |
| [ToLinearGeometry](../../aspose.gis.geometries/geometrycollection/tolineargeometry/#tolineargeometry_2)() | Ottiene una versione approssimativa o equivalente senza curve di questa geometria usando la `tolerance` predefinita. (2 metodi) |
| [ToLinearGeometry](../../aspose.gis.geometries/geometrycollection/tolineargeometry/#tolineargeometry_3)(double) | Ottiene una versione approssimativa o equivalente senza curve di questa geometria usando la `tolerance` specificata. (2 metodi) |
| override [ToString](../../aspose.gis.geometries/geometry/tostring/)() | Restituisce una stringa che rappresenta l'oggetto corrente. |
| [ToSvg](../../aspose.gis.geometries/geometry/tosvg/)(Extent) | Traduce questa geometria nella rappresentazione Svg. |
| [Touches](../../aspose.gis.geometries/geometry/touches/)(IGeometry) | Determina se questa geometria e una geometria specificata si toccano. |
| [Union](../../aspose.gis.geometries/geometry/union/)(IGeometry) | Unisce questa geometria e una geometria specificata. |
| [Within](../../aspose.gis.geometries/geometry/within/)(Extent) | Determina se questa geometria è contenuta in un'estensione specificata. |
| [Within](../../aspose.gis.geometries/geometry/within/)(IGeometry) | Determina se questa geometria è contenuta in una geometria specificata. |
| [operator ==](../../aspose.gis.geometries/geometrycollection/op_equality/) | Implementa l'operatore ==. |
| [operator !=](../../aspose.gis.geometries/geometrycollection/op_inequality/) | Implementa l'operatore !=. |

### Vedi anche

* class [Geometry](../geometry/)
* interface [IGeometryCollection](../igeometrycollection/)
* namespace [Aspose.Gis.Geometries](../../aspose.gis.geometries/)
* assembly [Aspose.GIS](../../)


