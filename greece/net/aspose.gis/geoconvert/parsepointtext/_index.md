---
title: "GeoConvert.ParsePointText"
second_title: "Aspose.GIS για .NET Αναφορά API"
description: "Μέθοδος GeoConvert. Μετατρέπει τη συμβολοσειρά που περιέχει συντεταγμένες σε αντικείμενο IPoint"
type: docs
weight: 20
url: /el/net/aspose.gis/geoconvert/parsepointtext/
---
## GeoConvert.ParsePointText method

Μετατρέπει τη συμβολοσειρά που περιέχει συντεταγμένες σε αντικείμενο IPoint.

```csharp
public static IPoint ParsePointText(string text)
```

| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| κείμενο | String | Μια συμβολοσειρά που περιέχει συντεταγμένες προς μετατροπή. Η συμβολοσειρά πρέπει να περιέχει τόσο το γεωγραφικό πλάτος όσο και το γεωγραφικό μήκος. Οι συντεταγμένες πρέπει να διαχωρίζονται με κενό, με κόμμα ή με άνω-κάτω τελεία. |

### Τιμή επιστροφής

Αντικείμενο IPoint με συντεταγμένες που είναι ισοδύναμες με τη συμβολοσειρά εισόδου.

### Εξαιρέσεις

| εξαίρεση | συνθήκη |
| --- | --- |
| [GisException](../../gisexception/) |  |

## Σχόλια

Παραδείγματα: "80° 151°", "74°50.82', 172°08.21'", "80°;151°", "2CMB", "2CMB6682893142", "2C MB 66828 93142", "WMAQ12405535".

### Δείτε επίσης

* interface [IPoint](../../../aspose.gis.geometries/ipoint/)
* class [GeoConvert](../)
* namespace [Aspose.Gis](../../geoconvert/)
* assembly [Aspose.GIS](../../../)


