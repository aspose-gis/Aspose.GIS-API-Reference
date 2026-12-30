---
title: "Feature.UnsetValue"
second_title: "Referencia de la API de Aspose.GIS para .NET"
description: "Método Feature. Elimina el valor del atributo de esta entidad"
type: docs
weight: 130
url: /es/net/aspose.gis/feature/unsetvalue/
---
## Feature.UnsetValue method

Elimina el valor del atributo de esta característica.

```csharp
public void UnsetValue(string attributeName)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| attributeName | String | Nombre del atributo. |

### Excepciones

| excepción | condición |
| --- | --- |
| InvalidOperationException | El atributo no está bloqueado. |
| InvalidOperationException | El valor de este atributo no puede ser eliminado. |
| ArgumentException | El atributo con este nombre no existe en esta capa. |
| ArgumentNullException | El nombre del atributo es `null`. |

### Ver también

* class [Feature](../)
* namespace [Aspose.Gis](../../feature/)
* assembly [Aspose.GIS](../../../)


