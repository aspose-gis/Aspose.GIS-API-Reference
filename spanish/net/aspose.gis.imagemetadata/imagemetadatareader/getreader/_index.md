---
title: "ImageMetadataReader.GetReader"
second_title: "Referencia de la API de Aspose.GIS para .NET"
description: "Método ImageMetadataReader. Crea una instancia de lector para etiquetas EXIF"
type: docs
weight: 10
url: /es/net/aspose.gis.imagemetadata/imagemetadatareader/getreader/
---
## GetReader(string) {#getreader_1}

Crea una instancia de lector para etiquetas EXIF

```csharp
public static ImageMetadataReader GetReader(string fileName)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| fileName | String | Nombre completo del archivo de imagen. |

### Valor devuelto

Instancia del lector de metadatos

## Observaciones

El archivo de imagen permanecerá bloqueado para cambios hasta que se ejecute el Dispose del lector.

### Ver también

* class [ImageMetadataReader](../)
* namespace [Aspose.Gis.ImageMetadata](../../imagemetadatareader/)
* assembly [Aspose.GIS](../../../)

---

## GetReader(Stream) {#getreader}

Crea una instancia de lector para etiquetas EXIF

```csharp
public static ImageMetadataReader GetReader(Stream stream)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| stream | Stream | Secuencia de origen de datos de la imagen |

### Valor devuelto

Instancia del lector de metadatos

## Observaciones

Es importante no cerrar la secuencia de origen hasta que se ejecute el Dispose del lector.

### Ver también

* class [ImageMetadataReader](../)
* namespace [Aspose.Gis.ImageMetadata](../../imagemetadatareader/)
* assembly [Aspose.GIS](../../../)


