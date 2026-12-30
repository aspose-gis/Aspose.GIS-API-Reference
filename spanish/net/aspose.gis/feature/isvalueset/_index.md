---
title: "Feature.IsValueSet"
second_title: "Referencia de la API de Aspose.GIS para .NET"
description: "Método Feature. Verifica si el valor del atributo está establecido en esta entidad"
type: docs
weight: 90
url: /es/net/aspose.gis/feature/isvalueset/
---
## Feature.IsValueSet method

Comprueba si el valor del atributo está establecido en esta característica.

```csharp
public bool IsValueSet(string attributeName)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| attributeName | String | Nombre del atributo. |

### Valor devuelto

`true` si el valor del atributo especificado está establecido; de lo contrario, `false`.

### Excepciones

| excepción | condición |
| --- | --- |
| InvalidOperationException | El atributo no está bloqueado. |
| ArgumentException | El atributo con este nombre no existe en esta capa. |
| ArgumentNullException | El nombre del atributo es `null`. |

### Ver también

* class [Feature](../)
* namespace [Aspose.Gis](../../feature/)
* assembly [Aspose.GIS](../../../)


