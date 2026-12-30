---
title: "Feature.GetValuesDump"
second_title: "Referencia de la API de Aspose.GIS para .NET"
description: "Método Feature. Devuelve los valores de todos los atributos en una matriz. Considere usar el método GetValues para evitar una asignación de memoria adicional"
type: docs
weight: 60
url: /es/net/aspose.gis/feature/getvaluesdump/
---
## Feature.GetValuesDump method

Devuelve los valores de todos los atributos en una matriz. Considere usar el método [`GetValues`](../getvalues/) para evitar una asignación de memoria adicional.

```csharp
public object[] GetValuesDump(object defaultValue = null)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| defaultValue | Object | El valor a devolver si el valor del atributo falta (no está establecido). El valor predeterminado es `null`. Considere usar 'DBNull.Value' para separar los valores 'no establecidos' y '`null`'. |

### Valor devuelto

Una nueva matriz en la que copiar los valores de los atributos.

### Excepciones

| excepción | condición |
| --- | --- |
| ArgumentNullException | El argumento es `null`. |
| InvalidOperationException | El atributo no está bloqueado. |

## Observaciones

Los atributos de valores del feature se copian en la matriz de valores que se pasa como parámetro. Para los atributos sin valor establecido, se devuelve el parámetro 'unsetValue' especificado.

### Ver también

* class [Feature](../)
* namespace [Aspose.Gis](../../feature/)
* assembly [Aspose.GIS](../../../)


