---
title: "Feature.GetValue"
second_title: "Referencia de la API de Aspose.GIS para .NET"
description: "Método Feature. Obtiene el valor de un atributo"
type: docs
weight: 30
url: /es/net/aspose.gis/feature/getvalue/
---
## GetValue(string) {#getvalue}

Obtiene el valor de un atributo.

```csharp
public object GetValue(string attributeName)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| attributeName | String | Nombre del atributo. |

### Valor devuelto

Valor del atributo.

### Excepciones

| excepción | condición |
| --- | --- |
| ArgumentNullException | El nombre del atributo es `null`. |
| ArgumentException | El atributo con este nombre no existe en esta capa. |
| InvalidOperationException | El atributo no está bloqueado. |
| InvalidOperationException | El valor de este atributo no está establecido para este feature. |

## Observaciones

Si la capa no requiere que sus entidades tengan valores para todos los atributos definidos para la capa, este método puede fallar con InvalidOperationException cuando se solicita un valor faltante. Al trabajar con dichas capas, considere usar [`GetValueOrDefault`](../getvalueordefault/).

### Ver también

* class [Feature](../)
* namespace [Aspose.Gis](../../feature/)
* assembly [Aspose.GIS](../../../)

---

## GetValue&lt;T&gt;(string) {#getvalue_1}

Obtiene el valor de un atributo.

```csharp
public T GetValue<T>(string attributeName)
```

| Parámetro | Descripción |
| --- | --- |
| T | Tipo deseado para el valor. |
| attributeName | Nombre del atributo. |

### Valor devuelto

Valor del atributo.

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

Este método convierte el valor automáticamente al tipo solicitado en el parámetro de tipo genérico.  Si la capa no requiere que sus entidades tengan valores para todos los atributos definidos para la capa, este método puede fallar con InvalidOperationException cuando se solicita un valor faltante. Al trabajar con dichas capas, considere usar [`GetValueOrDefault`](../getvalueordefault/).

### Ver también

* class [Feature](../)
* namespace [Aspose.Gis](../../feature/)
* assembly [Aspose.GIS](../../../)


