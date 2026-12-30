---
title: "VectorMapLayer.ImportSldFromString"
second_title: "Referencia de la API de Aspose.GIS para .NET"
description: "Método VectorMapLayer. Importa estilo desde la cadena Styled Layer Descriptor especificada"
type: docs
weight: 70
url: /es/net/aspose.gis.rendering/vectormaplayer/importsldfromstring/
---
## VectorMapLayer.ImportSldFromString method

Importa estilo desde la cadena Styled Layer Descriptor especificada.

```csharp
public void ImportSldFromString(string sld, SldImportOptions options = null)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| sld | String | Descriptor de Capa Estilizada. |
| opciones | SldImportOptions | Opciones de importación. |

### Excepciones

| excepción | condición |
| --- | --- |
| ArgumentNullException | El argumento es `null`. |
| XmlException | Se produjo un error al analizar el XML. |
| FormatException | No se encontró estilo SLD en el XML. |

## Observaciones

Este método sobrescribe el valor de la propiedad [`Symbolizer`](../symbolizer/).

### Ver también

* class [SldImportOptions](../../../aspose.gis.rendering.sld/sldimportoptions/)
* class [VectorMapLayer](../)
* namespace [Aspose.Gis.Rendering](../../vectormaplayer/)
* assembly [Aspose.GIS](../../../)


