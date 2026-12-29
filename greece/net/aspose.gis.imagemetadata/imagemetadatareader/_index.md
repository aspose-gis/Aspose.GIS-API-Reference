---
title: "Κλάση ImageMetadataReader"
second_title: "Aspose.GIS για .NET Αναφορά API"
description: "Aspose.Gis.ImageMetadata.ImageMetadataReader κλάση. Κλάση για επεξεργασία και προσθήκη ορισμένων ετικετών EXIF"
type: docs
weight: 3080
url: /el/net/aspose.gis.imagemetadata/imagemetadatareader/
---
## ImageMetadataReader class

Κλάση για επεξεργασία, προσθήκη κάποιων ετικετών EXIF

```csharp
public class ImageMetadataReader : IDisposable
```

## Μέθοδοι

| Όνομα | Περιγραφή |
| --- | --- |
| static [GetReader](../../aspose.gis.imagemetadata/imagemetadatareader/getreader/#getreader)(Stream) | Δημιουργεί μια παρουσία αναγνώστη για ετικέτες EXIF |
| static [GetReader](../../aspose.gis.imagemetadata/imagemetadatareader/getreader/#getreader_1)(string) | Δημιουργεί μια παρουσία αναγνώστη για ετικέτες EXIF |
| [Dispose](../../aspose.gis.imagemetadata/imagemetadatareader/dispose/)() | Δημόσια υλοποίηση του προτύπου Dispose που μπορεί να κληθεί από τους καταναλωτές. |
| [ReadData](../../aspose.gis.imagemetadata/imagemetadatareader/readdata/)() | Εξάγει όλες τις υποστηριζόμενες ετικέτες EXIF |
| [Save](../../aspose.gis.imagemetadata/imagemetadatareader/save/#save)(Stream) | Αποθήκευση αλλαγών σε ξεχωριστό ρεύμα |
| [Save](../../aspose.gis.imagemetadata/imagemetadatareader/save/#save_2)(string) | Αποθήκευση σε νέο αρχείο επειδή το αρχικό είναι κλειδωμένο για αλλαγές |
| [Save](../../aspose.gis.imagemetadata/imagemetadatareader/save/#save_1)(Stream, ImageFormat) | Αποθήκευση αλλαγών σε ξεχωριστό ρεύμα |
| [Save](../../aspose.gis.imagemetadata/imagemetadatareader/save/#save_3)(string, ImageFormat) | Αποθήκευση σε νέο αρχείο επειδή το αρχικό είναι κλειδωμένο για αλλαγές |
| [SetArtist](../../aspose.gis.imagemetadata/imagemetadatareader/setartist/)(string) | Αποθήκευση της ετικέτας EXIF Artist, προσθήκη ή αντικατάσταση των δεδομένων. |
| [SetDescription](../../aspose.gis.imagemetadata/imagemetadatareader/setdescription/)(string) | Αποθήκευση της ετικέτας EXIF ImageDescription, προσθήκη ή αντικατάσταση των δεδομένων. |
| [SetGeoLocation](../../aspose.gis.imagemetadata/imagemetadatareader/setgeolocation/)(double, double) | Αποθήκευση των ετικετών EXIF GPSLatitudeRef, GPSLongitudeRef, GPSLatitude και GPSLongitude, προσθήκη ή αντικατάσταση των δεδομένων. |
| [SetImageSize](../../aspose.gis.imagemetadata/imagemetadatareader/setimagesize/)(int, int) | Αποθήκευση των ετικετών EXIF ImageWidth και ImageHeight, προσθήκη ή αντικατάσταση των δεδομένων. |
| [SetModifyDate](../../aspose.gis.imagemetadata/imagemetadatareader/setmodifydate/)(DateTime) | Αποθήκευση της ετικέτας EXIF ModifyDate (DataTime), προσθήκη ή αντικατάσταση των δεδομένων. |
| [TryGetArtist](../../aspose.gis.imagemetadata/imagemetadatareader/trygetartist/)(out string) | Προσπαθεί να βρει την ετικέτα EXIF Artist, εάν η ετικέτα δεν βρεθεί επιστρέφει null |
| [TryGetDescription](../../aspose.gis.imagemetadata/imagemetadatareader/trygetdescription/)(out string) | Προσπαθεί να βρει την ετικέτα EXIF ImageDescription, εάν η ετικέτα δεν βρεθεί επιστρέφει null |
| [TryGetGeoLocation](../../aspose.gis.imagemetadata/imagemetadatareader/trygetgeolocation/)(out GeoLocation) | Προσπαθεί να βρει το σύνολο ετικετών EXIF GPSLatitudeRef, GPSLongitudeRef, GPSLatitude, GPSLongitude, εάν οι ετικέτες δεν παρουσιαστούν επιστρέφει null |
| [TryGetImageSize](../../aspose.gis.imagemetadata/imagemetadatareader/trygetimagesize/)(out ImageSize) | Προσπαθεί να βρει το σύνολο ετικετών EXIF ImageWidth και ImageHeight, εάν οι ετικέτες δεν παρουσιαστούν επιστρέφει null |
| [TryGetModifyDate](../../aspose.gis.imagemetadata/imagemetadatareader/trygetmodifydate/)(out DateTime) | Προσπαθεί να βρει την ετικέτα EXIF ModifyDate (DataTime), εάν η ετικέτα δεν βρεθεί επιστρέφει την προεπιλεγμένη τιμή DataTime |

### Δείτε επίσης

* namespace [Aspose.Gis.ImageMetadata](../../aspose.gis.imagemetadata/)
* assembly [Aspose.GIS](../../)


