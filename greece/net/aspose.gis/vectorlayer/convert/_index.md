---
title: "VectorLayer.Convert"
second_title: "Aspose.GIS για .NET Αναφορά API"
description: "Μέθοδος VectorLayer. Μετατρέπει ένα στρώμα σε διαφορετική μορφή."
type: docs
weight: 220
url: /el/net/aspose.gis/vectorlayer/convert/
---
## Convert(string, FileDriver, string, FileDriver) {#convert_2}

Μετατρέπει ένα στρώμα σε διαφορετική μορφή.

```csharp
public static void Convert(string sourcePath, FileDriver sourceDriver, string destinationPath, 
    FileDriver destinationDriver)
```

| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| sourcePath | String | Διαδρομή προς το στρώμα που θα μετατραπεί. |
| sourceDriver | FileDriver | Ο οδηγός μορφής για το στρώμα προέλευσης. |
| destinationPath | String | Διαδρομή προς το στρώμα που θα δημιουργηθεί ως αποτέλεσμα της μετατροπής. |
| destinationDriver | FileDriver | Ο οδηγός μορφής για το στρώμα προορισμού. |

### Εξαιρέσεις

| εξαίρεση | συνθήκη |
| --- | --- |
| ArgumentNullException | Κάποια από τις διαδρομές είναι `null`. |

### Δείτε επίσης

* class [FileDriver](../../filedriver/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)

---

## Convert(AbstractPath, FileDriver, AbstractPath, FileDriver) {#convert}

Μετατρέπει ένα στρώμα σε διαφορετική μορφή.

```csharp
public static void Convert(AbstractPath sourcePath, FileDriver sourceDriver, 
    AbstractPath destinationPath, FileDriver destinationDriver)
```

| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| sourcePath | AbstractPath | Διαδρομή προς το στρώμα που θα μετατραπεί. |
| sourceDriver | FileDriver | Ο οδηγός μορφής για το στρώμα προέλευσης. |
| destinationPath | AbstractPath | Διαδρομή προς το στρώμα που θα δημιουργηθεί ως αποτέλεσμα της μετατροπής. |
| destinationDriver | FileDriver | Ο οδηγός μορφής για το στρώμα προορισμού. |

### Εξαιρέσεις

| εξαίρεση | συνθήκη |
| --- | --- |
| ArgumentNullException | Κάποια από τις διαδρομές είναι `null`. |

### Δείτε επίσης

* class [AbstractPath](../../abstractpath/)
* class [FileDriver](../../filedriver/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)

---

## Convert(string, FileDriver, string, FileDriver, ConversionOptions) {#convert_3}

Μετατρέπει ένα στρώμα σε διαφορετική μορφή.

```csharp
public static void Convert(string sourcePath, FileDriver sourceDriver, string destinationPath, 
    FileDriver destinationDriver, ConversionOptions options)
```

| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| sourcePath | String | Διαδρομή προς το στρώμα που θα μετατραπεί. |
| sourceDriver | FileDriver | Ο οδηγός μορφής για το στρώμα προέλευσης. |
| destinationPath | String | Διαδρομή προς το στρώμα που θα δημιουργηθεί ως αποτέλεσμα της μετατροπής. |
| destinationDriver | FileDriver | Ο οδηγός μορφής για το στρώμα προορισμού. |
| επιλογές | ConversionOptions | Επιλογές για τη διαδικασία μετατροπής. |

### Εξαιρέσεις

| εξαίρεση | συνθήκη |
| --- | --- |
| ArgumentNullException | Κάποια από τις διαδρομές είναι `null`. |
| ArgumentException | Το αντικείμενο Options έχει λανθασμένο τύπο για αυτόν τον οδηγό. |
| [GisException](../../gisexception/) | Σφάλμα ανάγνωσης ή εγγραφής του χαρακτηριστικού στο/από το αρχείο. |
| IOException | Παρουσιάστηκε σφάλμα I/O. |
| NotSupportedException | Το σύστημα αναφοράς χώρου που καθορίζεται στις *options* δεν υποστηρίζεται από το *destinationDriver*. |
| [TransformationException](../../../aspose.gis.spatialreferencing/transformationexception/) | Η μετατροπή της γεωμετρίας των χαρακτηριστικών από το σύστημα αναφοράς χώρου προέλευσης στο σύστημα αναφοράς χώρου προορισμού απέτυχε. |

### Δείτε επίσης

* class [FileDriver](../../filedriver/)
* class [ConversionOptions](../../conversionoptions/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)

---

## Convert(AbstractPath, FileDriver, AbstractPath, FileDriver, ConversionOptions) {#convert_1}

Μετατρέπει ένα στρώμα σε διαφορετική μορφή.

```csharp
public static void Convert(AbstractPath sourcePath, FileDriver sourceDriver, 
    AbstractPath destinationPath, FileDriver destinationDriver, ConversionOptions options)
```

| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| sourcePath | AbstractPath | Διαδρομή προς το στρώμα που θα μετατραπεί. |
| sourceDriver | FileDriver | Ο οδηγός μορφής για το στρώμα προέλευσης. |
| destinationPath | AbstractPath | Διαδρομή προς το στρώμα που θα δημιουργηθεί ως αποτέλεσμα της μετατροπής. |
| destinationDriver | FileDriver | Ο οδηγός μορφής για το στρώμα προορισμού. |
| επιλογές | ConversionOptions | Επιλογές για τη διαδικασία μετατροπής. |

### Εξαιρέσεις

| εξαίρεση | συνθήκη |
| --- | --- |
| ArgumentNullException | Κάποια από τις διαδρομές είναι `null`. |
| ArgumentException | Το αντικείμενο Options έχει λανθασμένο τύπο για αυτόν τον οδηγό. |
| [GisException](../../gisexception/) | Σφάλμα ανάγνωσης ή εγγραφής του χαρακτηριστικού στο/από το αρχείο. |
| IOException | Παρουσιάστηκε σφάλμα I/O. |
| NotSupportedException | Το σύστημα αναφοράς χώρου που καθορίζεται στις *options* δεν υποστηρίζεται από το *destinationDriver*. |
| [TransformationException](../../../aspose.gis.spatialreferencing/transformationexception/) | Η μετατροπή της γεωμετρίας των χαρακτηριστικών από το σύστημα αναφοράς χώρου προέλευσης στο σύστημα αναφοράς χώρου προορισμού απέτυχε. |

### Δείτε επίσης

* class [AbstractPath](../../abstractpath/)
* class [FileDriver](../../filedriver/)
* class [ConversionOptions](../../conversionoptions/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)


