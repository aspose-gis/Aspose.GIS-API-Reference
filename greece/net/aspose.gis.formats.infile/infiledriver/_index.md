---
title: "Κλάση InFileDriver"
second_title: "Aspose.GIS για .NET Αναφορά API"
description: "Aspose.Gis.Formats.InFile.InFileDriver κλάση. Ένας οδηγός για εργασία με δεδομένα και προσωρινή αποθήκευση σε αρχείο"
type: docs
weight: 1990
url: /el/net/aspose.gis.formats.infile/infiledriver/
---
## InFileDriver class

Ένας οδηγός για εργασία με δεδομένα και προσωρινή αποθήκευση σε αρχείο.

```csharp
public sealed class InFileDriver : FileDriver
```

## Ιδιότητες

| Όνομα | Περιγραφή |
| --- | --- |
| override [CanCreateDatasets](../../aspose.gis.formats.infile/infiledriver/cancreatedatasets/) { get; } | Λαμβάνει μια τιμή που υποδεικνύει εάν αυτός ο οδηγός μπορεί να δημιουργήσει σύνολα δεδομένων. |
| override [CanCreateLayers](../../aspose.gis.formats.infile/infiledriver/cancreatelayers/) { get; } | Λαμβάνει μια τιμή που υποδεικνύει εάν αυτός ο οδηγός μπορεί να δημιουργήσει διανυσματικά στρώματα. |
| virtual [CanOpenDatasets](../../aspose.gis/filedriver/canopendatasets/) { get; } | Λαμβάνει μια τιμή που υποδεικνύει εάν αυτός ο οδηγός μπορεί να ανοίξει σύνολα δεδομένων. |
| override [CanOpenLayers](../../aspose.gis.formats.infile/infiledriver/canopenlayers/) { get; } | Λαμβάνει μια τιμή που υποδεικνύει εάν αυτός ο οδηγός μπορεί να ανοίξει διανυσματικά στρώματα. |

## Μέθοδοι

| Όνομα | Περιγραφή |
| --- | --- |
| [CreateDataset](../../aspose.gis/filedriver/createdataset/)(AbstractPath) | Δημιουργεί ένα σύνολο δεδομένων. |
| [CreateDataset](../../aspose.gis/filedriver/createdataset/)(string) | Δημιουργεί ένα σύνολο δεδομένων. |
| virtual [CreateDataset](../../aspose.gis/filedriver/createdataset/)(AbstractPath, DriverOptions) | Δημιουργεί ένα σύνολο δεδομένων. |
| [CreateDataset](../../aspose.gis/filedriver/createdataset/)(string, DriverOptions) | Δημιουργεί ένα σύνολο δεδομένων. |
| [CreateLayer](../../aspose.gis/filedriver/createlayer/)(AbstractPath) | Δημιουργεί το στρώμα και το ανοίγει για προσθήκη. |
| [CreateLayer](../../aspose.gis/filedriver/createlayer/)(string) | Δημιουργεί το στρώμα και το ανοίγει για προσθήκη. |
| [CreateLayer](../../aspose.gis/filedriver/createlayer/)(AbstractPath, DriverOptions) | Δημιουργεί το στρώμα και το ανοίγει για προσθήκη. |
| [CreateLayer](../../aspose.gis.formats.infile/infiledriver/createlayer/#createlayer_3)(AbstractPath, InFileOptions) | Δημιουργεί ένα στρώμα και το ανοίγει για προσθήκη νέων χαρακτηριστικών. |
| [CreateLayer](../../aspose.gis/filedriver/createlayer/)(AbstractPath, SpatialReferenceSystem) | Δημιουργεί το στρώμα και το ανοίγει για προσθήκη. |
| [CreateLayer](../../aspose.gis/filedriver/createlayer/)(string, DriverOptions) | Δημιουργεί το στρώμα και το ανοίγει για προσθήκη. |
| [CreateLayer](../../aspose.gis.formats.infile/infiledriver/createlayer/#createlayer_9)(string, InFileOptions) | Δημιουργεί ένα στρώμα και το ανοίγει για προσθήκη νέων χαρακτηριστικών. |
| [CreateLayer](../../aspose.gis/filedriver/createlayer/)(string, SpatialReferenceSystem) | Δημιουργεί το στρώμα και το ανοίγει για προσθήκη. |
| override [CreateLayer](../../aspose.gis.formats.infile/infiledriver/createlayer/#createlayer_2)(AbstractPath, DriverOptions, SpatialReferenceSystem) | Δημιουργεί ένα στρώμα και το ανοίγει για προσθήκη νέων χαρακτηριστικών. |
| [CreateLayer](../../aspose.gis.formats.infile/infiledriver/createlayer/#createlayer_4)(AbstractPath, InFileOptions, SpatialReferenceSystem) | Δημιουργεί ένα στρώμα και το ανοίγει για προσθήκη νέων χαρακτηριστικών. |
| [CreateLayer](../../aspose.gis/filedriver/createlayer/)(string, DriverOptions, SpatialReferenceSystem) | Δημιουργεί το στρώμα και το ανοίγει για προσθήκη. |
| virtual [EditLayer](../../aspose.gis/filedriver/editlayer/)(AbstractPath, DriverOptions) | Ανοίγει ένα στρώμα για επεξεργασία. |
| [EditLayer](../../aspose.gis/filedriver/editlayer/)(string, DriverOptions) | Ανοίγει ένα στρώμα για επεξεργασία. |
| [OpenDataset](../../aspose.gis/filedriver/opendataset/)(AbstractPath) | Ανοίγει το σύνολο δεδομένων. |
| [OpenDataset](../../aspose.gis/filedriver/opendataset/)(string) | Ανοίγει το σύνολο δεδομένων. |
| virtual [OpenDataset](../../aspose.gis/filedriver/opendataset/)(AbstractPath, DriverOptions) | Ανοίγει το σύνολο δεδομένων. |
| [OpenDataset](../../aspose.gis/filedriver/opendataset/)(string, DriverOptions) | Ανοίγει το σύνολο δεδομένων. |
| [OpenLayer](../../aspose.gis/filedriver/openlayer/)(AbstractPath) | Ανοίγει το επίπεδο για ανάγνωση. |
| [OpenLayer](../../aspose.gis/filedriver/openlayer/)(string) | Ανοίγει το επίπεδο για ανάγνωση. |
| override [OpenLayer](../../aspose.gis.formats.infile/infiledriver/openlayer/#openlayer_1)(AbstractPath, DriverOptions) | Ανοίγει ένα στρώμα για ανάγνωση. |
| [OpenLayer](../../aspose.gis.formats.infile/infiledriver/openlayer/#openlayer_2)(AbstractPath, InFileOptions) | Ανοίγει ένα στρώμα για ανάγνωση. |
| [OpenLayer](../../aspose.gis/filedriver/openlayer/)(string, DriverOptions) | Ανοίγει το επίπεδο για ανάγνωση. |
| [OpenLayer](../../aspose.gis.formats.infile/infiledriver/openlayer/#openlayer_5)(string, InFileOptions) | Ανοίγει ένα στρώμα για ανάγνωση. |
| override [SupportsSpatialReferenceSystem](../../aspose.gis.formats.infile/infiledriver/supportsspatialreferencesystem/)(SpatialReferenceSystem) | Καθορίζει εάν το καθορισμένο σύστημα αναφοράς χώρου υποστηρίζεται από τον οδηγό. |

### Δείτε επίσης

* class [FileDriver](../../aspose.gis/filedriver/)
* namespace [Aspose.Gis.Formats.InFile](../../aspose.gis.formats.infile/)
* assembly [Aspose.GIS](../../)


