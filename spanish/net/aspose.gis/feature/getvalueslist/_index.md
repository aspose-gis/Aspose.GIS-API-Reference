---
title: "Feature.GetValuesList"
second_title: "Referencia de la API de Aspose.GIS para .NET"
description: "Método Feature. Obtiene los valores de una secuencia de atributos como una lista"
type: docs
weight: 70
url: /es/net/aspose.gis/feature/getvalueslist/
---
## Feature.GetValuesList&lt;T&gt; method

Obtiene los valores de una secuencia de atributos como una lista.

```csharp
public List<T> GetValuesList<T>(string attributeName, string separator, int count = 0)
```

| Parámetro | Descripción |
| --- | --- |
| T | Tipo deseado para los valores. |
| attributeName | Nombre del atributo. |
| separator | Una cadena que se utiliza para separar el nombre del atributo y el valor del índice de la secuencia. |
| count | Cantidad de valores a devolver (los valores faltantes se rellenan con null) |

### Valor devuelto

Lista de valores de los atributos cuyos nombres difieren por el valor del índice de la secuencia.

### Excepciones

| excepción | condición |
| --- | --- |
| ArgumentNullException | El nombre del atributo es `null`. |
| ArgumentException | El atributo con este nombre no existe en esta capa. |
| InvalidOperationException | El atributo no está bloqueado. |
| InvalidOperationException | El valor de este atributo no está establecido para este feature. |
| InvalidCastException | El tipo solicitado no implementa IConvertible. |
| InvalidCastException | El valor del atributo es `null`, pero el tipo solicitado es un tipo de valor. |
| FormatException | La conversión falló porque el valor tiene un formato incorrecto. |
| OverflowException | La conversión falló debido a un desbordamiento. |

## Observaciones

Esto usa [`GetValue`](../getvalue/) para obtener un solo valor. Por lo tanto, este método convierte el valor automáticamente al tipo solicitado en el parámetro de tipo genérico. Si no se encuentra el atributo con índice 0, generará ArgumentException.

### Ver también

* class [Feature](../)
* namespace [Aspose.Gis](../../feature/)
* assembly [Aspose.GIS](../../../)


