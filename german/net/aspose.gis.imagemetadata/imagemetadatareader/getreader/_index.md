---
title: "ImageMetadataReader.GetReader"
second_title: "Aspose.GIS für .NET API-Referenz"
description: "ImageMetadataReader-Methode. Erstellt eine Reader-Instanz für EXIF-Tags"
type: docs
weight: 10
url: /de/net/aspose.gis.imagemetadata/imagemetadatareader/getreader/
---
## GetReader(string) {#getreader_1}

Erstellt eine Reader-Instanz für EXIF-Tags

```csharp
public static ImageMetadataReader GetReader(string fileName)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| fileName | String | Vollständiger Name der Bilddatei. |

### Rückgabewert

Metadaten-Reader-Instanz

## Bemerkungen

Die Bilddatei wird für Änderungen gesperrt, bis die Dispose-Methode des Readers ausgeführt wird.

### Siehe auch

* class [ImageMetadataReader](../)
* namespace [Aspose.Gis.ImageMetadata](../../imagemetadatareader/)
* assembly [Aspose.GIS](../../../)

---

## GetReader(Stream) {#getreader}

Erstellt eine Reader-Instanz für EXIF-Tags

```csharp
public static ImageMetadataReader GetReader(Stream stream)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| stream | Stream | Bilddaten-Quellstream |

### Rückgabewert

Metadaten-Reader-Instanz

## Bemerkungen

Es ist wichtig, den Quellstream nicht zu schließen, bis die Dispose-Methode des Readers ausgeführt wird.

### Siehe auch

* class [ImageMetadataReader](../)
* namespace [Aspose.Gis.ImageMetadata](../../imagemetadatareader/)
* assembly [Aspose.GIS](../../../)


