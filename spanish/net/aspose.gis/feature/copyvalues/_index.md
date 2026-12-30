---
title: "Feature.CopyValues"
second_title: "Referencia de la API de Aspose.GIS para .NET"
description: "Método Feature. Copia los valores de los atributos de otra entidad"
type: docs
weight: 20
url: /es/net/aspose.gis/feature/copyvalues/
---
## Feature.CopyValues method

Copia los valores de los atributos de otra característica.

```csharp
public void CopyValues(Feature inputFeature)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| inputFeature | Feature | La entidad de la cual copiar los valores. |

### Excepciones

| excepción | condición |
| --- | --- |
| ArgumentNullException | El argumento es `null`. |
| ArgumentException | El atributo con este nombre no existe en esta capa. |
| InvalidOperationException | El atributo no está bloqueado. |
| InvalidOperationException | El valor de entrada es nulo y el atributo en esta entidad no puede ser nulo. |
| [GisException](../../gisexception/) | Un atributo tiene el mismo nombre pero diferentes tipos de datos en las entidades. |

## Observaciones

Este método solo copia los atributos con nombres coincidentes.

### Ver también

* class [Feature](../)
* namespace [Aspose.Gis](../../feature/)
* assembly [Aspose.GIS](../../../)


