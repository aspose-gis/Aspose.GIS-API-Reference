---
title: "Feature.IsValueNull"
second_title: "Referencia de la API de Aspose.GIS para .NET"
description: "Método Feature. Determina si el atributo especificado ha sido establecido explícitamente a valor nulo"
type: docs
weight: 80
url: /es/net/aspose.gis/feature/isvaluenull/
---
## Feature.IsValueNull method

Determina si el atributo especificado ha sido establecido explícitamente a `null`.

```csharp
public bool IsValueNull(string attributeName)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| attributeName | String | Nombre del atributo. |

### Valor devuelto

`true` si el valor del atributo es `null`; de lo contrario, `false`.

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


