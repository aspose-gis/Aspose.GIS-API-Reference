---
title: "ImageMetadataReader.GetReader"
second_title: "Aspose.GIS per .NET Riferimento API"
description: "Metodo ImageMetadataReader. Crea un'istanza di lettore per i tag EXIF"
type: docs
weight: 10
url: /it/net/aspose.gis.imagemetadata/imagemetadatareader/getreader/
---
## GetReader(string) {#getreader_1}

Crea un'istanza del lettore per i tag EXIF

```csharp
public static ImageMetadataReader GetReader(string fileName)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| fileName | String | Nome completo del file immagine. |

### Valore di ritorno

Istanza del lettore dei metadati

## Osservazioni

Il file immagine sarà bloccato per modifiche fino a quando non verrà eseguito il Dispose del lettore.

### Vedi anche

* class [ImageMetadataReader](../)
* namespace [Aspose.Gis.ImageMetadata](../../imagemetadatareader/)
* assembly [Aspose.GIS](../../../)

---

## GetReader(Stream) {#getreader}

Crea un'istanza del lettore per i tag EXIF

```csharp
public static ImageMetadataReader GetReader(Stream stream)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| stream | Stream | Flusso di origine dei dati dell'immagine |

### Valore di ritorno

Istanza del lettore dei metadati

## Osservazioni

È importante non chiudere il flusso di origine fino a quando non verrà eseguito il Dispose del lettore.

### Vedi anche

* class [ImageMetadataReader](../)
* namespace [Aspose.Gis.ImageMetadata](../../imagemetadatareader/)
* assembly [Aspose.GIS](../../../)


