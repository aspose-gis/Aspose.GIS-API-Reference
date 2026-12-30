---
title: "FileGdbOptions.ObjectIdFieldName"
second_title: "Referencia de la API de Aspose.GIS para .NET"
description: "Propiedad FileGdbOptions. Nombre del campo de ID de objeto"
type: docs
weight: 90
url: /es/net/aspose.gis.formats.filegdb/filegdboptions/objectidfieldname/
---
## FileGdbOptions.ObjectIdFieldName property

Nombre del campo ID del objeto.

```csharp
public string ObjectIdFieldName { get; set; }
```

### Excepciones

| excepción | condición |
| --- | --- |
| ArgumentException | El valor no es un nombre de campo válido. Un nombre de campo válido debe: No ser `null` y no estar vacío; comenzar con una letra latina o guión bajo; contener solo letras latinas, dígitos o guiones bajos |

## Observaciones

Esta es una opción de creación y no afecta la lectura ni la edición. Define el nombre del campo de ID de objeto (columna). El valor predeterminado es "OBJECTID". Si algún atributo en [`Attributes`](../../../aspose.gis/vectorlayer/attributes/) tiene un nombre igual al valor de esta propiedad, entonces ese atributo se renombrará.

### Ver también

* class [FileGdbOptions](../)
* namespace [Aspose.Gis.Formats.FileGdb](../../filegdboptions/)
* assembly [Aspose.GIS](../../../)


