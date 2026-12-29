---
title: "FileGdbCoordinatePrecisionGrid.CreateFromRectangle"
second_title: "Aspose.GIS για .NET Αναφορά API"
description: "Μέθοδος FileGdbCoordinatePrecisionGrid. Δημιουργεί νέο FileGdbCoordinatePrecisionGrid έτσι ώστε όλες οι τιμές μέσα σε ένα ορθογώνιο να είναι αναπαραγώγιμες"
type: docs
weight: 20
url: /el/net/aspose.gis.formats.filegdb/filegdbcoordinateprecisiongrid/createfromrectangle/
---
## FileGdbCoordinatePrecisionGrid.CreateFromRectangle method

Δημιουργεί νέο `FileGdbCoordinatePrecisionGrid` ώστε όλες οι τιμές μέσα σε ένα ορθογώνιο να είναι αντιπροσωπευτικές.

```csharp
public static FileGdbCoordinatePrecisionGrid CreateFromRectangle(IPoint p1, IPoint p2)
```

| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| p1 | IPoint | Μία γωνία του ορθογωνίου. |
| p2 | IPoint | Αντίθετη γωνία του ορθογωνίου. Πρέπει να έχει τις ίδιες διαστάσεις με *p1*. |

### Τιμή επιστροφής

Το `FileGdbCoordinatePrecisionGrid` έτσι ώστε όλες οι τιμές μέσα σε ένα ορθογώνιο να είναι αναπαραγώγιμες. Οι τιμές εκτός του ορθογωνίου δεν είναι αναπαραγώγιμες, επομένως όλες οι συντεταγμένες που θα γραφούν στο επίπεδο FileGDB πρέπει να βρίσκονται μέσα στο ορθογώνιο.

### Εξαιρέσεις

| εξαίρεση | συνθήκη |
| --- | --- |
| ArgumentNullException | Το όρισμα είναι `null`. |
| ArgumentException | *p1* και *p2* δεν σχηματίζουν έγκυρο μη κενό ορθογώνιο: *p1* ή *p2* είναι κενό. Οι σημαίες 'HasZ' του *p1* δεν ισοδυναμούν με τη σημαία 'HasZ' του *p2* Οι σημαίες 'HasM' του *p1* δεν ισοδυναμούν με τη σημαία 'HasM' του *p2* Η συντεταγμένη 'X' του *p1* είναι ίση με τη συντεταγμένη 'X' του *p2* Η συντεταγμένη 'Y' του *p1* είναι ίση με τη συντεταγμένη 'Y' του *p2* Η συντεταγμένη 'Z' του *p1* είναι ίση με τη συντεταγμένη 'Z' του *p2* Η συντεταγμένη 'M' του *p1* είναι ίση με τη συντεταγμένη 'M' του *p2* Οποιαδήποτε συντεταγμένη είναι NaN ή άπειρη. |

### Δείτε επίσης

* interface [IPoint](../../../aspose.gis.geometries/ipoint/)
* class [FileGdbCoordinatePrecisionGrid](../)
* namespace [Aspose.Gis.Formats.FileGdb](../../filegdbcoordinateprecisiongrid/)
* assembly [Aspose.GIS](../../../)


