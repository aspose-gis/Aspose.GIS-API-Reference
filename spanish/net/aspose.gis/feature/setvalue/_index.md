---
title: "Feature.SetValue"
second_title: "Referencia de la API de Aspose.GIS para .NET"
description: "Método Feature. Establece un nuevo valor de un atributo"
type: docs
weight: 100
url: /es/net/aspose.gis/feature/setvalue/
---
## Feature.SetValue&lt;T&gt; method

Establece un nuevo valor de un atributo.

```csharp
public void SetValue<T>(string attributeName, T value)
```

| Parámetro | Descripción |
| --- | --- |
| T | El tipo del valor. |
| attributeName | El nombre del atributo. |
| valor | El valor del atributo. |

### Excepciones

| excepción | condición |
| --- | --- |
| ArgumentNullException | El nombre del atributo es `null`. |
| ArgumentException | El atributo con este nombre no existe en esta capa. |
| InvalidOperationException | El atributo no está bloqueado. |
| InvalidCastException | El tipo del valor no implementa IConvertible. |
| FormatException | La conversión falló porque el valor tiene un formato incorrecto. |
| OverflowException | La conversión falló debido a un desbordamiento. |

## Observaciones

Este método convierte el valor automáticamente al tipo del atributo.

### Ver también

* class [Feature](../)
* namespace [Aspose.Gis](../../feature/)
* assembly [Aspose.GIS](../../../)


