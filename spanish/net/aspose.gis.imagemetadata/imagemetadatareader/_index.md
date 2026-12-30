---
title: "Clase ImageMetadataReader"
second_title: "Referencia de la API de Aspose.GIS para .NET"
description: "Clase Aspose.Gis.ImageMetadata.ImageMetadataReader. Clase para editar y añadir algunas etiquetas EXIF"
type: docs
weight: 3080
url: /es/net/aspose.gis.imagemetadata/imagemetadatareader/
---
## ImageMetadataReader class

Clase para editar, agregar algunas etiquetas EXIF

```csharp
public class ImageMetadataReader : IDisposable
```

## Métodos

| Nombre | Descripción |
| --- | --- |
| static [GetReader](../../aspose.gis.imagemetadata/imagemetadatareader/getreader/#getreader)(Stream) | Crea una instancia de lector para etiquetas EXIF |
| static [GetReader](../../aspose.gis.imagemetadata/imagemetadatareader/getreader/#getreader_1)(string) | Crea una instancia de lector para etiquetas EXIF |
| [Dispose](../../aspose.gis.imagemetadata/imagemetadatareader/dispose/)() | Implementación pública del patrón Dispose accesible por los consumidores. |
| [ReadData](../../aspose.gis.imagemetadata/imagemetadatareader/readdata/)() | Extrae todas las etiquetas EXIF compatibles |
| [Save](../../aspose.gis.imagemetadata/imagemetadatareader/save/#save)(Stream) | Guardando cambios en un flujo separado |
| [Save](../../aspose.gis.imagemetadata/imagemetadatareader/save/#save_2)(string) | Guardar en un nuevo archivo ya que el original está bloqueado para cambios |
| [Save](../../aspose.gis.imagemetadata/imagemetadatareader/save/#save_1)(Stream, ImageFormat) | Guardando cambios en un flujo separado |
| [Save](../../aspose.gis.imagemetadata/imagemetadatareader/save/#save_3)(string, ImageFormat) | Guardar en un nuevo archivo ya que el original está bloqueado para cambios |
| [SetArtist](../../aspose.gis.imagemetadata/imagemetadatareader/setartist/)(string) | Guardando la etiqueta EXIF Artist, añadiendo o sobrescribiendo los datos. |
| [SetDescription](../../aspose.gis.imagemetadata/imagemetadatareader/setdescription/)(string) | Guardando la etiqueta EXIF ImageDescription, añadiendo o sobrescribiendo los datos. |
| [SetGeoLocation](../../aspose.gis.imagemetadata/imagemetadatareader/setgeolocation/)(double, double) | Guardando las etiquetas EXIF GPSLatitudeRef, GPSLongitudeRef, GPSLatitude y GPSLongitude, añadiendo o sobrescribiendo los datos. |
| [SetImageSize](../../aspose.gis.imagemetadata/imagemetadatareader/setimagesize/)(int, int) | Guardando las etiquetas EXIF ImageWidth y ImageHeight, añadiendo o sobrescribiendo los datos. |
| [SetModifyDate](../../aspose.gis.imagemetadata/imagemetadatareader/setmodifydate/)(DateTime) | Guardando la etiqueta EXIF ModifyDate (DataTime), añadiendo o sobrescribiendo los datos. |
| [TryGetArtist](../../aspose.gis.imagemetadata/imagemetadatareader/trygetartist/)(out string) | Intenta encontrar la etiqueta EXIF Artist, si la etiqueta no se encuentra devuelve null |
| [TryGetDescription](../../aspose.gis.imagemetadata/imagemetadatareader/trygetdescription/)(out string) | Intenta encontrar la etiqueta EXIF ImageDescription, si la etiqueta no se encuentra devuelve null |
| [TryGetGeoLocation](../../aspose.gis.imagemetadata/imagemetadatareader/trygetgeolocation/)(out GeoLocation) | Intenta encontrar el conjunto de etiquetas EXIF GPSLatitudeRef, GPSLongitudeRef, GPSLatitude, GPSLongitude, si las etiquetas no están presentes devuelve null |
| [TryGetImageSize](../../aspose.gis.imagemetadata/imagemetadatareader/trygetimagesize/)(out ImageSize) | Intenta encontrar el conjunto de etiquetas EXIF ImageWidth y ImageHeight, si las etiquetas no están presentes devuelve null |
| [TryGetModifyDate](../../aspose.gis.imagemetadata/imagemetadatareader/trygetmodifydate/)(out DateTime) | Intenta encontrar la etiqueta EXIF ModifyDate (DataTime), si la etiqueta no se encuentra devuelve el valor predeterminado de DataTime |

### Ver también

* namespace [Aspose.Gis.ImageMetadata](../../aspose.gis.imagemetadata/)
* assembly [Aspose.GIS](../../)


