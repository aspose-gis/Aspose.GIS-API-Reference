---
title: "ImageMetadataReader.GetReader"
second_title: "Référence de l'API Aspose.GIS pour .NET"
description: "Méthode ImageMetadataReader. Crée une instance de lecteur pour les balises EXIF"
type: docs
weight: 10
url: /fr/net/aspose.gis.imagemetadata/imagemetadatareader/getreader/
---
## GetReader(string) {#getreader_1}

Crée une instance de lecteur pour les balises EXIF

```csharp
public static ImageMetadataReader GetReader(string fileName)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| fileName | String | Nom complet du fichier image. |

### Valeur de retour

Instance du lecteur de métadonnées

## Remarques

Le fichier image sera verrouillé pour les modifications jusqu'à ce que la méthode Dispose du lecteur soit exécutée.

### Voir aussi

* class [ImageMetadataReader](../)
* namespace [Aspose.Gis.ImageMetadata](../../imagemetadatareader/)
* assembly [Aspose.GIS](../../../)

---

## GetReader(Stream) {#getreader}

Crée une instance de lecteur pour les balises EXIF

```csharp
public static ImageMetadataReader GetReader(Stream stream)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| stream | Stream | Flux source de données d'image |

### Valeur de retour

Instance du lecteur de métadonnées

## Remarques

Il est important de ne pas fermer le flux source jusqu'à ce que la méthode Dispose du lecteur soit exécutée.

### Voir aussi

* class [ImageMetadataReader](../)
* namespace [Aspose.Gis.ImageMetadata](../../imagemetadatareader/)
* assembly [Aspose.GIS](../../../)


