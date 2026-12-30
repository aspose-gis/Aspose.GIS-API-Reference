---
title: "Clase Feature"
second_title: "Referencia de la API de Aspose.GIS para .NET"
description: "Clase Aspose.Gis.Feature. Una característica geográfica compuesta por una geometría y atributos definidos por el usuario"
type: docs
weight: 1620
url: /es/net/aspose.gis/feature/
---
## Feature class

Una entidad geográfica compuesta por una geometría y atributos definidos por el usuario.

```csharp
public class Feature
```

## Propiedades

| Nombre | Descripción |
| --- | --- |
| [Geometry](../../aspose.gis/feature/geometry/) { get; set; } | Obtiene o establece la geometría de la característica. No puede ser `null`, use [`Null`](../../aspose.gis.geometries/geometry/null/) para indicar una geometría ausente. |

## Métodos

| Nombre | Descripción |
| --- | --- |
| [CopyValues](../../aspose.gis/feature/copyvalues/)(Feature) | Copia los valores de los atributos de otra característica. |
| [GetValue](../../aspose.gis/feature/getvalue/#getvalue)(string) | Obtiene el valor de un atributo. |
| [GetValue&lt;T&gt;](../../aspose.gis/feature/getvalue/#getvalue_1)(string) | Obtiene el valor de un atributo. |
| [GetValueOrDefault](../../aspose.gis/feature/getvalueordefault/#getvalueordefault)(string, object) | Obtiene el valor de un atributo, o [`DefaultValue`](../featureattribute/defaultvalue/) si el valor no está establecido o es `null`. |
| [GetValueOrDefault&lt;T&gt;](../../aspose.gis/feature/getvalueordefault/#getvalueordefault_1)(string) | Obtiene el valor de un atributo, o [`DefaultValue`](../featureattribute/defaultvalue/) si el valor no está establecido o es `null`. |
| [GetValueOrDefault&lt;T&gt;](../../aspose.gis/feature/getvalueordefault/#getvalueordefault_2)(string, object) | Obtiene el valor de un atributo, o [`DefaultValue`](../featureattribute/defaultvalue/) si el valor no está establecido o es `null`. |
| [GetValues](../../aspose.gis/feature/getvalues/)(object[], object) | Devuelve los valores de todos los atributos en una matriz. |
| [GetValuesDump](../../aspose.gis/feature/getvaluesdump/)(object) | Devuelve los valores de todos los atributos en una matriz. Considere usar el método [`GetValues`](./getvalues/) para evitar asignaciones de memoria adicionales. |
| [GetValuesList&lt;T&gt;](../../aspose.gis/feature/getvalueslist/)(string, string, int) | Obtiene los valores de una secuencia de atributos como una lista. |
| [IsValueNull](../../aspose.gis/feature/isvaluenull/)(string) | Determina si el atributo especificado ha sido establecido explícitamente a `null`. |
| [IsValueSet](../../aspose.gis/feature/isvalueset/)(string) | Comprueba si el valor del atributo está establecido en esta característica. |
| [SetValue&lt;T&gt;](../../aspose.gis/feature/setvalue/)(string, T) | Establece un nuevo valor de un atributo. |
| [SetValueNull](../../aspose.gis/feature/setvaluenull/)(string) | Establece el valor del atributo a `null`. |
| [SetValues](../../aspose.gis/feature/setvalues/)(object[]) | Establece nuevos valores para todos los atributos. También considere usar el método [`CopyValues`](./copyvalues/) para simplificar la asignación de valores en una sola llamada. |
| [UnsetValue](../../aspose.gis/feature/unsetvalue/)(string) | Elimina el valor del atributo de esta característica. |

### Ver también

* namespace [Aspose.Gis](../../aspose.gis/)
* assembly [Aspose.GIS](../../)


