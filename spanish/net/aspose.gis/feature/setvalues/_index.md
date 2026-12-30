---
title: "Feature.SetValues"
second_title: "Referencia de la API de Aspose.GIS para .NET"
description: "Método Feature. Establece nuevos valores para todos los atributos. También considere usar el método CopyValues para simplificar la asignación de valores en una sola llamada"
type: docs
weight: 120
url: /es/net/aspose.gis/feature/setvalues/
---
## Feature.SetValues method

Establece nuevos valores para todos los atributos. También considere usar el método [`CopyValues`](../copyvalues/) para simplificar la asignación de valores en una sola llamada.

```csharp
public int SetValues(object[] values)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| valores | Object[] | La matriz de nuevos valores. |

### Valor devuelto

El número de valores de atributo establecidos.

### Excepciones

| excepción | condición |
| --- | --- |
| ArgumentNullException | El argumento no puede ser `null`. |
| ArgumentException | El atributo con este nombre no existe en esta capa. |
| InvalidOperationException | El atributo no está bloqueado. |
| InvalidCastException | El tipo del valor no implementa IConvertible. |
| FormatException | La conversión falló porque el valor tiene un formato incorrecto. |
| OverflowException | La conversión falló debido a un desbordamiento. |

## Observaciones

Este método convierte cada valor automáticamente al tipo del atributo.  La longitud de la matriz de valores no necesita coincidir con el número de atributos en el elemento. Si la longitud de la matriz es mayor que el número de atributos, todos los valores de la matriz se copian en los atributos; si es menor, solo se copian en los atributos la cantidad de valores correspondiente a la longitud de la matriz, comenzando en el valor del atributo con ordinal 0.

### Ver también

* class [Feature](../)
* namespace [Aspose.Gis](../../feature/)
* assembly [Aspose.GIS](../../../)


