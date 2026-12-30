---
title: "FileGdbCoordinatePrecisionGrid Κλάση"
type: docs
weight: 10
url: /el/python-net/aspose.gis.formats.filegdb/filegdbcoordinateprecisiongrid/
---

**Summary:** A coordinate precision grid inside a FileGDB layer.

**Module:** [aspose.gis.formats.filegdb](/psd/python-net/aspose.gis.formats.filegdb/)

**Full Name:** aspose.gis.formats.filegdb.FileGdbCoordinatePrecisionGrid

**Aspose.PSD Version:** 25.9.0

## **Constructors**
| **Name** | **Description** |
| :- | :- |
| [FileGdbCoordinatePrecisionGrid()](#FileGdbCoordinatePrecisionGrid__1) | Αρχικοποιεί ένα νέο στιγμιότυπο της κλάσης FileGdbCoordinatePrecisionGrid |
## **Properties**
| **Name** | **Type** | **Access** | **Description** |
| :- | :- | :- | :- |
| m_origin | Nullable<double> | r/w | Λαμβάνει ή ορίζει την προέλευση της συντεταγμένης M. Εάν οριστεί σε <see langword="null" /> η προεπιλογή χρησιμοποιείται. |
| m_scale | Nullable<double> | r/w | Λαμβάνει ή ορίζει την κλίμακα της συντεταγμένης M. Εάν οριστεί σε <see langword="null" /> η προεπιλογή χρησιμοποιείται. |
| x_origin | Nullable<double> | r/w | Λαμβάνει ή ορίζει την προέλευση της συντεταγμένης X. Εάν οριστεί σε <see langword="null" /> η προεπιλογή χρησιμοποιείται. |
| xy_scale | Nullable<double> | r/w | Λαμβάνει ή ορίζει την κλίμακα των συντεταγμένων X και Y. Εάν οριστεί σε <see langword="null" /> η προεπιλογή χρησιμοποιείται. |
| y_origin | Nullable<double> | r/w | Λαμβάνει ή ορίζει την προέλευση της συντεταγμένης Y. Εάν οριστεί σε <see langword="null" /> η προεπιλογή χρησιμοποιείται. |
| z_origin | Nullable<double> | r/w | Λαμβάνει ή ορίζει την αρχή του άξονα Z. Εάν οριστεί σε <see langword=\"null\" /> χρησιμοποιείται η προεπιλογή. |
| z_scale | Nullable<double> | r/w | Λαμβάνει ή ορίζει την κλίμακα του άξονα Z. Εάν οριστεί σε <see langword=\"null\" /> χρησιμοποιείται η προεπιλογή. |
## **Methods**
| **Name** | **Description** |
| :- | :- |
| [create_from_rectangle(p1, p2)](#create_from_rectangle_p1_p2_1) | Δημιουργεί νέο <c>FileGdbCoordinatePrecisionGrid</c> έτσι ώστε όλες οι τιμές μέσα σε ένα ορθογώνιο να είναι αναπαραγώμενες. |


### Constructor: FileGdbCoordinatePrecisionGrid() {#FileGdbCoordinatePrecisionGrid__1}


```
 FileGdbCoordinatePrecisionGrid() 
```

Αρχικοποιεί ένα νέο στιγμιότυπο της κλάσης FileGdbCoordinatePrecisionGrid

### Method: create_from_rectangle(p1, p2)  [static] {#create_from_rectangle_p1_p2_1}


```
 create_from_rectangle(p1, p2) 
```

Δημιουργεί νέο <c>FileGdbCoordinatePrecisionGrid</c> έτσι ώστε όλες οι τιμές μέσα σε ένα ορθογώνιο να είναι αναπαραγώμενες.

**Parameters:**

| Παράμετρος | Τύπος | Περιγραφή |
| :- | :- | :- |
| p1 | [IPoint](/psd/python-net/aspose.gis.geometries/ipoint/) | Μία γωνία του ορθογωνίου. |
| p2 | [IPoint](/psd/python-net/aspose.gis.geometries/ipoint/) | Αντίθετη γωνία του ορθογωνίου. Πρέπει να έχει τις ίδιες διαστάσεις με το <paramref name=\"p1\" />. |

**Returns**

| Τύπος | Περιγραφή |
| :- | :- |
| [FileGdbCoordinatePrecisionGrid](/psd/python-net/aspose.gis.formats.filegdb/filegdbcoordinateprecisiongrid) | Το <c>FileGdbCoordinatePrecisionGrid</c> έτσι ώστε όλες οι τιμές μέσα σε ένα ορθογώνιο να είναι αναπαραγώμενες.<br/>            Οι τιμές εκτός του ορθογωνίου δεν είναι αναπαραγώμενες, έτσι όλες οι συντεταγμένες που θα γραφούν στο στρώμα FileGDB<br/>            πρέπει να βρίσκονται μέσα στο ορθογώνιο. |


