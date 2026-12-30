---
title: "GmlOptions.RestoreSchema"
second_title: "Referencia de la API de Aspose.GIS para .NET"
description: "Propiedad GmlOptions. Determina si Aspose.GIS puede analizar atributos en un archivo Gml en el que falta un esquema XML o no se puede cargar. Si se establece en true, el lector de Aspose.GIS no requiere la presencia de un esquema XML. El valor predeterminado es false"
type: docs
weight: 40
url: /es/net/aspose.gis.formats.gml/gmloptions/restoreschema/
---
## GmlOptions.RestoreSchema property

Determina si Aspose.GIS puede analizar atributos en un archivo Gml en el que falta un esquema XML o no se puede cargar. Si se establece en `true`, el lector de Aspose.GIS no requiere la presencia de un esquema XML. El valor predeterminado es `false`.

```csharp
public bool RestoreSchema { get; set; }
```

## Observaciones

El controlador intenta analizar automáticamente las clases de entidades y sus propiedades asociadas escaneando el archivo y buscando objetos “conocidos” para determinar la organización. Aunque este enfoque es propenso a errores, tiene la ventaja de funcionar con archivos GML incluso si el esquema XML asociado se ha perdido o no se puede cargar desde Internet.

### Ver también

* class [GmlOptions](../)
* namespace [Aspose.Gis.Formats.Gml](../../gmloptions/)
* assembly [Aspose.GIS](../../../)


