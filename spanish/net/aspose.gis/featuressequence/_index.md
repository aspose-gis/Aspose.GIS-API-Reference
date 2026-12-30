---
title: "Clase FeaturesSequence"
second_title: "Referencia de la API de Aspose.GIS para .NET"
description: "Clase Aspose.Gis.FeaturesSequence. FeaturesSequence representa un conjunto de características vectoriales"
type: docs
weight: 1660
url: /es/net/aspose.gis/featuressequence/
---
## FeaturesSequence class

`FeaturesSequence` representa un conjunto de características vectoriales.

```csharp
public abstract class FeaturesSequence : IEnumerable<Feature>
```

## Propiedades

| Nombre | Descripción |
| --- | --- |
| abstract [Attributes](../../aspose.gis/featuressequence/attributes/) { get; } | Obtiene la colección de atributos personalizados para las características en este [`VectorLayer`](../vectorlayer/). |
| abstract [SpatialReferenceSystem](../../aspose.gis/featuressequence/spatialreferencesystem/) { get; } | Obtiene el sistema de referencia espacial de esta secuencia de características. |

## Métodos

| Nombre | Descripción |
| --- | --- |
| abstract [GetEnumerator](../../aspose.gis/featuressequence/getenumerator/)() | Devuelve un enumerador que itera a través de la colección. |
| virtual [GetExtent](../../aspose.gis/featuressequence/getextent/)() | Obtiene una extensión espacial de esta capa. |
| [SaveTo](../../aspose.gis/featuressequence/saveto/#saveto)(AbstractPath, FileDriver) | Guarda la secuencia de características en la capa. |
| [SaveTo](../../aspose.gis/featuressequence/saveto/#saveto_2)(string, FileDriver) | Guarda la secuencia de características en la capa. |
| [SaveTo](../../aspose.gis/featuressequence/saveto/#saveto_1)(AbstractPath, FileDriver, SavingOptions) | Guarda la secuencia de características en la capa. |
| [SaveTo](../../aspose.gis/featuressequence/saveto/#saveto_3)(string, FileDriver, SavingOptions) | Guarda la secuencia de características en la capa. |
| [SplitTo](../../aspose.gis/featuressequence/splitto/)() | Divide las características por tipo de geometría. |
| virtual [WhereEqual&lt;T&gt;](../../aspose.gis/featuressequence/whereequal/)(string, T) | Selecciona las características cuyo valor de atributo es igual al valor proporcionado. |
| virtual [WhereGreater&lt;T&gt;](../../aspose.gis/featuressequence/wheregreater/)(string, T) | Selecciona las características cuyo valor de atributo es mayor que el valor proporcionado. |
| virtual [WhereGreaterOrEqual&lt;T&gt;](../../aspose.gis/featuressequence/wheregreaterorequal/)(string, T) | Selecciona las características cuyo valor de atributo es mayor o igual al valor proporcionado. |
| virtual [WhereIntersects](../../aspose.gis/featuressequence/whereintersects/#whereintersects)(Extent) | Filtra las características basándose en la extensión. |
| [WhereIntersects](../../aspose.gis/featuressequence/whereintersects/#whereintersects_1)(FeaturesSequence) | Filtra las características basándose en la unión de todas las geometrías en otra secuencia de características. |
| virtual [WhereIntersects](../../aspose.gis/featuressequence/whereintersects/#whereintersects_2)(IGeometry) | Filtra las características basándose en la geometría proporcionada. |
| virtual [WhereLinq](../../aspose.gis/featuressequence/wherelinq/)(Func&lt;Feature, bool&gt;) | Combina criterios de selección en una única consulta usando linq. |
| virtual [WhereNotEqual&lt;T&gt;](../../aspose.gis/featuressequence/wherenotequal/)(string, T) | Selecciona las características cuyo valor de atributo no es igual al valor proporcionado. |
| virtual [WhereNotNull](../../aspose.gis/featuressequence/wherenotnull/)(string) | Selecciona las características cuyo atributo no es nulo. |
| virtual [WhereNull](../../aspose.gis/featuressequence/wherenull/)(string) | Selecciona las características cuyo atributo es nulo. |
| virtual [WhereSet](../../aspose.gis/featuressequence/whereset/)(string) | Selecciona las características con atributo establecido. |
| virtual [WhereSmaller&lt;T&gt;](../../aspose.gis/featuressequence/wheresmaller/)(string, T) | Selecciona las características cuyo valor de atributo es menor que el valor proporcionado. |
| virtual [WhereSmallerOrEqual&lt;T&gt;](../../aspose.gis/featuressequence/wheresmallerorequal/)(string, T) | Selecciona las características cuyo valor de atributo es menor o igual al valor proporcionado. |
| virtual [WhereUnset](../../aspose.gis/featuressequence/whereunset/)(string) | Selecciona las características donde el atributo especificado no está establecido. |

### Ver también

* class [Feature](../feature/)
* namespace [Aspose.Gis](../../aspose.gis/)
* assembly [Aspose.GIS](../../)


