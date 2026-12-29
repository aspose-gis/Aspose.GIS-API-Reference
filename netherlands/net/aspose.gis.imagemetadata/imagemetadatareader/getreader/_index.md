---
title: "ImageMetadataReader.GetReader"
second_title: "Aspose.GIS voor .NET API-referentie"
description: "ImageMetadataReader methode. Maakt een lezerinstantie voor EXIF-tags"
type: docs
weight: 10
url: /nl/net/aspose.gis.imagemetadata/imagemetadatareader/getreader/
---
## GetReader(string) {#getreader_1}

Maakt een lezer‑instantie voor EXIF-tags

```csharp
public static ImageMetadataReader GetReader(string fileName)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| bestandsnaam | String | Volledige naam van het afbeeldingsbestand. |

### Retourwaarde

Metadata-lezer instantie

## Opmerkingen

Het afbeeldingsbestand wordt vergrendeld voor wijzigingen totdat de Dispose van de lezer wordt uitgevoerd.

### Zie ook

* class [ImageMetadataReader](../)
* namespace [Aspose.Gis.ImageMetadata](../../imagemetadatareader/)
* assembly [Aspose.GIS](../../../)

---

## GetReader(Stream) {#getreader}

Maakt een lezer‑instantie voor EXIF-tags

```csharp
public static ImageMetadataReader GetReader(Stream stream)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| stroom | Stroom | Afbeeldingsgegevensbronstroom |

### Retourwaarde

Metadata-lezer instantie

## Opmerkingen

Het is belangrijk de bronstroom niet te sluiten totdat de Dispose van de lezer wordt uitgevoerd.

### Zie ook

* class [ImageMetadataReader](../)
* namespace [Aspose.Gis.ImageMetadata](../../imagemetadatareader/)
* assembly [Aspose.GIS](../../../)


