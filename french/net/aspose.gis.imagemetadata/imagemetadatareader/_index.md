---
title: "Classe ImageMetadataReader"
second_title: "Référence de l'API Aspose.GIS pour .NET"
description: "Aspose.Gis.ImageMetadata.ImageMetadataReader classe. Classe pour modifier et ajouter certaines balises EXIF"
type: docs
weight: 3080
url: /fr/net/aspose.gis.imagemetadata/imagemetadatareader/
---
## ImageMetadataReader class

Classe pour modifier, ajouter certaines balises EXIF

```csharp
public class ImageMetadataReader : IDisposable
```

## Méthodes

| Nom | Description |
| --- | --- |
| static [GetReader](../../aspose.gis.imagemetadata/imagemetadatareader/getreader/#getreader)(Stream) | Crée une instance de lecteur pour les balises EXIF |
| static [GetReader](../../aspose.gis.imagemetadata/imagemetadatareader/getreader/#getreader_1)(string) | Crée une instance de lecteur pour les balises EXIF |
| [Dispose](../../aspose.gis.imagemetadata/imagemetadatareader/dispose/)() | Implémentation publique du modèle Dispose appelable par les consommateurs. |
| [ReadData](../../aspose.gis.imagemetadata/imagemetadatareader/readdata/)() | Extrait toutes les balises EXIF prises en charge |
| [Save](../../aspose.gis.imagemetadata/imagemetadatareader/save/#save)(Stream) | Enregistrement des modifications dans un flux séparé |
| [Save](../../aspose.gis.imagemetadata/imagemetadatareader/save/#save_2)(string) | Enregistrer dans un nouveau fichier car l'original est verrouillé pour les modifications |
| [Save](../../aspose.gis.imagemetadata/imagemetadatareader/save/#save_1)(Stream, ImageFormat) | Enregistrement des modifications dans un flux séparé |
| [Save](../../aspose.gis.imagemetadata/imagemetadatareader/save/#save_3)(string, ImageFormat) | Enregistrer dans un nouveau fichier car l'original est verrouillé pour les modifications |
| [SetArtist](../../aspose.gis.imagemetadata/imagemetadatareader/setartist/)(string) | Enregistrement de la balise EXIF Artist, ajout ou écrasement des données. |
| [SetDescription](../../aspose.gis.imagemetadata/imagemetadatareader/setdescription/)(string) | Enregistrement de la balise EXIF ImageDescription, ajout ou écrasement des données. |
| [SetGeoLocation](../../aspose.gis.imagemetadata/imagemetadatareader/setgeolocation/)(double, double) | Enregistrement des balises EXIF GPSLatitudeRef, GPSLongitudeRef, GPSLatitude et GPSLongitude, ajout ou écrasement des données. |
| [SetImageSize](../../aspose.gis.imagemetadata/imagemetadatareader/setimagesize/)(int, int) | Enregistrement des balises EXIF ImageWidth et ImageHeight, ajout ou écrasement des données. |
| [SetModifyDate](../../aspose.gis.imagemetadata/imagemetadatareader/setmodifydate/)(DateTime) | Enregistrement de la balise EXIF ModifyDate (DataTime), ajout ou écrasement des données. |
| [TryGetArtist](../../aspose.gis.imagemetadata/imagemetadatareader/trygetartist/)(out string) | Il tente de trouver la balise EXIF Artist, si la balise n'est pas trouvée il renvoie null |
| [TryGetDescription](../../aspose.gis.imagemetadata/imagemetadatareader/trygetdescription/)(out string) | Il tente de trouver la balise EXIF ImageDescription, si la balise n'est pas trouvée il renvoie null |
| [TryGetGeoLocation](../../aspose.gis.imagemetadata/imagemetadatareader/trygetgeolocation/)(out GeoLocation) | Il tente de trouver l'ensemble de balises EXIF GPSLatitudeRef, GPSLongitudeRef, GPSLatitude, GPSLongitude, si les balises ne sont pas présentes il renvoie null |
| [TryGetImageSize](../../aspose.gis.imagemetadata/imagemetadatareader/trygetimagesize/)(out ImageSize) | Il tente de trouver l'ensemble de balises EXIF ImageWidth et ImageHeight, si les balises ne sont pas présentes il renvoie null |
| [TryGetModifyDate](../../aspose.gis.imagemetadata/imagemetadatareader/trygetmodifydate/)(out DateTime) | Il tente de trouver la balise EXIF ModifyDate (DataTime), si la balise n'est pas trouvée il renvoie la valeur par défaut de DataTime |

### Voir aussi

* namespace [Aspose.Gis.ImageMetadata](../../aspose.gis.imagemetadata/)
* assembly [Aspose.GIS](../../)


