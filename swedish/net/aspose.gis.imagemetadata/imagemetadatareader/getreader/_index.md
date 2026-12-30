---
title: "ImageMetadataReader.GetReader"
second_title: "Aspose.GIS för .NET API-referens"
description: "ImageMetadataReader-metoden. Skapar en läsareinstans för EXIF-taggar"
type: docs
weight: 10
url: /sv/net/aspose.gis.imagemetadata/imagemetadatareader/getreader/
---
## GetReader(string) {#getreader_1}

Skapar en läsare-instans för EXIF-taggar

```csharp
public static ImageMetadataReader GetReader(string fileName)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| fileName | String | Fullständigt namn på bildfilen. |

### Returvärde

Instans av metadata-läsare

## Anmärkningar

Bildfilen kommer att låsas för ändringar tills läsarens Dispose körs.

### Se även

* class [ImageMetadataReader](../)
* namespace [Aspose.Gis.ImageMetadata](../../imagemetadatareader/)
* assembly [Aspose.GIS](../../../)

---

## GetReader(Stream) {#getreader}

Skapar en läsare-instans för EXIF-taggar

```csharp
public static ImageMetadataReader GetReader(Stream stream)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| stream | Stream | Ström för bilddatakälla |

### Returvärde

Instans av metadata-läsare

## Anmärkningar

Det är viktigt att inte stänga källströmmen förrän läsarens Dispose körs.

### Se även

* class [ImageMetadataReader](../)
* namespace [Aspose.Gis.ImageMetadata](../../imagemetadatareader/)
* assembly [Aspose.GIS](../../../)


