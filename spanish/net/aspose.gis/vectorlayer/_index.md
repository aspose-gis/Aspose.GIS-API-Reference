---
title: "Clase VectorLayer"
second_title: "Referencia de la API de Aspose.GIS para .NET"
description: "Clase Aspose.Gis.VectorLayer. Representa una capa vectorial. Una capa vectorial es una colección de características geográficas almacenadas en un archivo"
type: docs
weight: 5050
url: /es/net/aspose.gis/vectorlayer/
---
## VectorLayer class

Representa una capa vectorial. Una capa vectorial es una colección de entidades geográficas, almacenada en un archivo.

```csharp
public abstract class VectorLayer : FeaturesSequence, IDisposable
```

## Propiedades

| Nombre | Descripción |
| --- | --- |
| override [Attributes](../../aspose.gis/vectorlayer/attributes/) { get; } | Obtiene la colección de atributos personalizados para las características en este `VectorLayer`. |
| virtual [Count](../../aspose.gis/vectorlayer/count/) { get; } | Obtiene el número de características en esta capa. |
| abstract [Driver](../../aspose.gis/vectorlayer/driver/) { get; } | Obtiene el [`Driver`](./driver/) que instanció esta capa. |
| abstract [GeometryType](../../aspose.gis/vectorlayer/geometrytype/) { get; } | Obtiene el tipo de la geometría para la capa. |
| virtual [Item](../../aspose.gis/vectorlayer/item/) { get; } | Obtiene el [`Feature`](../feature/) en el índice especificado. |
| abstract [SpatialReferenceSystem](../../aspose.gis/featuressequence/spatialreferencesystem/) { get; } | Obtiene el sistema de referencia espacial de esta secuencia de características. |

## Métodos

| Nombre | Descripción |
| --- | --- |
| static [Create](../../aspose.gis/vectorlayer/create/#create)(AbstractPath, FileDriver) | Crea la capa y la abre para agregar nuevas características. |
| static [Create](../../aspose.gis/vectorlayer/create/#create_4)(string, FileDriver) | Crea la capa y la abre para agregar nuevas características. |
| static [Create](../../aspose.gis/vectorlayer/create/#create_1)(AbstractPath, FileDriver, DriverOptions) | Crea la capa y la abre para agregar nuevas características. |
| static [Create](../../aspose.gis/vectorlayer/create/#create_3)(AbstractPath, FileDriver, SpatialReferenceSystem) | Crea la capa y la abre para agregar. |
| static [Create](../../aspose.gis/vectorlayer/create/#create_5)(string, FileDriver, DriverOptions) | Crea la capa y la abre para agregar nuevas características. |
| static [Create](../../aspose.gis/vectorlayer/create/#create_7)(string, FileDriver, SpatialReferenceSystem) | Crea la capa y la abre para agregar. |
| static [Create](../../aspose.gis/vectorlayer/create/#create_2)(AbstractPath, FileDriver, DriverOptions, SpatialReferenceSystem) | Crea la capa y la abre para agregar. |
| static [Create](../../aspose.gis/vectorlayer/create/#create_6)(string, FileDriver, DriverOptions, SpatialReferenceSystem) | Crea la capa y la abre para agregar. |
| static [Open](../../aspose.gis/vectorlayer/open/#open)(AbstractPath, FileDriver) | Abre la capa para lectura. |
| static [Open](../../aspose.gis/vectorlayer/open/#open_2)(string, FileDriver) | Abre la capa para lectura. |
| static [Open](../../aspose.gis/vectorlayer/open/#open_1)(AbstractPath, FileDriver, DriverOptions) | Abre la capa para lectura. |
| static [Open](../../aspose.gis/vectorlayer/open/#open_3)(string, FileDriver, DriverOptions) | Abre la capa para lectura. |
| virtual [Add](../../aspose.gis/vectorlayer/add/#add)(Feature) | Agrega una nueva característica a la capa, si es compatible con el [`Driver`](./driver/) del `VectorLayer`. |
| virtual [Add](../../aspose.gis/vectorlayer/add/#add_1)(Feature, IFeatureStyle) | Agrega una nueva característica con el estilo especificado a la capa, si es compatible con el [`Driver`](./driver/) del `VectorLayer`. |
| [AsInMemory](../../aspose.gis/vectorlayer/asinmemory/)() | Crea una capa clon en formato InMemory. |
| [ConstructFeature](../../aspose.gis/vectorlayer/constructfeature/)() | Crea (pero no agrega a la capa) una nueva característica con atributos que coinciden con la colección de atributos de esta capa. Cuando haya terminado de establecer los datos para la característica, use [`Add`](./add/) para agregar la característica a la capa. |
| [CopyAttributes](../../aspose.gis/vectorlayer/copyattributes/#copyattributes)(FeaturesSequence) | Copia los atributos de otro `VectorLayer` a este. |
| [CopyAttributes](../../aspose.gis/vectorlayer/copyattributes/#copyattributes_1)(FeaturesSequence, IAttributesConverter) | Copia los atributos de otro `VectorLayer` a este. |
| [Dispose](../../aspose.gis/vectorlayer/dispose/)() | Libera los recursos utilizados por el `VectorLayer`. |
| override [Equals](../../aspose.gis/vectorlayer/equals/)(object) | Determina si el objeto especificado es igual al objeto actual. |
| virtual [FindIndex](../../aspose.gis/vectorlayer/findindex/)(Func&lt;Feature, bool&gt;) | Buscando un índice de [`Feature`](../feature/) según la condición. |
| abstract [GetEnumerator](../../aspose.gis/featuressequence/getenumerator/)() | Devuelve un enumerador que itera a través de la colección. |
| virtual [GetExtent](../../aspose.gis/featuressequence/getextent/)() | Obtiene una extensión espacial de esta capa. |
| [Join](../../aspose.gis/vectorlayer/join/)(VectorLayer, JoinOptions) | Une una capa a la capa actual. |
| [JoinByGeometry](../../aspose.gis/vectorlayer/joinbygeometry/)(VectorLayer, JoinByGeometryOptions) | Une una capa a la capa actual por geometría. |
| [NearestTo](../../aspose.gis/vectorlayer/nearestto/#nearestto)(IPoint) | Obtiene la característica más cercana al punto proporcionado. |
| [NearestTo](../../aspose.gis/vectorlayer/nearestto/#nearestto_1)(double, double) | Obtiene la característica más cercana a la coordenada proporcionada. |
| virtual [RemoveAt](../../aspose.gis/vectorlayer/removeat/)(int) | Elimina el [`Feature`](../feature/) en el índice especificado. |
| virtual [ReplaceAt](../../aspose.gis/vectorlayer/replaceat/)(int, Feature) | Reemplaza el [`Feature`](../feature/) en el índice especificado. |
| [SaveTo](../../aspose.gis/featuressequence/saveto/)(AbstractPath, FileDriver) | Guarda la secuencia de características en la capa. |
| [SaveTo](../../aspose.gis/featuressequence/saveto/)(string, FileDriver) | Guarda la secuencia de características en la capa. |
| [SaveTo](../../aspose.gis/featuressequence/saveto/)(AbstractPath, FileDriver, SavingOptions) | Guarda la secuencia de características en la capa. |
| [SaveTo](../../aspose.gis/featuressequence/saveto/)(string, FileDriver, SavingOptions) | Guarda la secuencia de características en la capa. |
| [SplitTo](../../aspose.gis/featuressequence/splitto/)() | Divide las características por tipo de geometría. |
| virtual [UseAttributesIndex](../../aspose.gis/vectorlayer/useattributesindex/#useattributesindex)(AbstractPath, string, bool) | Carga el índice de atributos para acelerar el filtrado por valor de atributos en métodos de filtro como [`WhereGreater`](../featuressequence/wheregreater/). Si el índice no existe, lo crea primero. Usa *forceRebuild* para forzar la recreación del índice. |
| [UseAttributesIndex](../../aspose.gis/vectorlayer/useattributesindex/#useattributesindex_1)(string, string, bool) | Carga el índice de atributos para acelerar el filtrado por valor de atributos en métodos de filtro como [`WhereGreater`](../featuressequence/wheregreater/). Si el índice no existe, lo crea primero. Usa *forceRebuild* para forzar la recreación del índice. |
| virtual [UseSpatialIndex](../../aspose.gis/vectorlayer/usespatialindex/#usespatialindex)(AbstractPath, bool) | Carga el índice espacial para acelerar el filtrado por valor de atributos en métodos de filtro como [`WhereIntersects`](../featuressequence/whereintersects/) y [`NearestTo`](./nearestto/). Si el índice no existe, lo crea primero. Usa *forceRebuild* para forzar la recreación del índice. |
| [UseSpatialIndex](../../aspose.gis/vectorlayer/usespatialindex/#usespatialindex_1)(string, bool) | Carga el índice espacial para acelerar el filtrado por valor de atributos en métodos de filtro como [`WhereIntersects`](../featuressequence/whereintersects/) y [`NearestTo`](./nearestto/). Si el índice no existe, lo crea primero. Usa *forceRebuild* para forzar la recreación del índice. |
| virtual [WhereEqual&lt;T&gt;](../../aspose.gis/featuressequence/whereequal/)(string, T) | Selecciona las características cuyo valor de atributo es igual al valor proporcionado. |
| virtual [WhereGreater&lt;T&gt;](../../aspose.gis/featuressequence/wheregreater/)(string, T) | Selecciona las características cuyo valor de atributo es mayor que el valor proporcionado. |
| virtual [WhereGreaterOrEqual&lt;T&gt;](../../aspose.gis/featuressequence/wheregreaterorequal/)(string, T) | Selecciona las características cuyo valor de atributo es mayor o igual al valor proporcionado. |
| virtual [WhereIntersects](../../aspose.gis/featuressequence/whereintersects/)(Extent) | Filtra las características basándose en la extensión. |
| [WhereIntersects](../../aspose.gis/featuressequence/whereintersects/)(FeaturesSequence) | Filtra las características basándose en la unión de todas las geometrías en otra secuencia de características. |
| virtual [WhereIntersects](../../aspose.gis/featuressequence/whereintersects/)(IGeometry) | Filtra las características basándose en la geometría proporcionada. |
| virtual [WhereLinq](../../aspose.gis/featuressequence/wherelinq/)(Func&lt;Feature, bool&gt;) | Combina criterios de selección en una única consulta usando linq. |
| virtual [WhereNotEqual&lt;T&gt;](../../aspose.gis/featuressequence/wherenotequal/)(string, T) | Selecciona las características cuyo valor de atributo no es igual al valor proporcionado. |
| virtual [WhereNotNull](../../aspose.gis/featuressequence/wherenotnull/)(string) | Selecciona las características cuyo atributo no es nulo. |
| virtual [WhereNull](../../aspose.gis/featuressequence/wherenull/)(string) | Selecciona las características cuyo atributo es nulo. |
| virtual [WhereSet](../../aspose.gis/featuressequence/whereset/)(string) | Selecciona las características con atributo establecido. |
| virtual [WhereSmaller&lt;T&gt;](../../aspose.gis/featuressequence/wheresmaller/)(string, T) | Selecciona las características cuyo valor de atributo es menor que el valor proporcionado. |
| virtual [WhereSmallerOrEqual&lt;T&gt;](../../aspose.gis/featuressequence/wheresmallerorequal/)(string, T) | Selecciona las características cuyo valor de atributo es menor o igual al valor proporcionado. |
| virtual [WhereUnset](../../aspose.gis/featuressequence/whereunset/)(string) | Selecciona las características donde el atributo especificado no está establecido. |
| static [Convert](../../aspose.gis/vectorlayer/convert/#convert)(AbstractPath, FileDriver, AbstractPath, FileDriver) | Convierte una capa a un formato diferente. |
| static [Convert](../../aspose.gis/vectorlayer/convert/#convert_2)(string, FileDriver, string, FileDriver) | Convierte una capa a un formato diferente. |
| static [Convert](../../aspose.gis/vectorlayer/convert/#convert_1)(AbstractPath, FileDriver, AbstractPath, FileDriver, ConversionOptions) | Convierte una capa a un formato diferente. |
| static [Convert](../../aspose.gis/vectorlayer/convert/#convert_3)(string, FileDriver, string, FileDriver, ConversionOptions) | Convierte una capa a un formato diferente. |

### Ver también

* class [FeaturesSequence](../featuressequence/)
* namespace [Aspose.Gis](../../aspose.gis/)
* assembly [Aspose.GIS](../../)


