---
title: "FeaturesSequence.SaveTo"
second_title: "Aspose.GIS για .NET Αναφορά API"
description: "Μέθοδος FeaturesSequence. Αποθηκεύει τη σειρά χαρακτηριστικών σε στρώση"
type: docs
weight: 50
url: /el/net/aspose.gis/featuressequence/saveto/
---
## SaveTo(string, FileDriver) {#saveto_2}

Αποθηκεύει τη σειρά χαρακτηριστικών στο στρώμα.

```csharp
public void SaveTo(string destinationPath, FileDriver destinationDriver)
```

| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| destinationPath | String | Διαδρομή προς το στρώμα εξόδου. |
| destinationDriver | FileDriver | Ο οδηγός μορφής για το στρώμα εξόδου. |

### Εξαιρέσεις

| εξαίρεση | συνθήκη |
| --- | --- |
| ArgumentNullException | Κάθε όρισμα είναι `null`. |
| [GisException](../../gisexception/) | Σφάλμα ανάγνωσης ή εγγραφής του χαρακτηριστικού στο/από το αρχείο. |
| IOException | Παρουσιάστηκε σφάλμα I/O. |
| [TransformationException](../../../aspose.gis.spatialreferencing/transformationexception/) | Η μετατροπή της γεωμετρίας των χαρακτηριστικών από το σύστημα αναφοράς χώρου προέλευσης στο σύστημα αναφοράς χώρου προορισμού απέτυχε. |

### Δείτε επίσης

* class [FileDriver](../../filedriver/)
* class [FeaturesSequence](../)
* namespace [Aspose.Gis](../../featuressequence/)
* assembly [Aspose.GIS](../../../)

---

## SaveTo(AbstractPath, FileDriver) {#saveto}

Αποθηκεύει τη σειρά χαρακτηριστικών στο στρώμα.

```csharp
public void SaveTo(AbstractPath destinationPath, FileDriver destinationDriver)
```

| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| destinationPath | AbstractPath | Διαδρομή προς το στρώμα εξόδου. |
| destinationDriver | FileDriver | Ο οδηγός μορφής για το στρώμα εξόδου. |

### Εξαιρέσεις

| εξαίρεση | συνθήκη |
| --- | --- |
| [GisException](../../gisexception/) | Σφάλμα ανάγνωσης ή εγγραφής του χαρακτηριστικού στο/από το αρχείο. |
| IOException | Παρουσιάστηκε σφάλμα I/O. |
| [TransformationException](../../../aspose.gis.spatialreferencing/transformationexception/) | Η μετατροπή της γεωμετρίας των χαρακτηριστικών από το σύστημα αναφοράς χώρου προέλευσης στο σύστημα αναφοράς χώρου προορισμού απέτυχε. |

### Δείτε επίσης

* class [AbstractPath](../../abstractpath/)
* class [FileDriver](../../filedriver/)
* class [FeaturesSequence](../)
* namespace [Aspose.Gis](../../featuressequence/)
* assembly [Aspose.GIS](../../../)

---

## SaveTo(string, FileDriver, SavingOptions) {#saveto_3}

Αποθηκεύει τη σειρά χαρακτηριστικών στο στρώμα.

```csharp
public void SaveTo(string destinationPath, FileDriver destinationDriver, SavingOptions options)
```

| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| destinationPath | String | Διαδρομή προς το στρώμα εξόδου. |
| destinationDriver | FileDriver | Ο οδηγός μορφής για το στρώμα εξόδου. |
| επιλογές | SavingOptions | Επιλογές για τη διαδικασία αποθήκευσης. |

### Εξαιρέσεις

| εξαίρεση | συνθήκη |
| --- | --- |
| [GisException](../../gisexception/) | Σφάλμα ανάγνωσης ή εγγραφής του χαρακτηριστικού στο/από το αρχείο. |
| IOException | Παρουσιάστηκε σφάλμα I/O. |
| [TransformationException](../../../aspose.gis.spatialreferencing/transformationexception/) | Η μετατροπή της γεωμετρίας των χαρακτηριστικών από το σύστημα αναφοράς χώρου προέλευσης στο σύστημα αναφοράς χώρου προορισμού απέτυχε. |
| NotSupportedException | Το σύστημα αναφοράς χώρου που καθορίζεται στις *options* δεν υποστηρίζεται από το *destinationDriver*. |

### Δείτε επίσης

* class [FileDriver](../../filedriver/)
* class [SavingOptions](../../savingoptions/)
* class [FeaturesSequence](../)
* namespace [Aspose.Gis](../../featuressequence/)
* assembly [Aspose.GIS](../../../)

---

## SaveTo(AbstractPath, FileDriver, SavingOptions) {#saveto_1}

Αποθηκεύει τη σειρά χαρακτηριστικών στο στρώμα.

```csharp
public void SaveTo(AbstractPath destinationPath, FileDriver destinationDriver, 
    SavingOptions options)
```

| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| destinationPath | AbstractPath | Διαδρομή προς το στρώμα εξόδου. |
| destinationDriver | FileDriver | Ο οδηγός μορφής για το στρώμα εξόδου. |
| επιλογές | SavingOptions | Επιλογές για τη διαδικασία αποθήκευσης. |

### Εξαιρέσεις

| εξαίρεση | συνθήκη |
| --- | --- |
| [GisException](../../gisexception/) | Σφάλμα ανάγνωσης ή εγγραφής του χαρακτηριστικού στο/από το αρχείο. |
| IOException | Παρουσιάστηκε σφάλμα I/O. |
| [TransformationException](../../../aspose.gis.spatialreferencing/transformationexception/) | Η μετατροπή της γεωμετρίας των χαρακτηριστικών από το σύστημα αναφοράς χώρου προέλευσης στο σύστημα αναφοράς χώρου προορισμού απέτυχε. |
| NotSupportedException | Το σύστημα αναφοράς χώρου που καθορίζεται στις *options* δεν υποστηρίζεται από το *destinationDriver*. |

### Δείτε επίσης

* class [AbstractPath](../../abstractpath/)
* class [FileDriver](../../filedriver/)
* class [SavingOptions](../../savingoptions/)
* class [FeaturesSequence](../)
* namespace [Aspose.Gis](../../featuressequence/)
* assembly [Aspose.GIS](../../../)


