---
title: "Feature.GetValues"
second_title: "Referencia de la API de Aspose.GIS para .NET"
description: "Método Feature. Devuelve los valores de todos los atributos en una matriz"
type: docs
weight: 50
url: /es/net/aspose.gis/feature/getvalues/
---
## Feature.GetValues method

Devuelve los valores de todos los atributos en una matriz.

```csharp
public int GetValues(object[] values, object defaultValue = null)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| valores | Object[] | La matriz en la que copiar los valores de los atributos. |
| defaultValue | Object | El valor a devolver si el valor del atributo falta (no está establecido). El valor predeterminado es `null`. Considere usar 'DBNull.Value' para separar los valores 'no establecidos' y '`null`'. |

### Valor devuelto

Se copiaron varios atributos.

### Excepciones

| excepción | condición |
| --- | --- |
| ArgumentNullException | El argumento es `null`. |
| InvalidOperationException | El atributo no está bloqueado. |

## Observaciones

Los atributos de valores de la entidad se copian en la matriz de valores que se pasa como parámetro. Para los atributos sin valor establecido, se devuelve el parámetro 'unsetValue' especificado. La longitud de la matriz de valores no necesita coincidir con el número de atributos de la entidad. Si la longitud de la matriz es mayor que el número de atributos, todos los valores de los atributos se copian en la matriz; si es menor, solo se copian al número de valores de atributos correspondiente a la longitud de la matriz, comenzando en el atributo con ordinal 0.

### Ver también

* class [Feature](../)
* namespace [Aspose.Gis](../../feature/)
* assembly [Aspose.GIS](../../../)


