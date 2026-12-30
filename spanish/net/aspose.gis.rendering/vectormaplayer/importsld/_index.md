---
title: "VectorMapLayer.ImportSld"
second_title: "Referencia de la API de Aspose.GIS para .NET"
description: "Método VectorMapLayer. Importa estilo desde el archivo Styled Layer Descriptor ubicado en la ruta especificada"
type: docs
weight: 60
url: /es/net/aspose.gis.rendering/vectormaplayer/importsld/
---
## ImportSld(string, SldImportOptions) {#importsld_1}

Importa estilo desde el archivo Styled Layer Descriptor ubicado en la ruta especificada.

```csharp
public void ImportSld(string path, SldImportOptions options = null)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| ruta | String | Ruta al archivo Styled Layer Descriptor. |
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

---

## ImportSld(AbstractPath, SldImportOptions) {#importsld}

Importa estilo desde el archivo Styled Layer Descriptor ubicado en la ruta especificada.

```csharp
public void ImportSld(AbstractPath path, SldImportOptions options = null)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| ruta | AbstractPath | Ruta al archivo Styled Layer Descriptor. |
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

* class [AbstractPath](../../../aspose.gis/abstractpath/)
* class [SldImportOptions](../../../aspose.gis.rendering.sld/sldimportoptions/)
* class [VectorMapLayer](../)
* namespace [Aspose.Gis.Rendering](../../vectormaplayer/)
* assembly [Aspose.GIS](../../../)


