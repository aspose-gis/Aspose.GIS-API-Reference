---
title: "Feature.GetValueOrDefault"
second_title: "Referencia de la API de Aspose.GIS para .NET"
description: "Método Feature. Obtiene el valor de un atributo o DefaultValue si el valor no está establecido o es null"
type: docs
weight: 40
url: /es/net/aspose.gis/feature/getvalueordefault/
---
## GetValueOrDefault&lt;T&gt;(string) {#getvalueordefault_1}

Obtiene el valor de un atributo, o [`DefaultValue`](../../featureattribute/defaultvalue/) si el valor no está establecido o es `null`.

```csharp
public T GetValueOrDefault<T>(string attributeName)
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

Este método convierte el valor automáticamente al tipo solicitado en el parámetro de tipo genérico.

### Ver también

* class [Feature](../)
* namespace [Aspose.Gis](../../feature/)
* assembly [Aspose.GIS](../../../)

---

## GetValueOrDefault(string, object) {#getvalueordefault}

Obtiene el valor de un atributo, o [`DefaultValue`](../../featureattribute/defaultvalue/) si el valor no está establecido o es `null`.

```csharp
public object GetValueOrDefault(string attributeName, object defaultValue = null)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| attributeName | String | Nombre del atributo. |
| defaultValue | Object | El valor a devolver si el valor del atributo falta. El valor predeterminado es `null`. |

### Valor devuelto

Valor del atributo.

### Excepciones

| excepción | condición |
| --- | --- |
| ArgumentNullException | El nombre del atributo es `null`. |
| ArgumentException | El atributo con este nombre no existe en esta capa. |
| InvalidOperationException | El atributo no está bloqueado. |
| InvalidOperationException | El valor de este atributo no está establecido para este feature. |

### Ver también

* class [Feature](../)
* namespace [Aspose.Gis](../../feature/)
* assembly [Aspose.GIS](../../../)

---

## GetValueOrDefault&lt;T&gt;(string, object) {#getvalueordefault_2}

Obtiene el valor de un atributo, o [`DefaultValue`](../../featureattribute/defaultvalue/) si el valor no está establecido o es `null`.

```csharp
public T GetValueOrDefault<T>(string attributeName, object defaultValue)
```

| Parámetro | Descripción |
| --- | --- |
| T | Tipo deseado para el valor. |
| attributeName | Nombre del atributo. |
| defaultValue | El valor a devolver si el valor del atributo falta. |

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

Este método convierte el valor automáticamente al tipo solicitado en el parámetro de tipo genérico.

### Ver también

* class [Feature](../)
* namespace [Aspose.Gis](../../feature/)
* assembly [Aspose.GIS](../../../)


