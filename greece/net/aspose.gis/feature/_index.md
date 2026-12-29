---
title: "Κλάση Feature"
second_title: "Aspose.GIS για .NET Αναφορά API"
description: "Aspose.Gis.Feature κλάση. Ένα γεωγραφικό χαρακτηριστικό που αποτελείται από γεωμετρία και προσαρμοσμένα χαρακτηριστικά"
type: docs
weight: 1620
url: /el/net/aspose.gis/feature/
---
## Feature class

Ένα γεωγραφικό χαρακτηριστικό που αποτελείται από γεωμετρία και χαρακτηριστικά ορισμένα από τον χρήστη.

```csharp
public class Feature
```

## Ιδιότητες

| Όνομα | Περιγραφή |
| --- | --- |
| [Geometry](../../aspose.gis/feature/geometry/) { get; set; } | Λαμβάνει ή ορίζει τη γεωμετρία του χαρακτηριστικού. Δεν μπορεί να είναι `null`, χρησιμοποιήστε [`Null`](../../aspose.gis.geometries/geometry/null/) για να υποδείξετε έλλειψη γεωμετρίας. |

## Μέθοδοι

| Όνομα | Περιγραφή |
| --- | --- |
| [CopyValues](../../aspose.gis/feature/copyvalues/)(Feature) | Αντιγράφει τις τιμές των χαρακτηριστικών από ένα άλλο χαρακτηριστικό. |
| [GetValue](../../aspose.gis/feature/getvalue/#getvalue)(string) | Λαμβάνει την τιμή ενός χαρακτηριστικού. |
| [GetValue&lt;T&gt;](../../aspose.gis/feature/getvalue/#getvalue_1)(string) | Λαμβάνει την τιμή ενός χαρακτηριστικού. |
| [GetValueOrDefault](../../aspose.gis/feature/getvalueordefault/#getvalueordefault)(string, object) | Λαμβάνει την τιμή ενός χαρακτηριστικού, ή [`DefaultValue`](../featureattribute/defaultvalue/) εάν η τιμή δεν έχει οριστεί ή είναι `null`. |
| [GetValueOrDefault&lt;T&gt;](../../aspose.gis/feature/getvalueordefault/#getvalueordefault_1)(string) | Λαμβάνει την τιμή ενός χαρακτηριστικού, ή [`DefaultValue`](../featureattribute/defaultvalue/) εάν η τιμή δεν έχει οριστεί ή είναι `null`. |
| [GetValueOrDefault&lt;T&gt;](../../aspose.gis/feature/getvalueordefault/#getvalueordefault_2)(string, object) | Λαμβάνει την τιμή ενός χαρακτηριστικού, ή [`DefaultValue`](../featureattribute/defaultvalue/) εάν η τιμή δεν έχει οριστεί ή είναι `null`. |
| [GetValues](../../aspose.gis/feature/getvalues/)(object[], object) | Επιστρέφει τις τιμές όλων των χαρακτηριστικών σε έναν πίνακα. |
| [GetValuesDump](../../aspose.gis/feature/getvaluesdump/)(object) | Επιστρέφει τις τιμές όλων των χαρακτηριστικών σε έναν πίνακα. Σκεφτείτε να χρησιμοποιήσετε τη μέθοδο [`GetValues`](./getvalues/) για να αποφύγετε επιπλέον κατανομή μνήμης. |
| [GetValuesList&lt;T&gt;](../../aspose.gis/feature/getvalueslist/)(string, string, int) | Λαμβάνει τις τιμές μιας ακολουθίας χαρακτηριστικών ως λίστα. |
| [IsValueNull](../../aspose.gis/feature/isvaluenull/)(string) | Καθορίζει εάν το συγκεκριμένο χαρακτηριστικό έχει οριστεί ρητά σε τιμή `null`. |
| [IsValueSet](../../aspose.gis/feature/isvalueset/)(string) | Ελέγχει εάν η τιμή του χαρακτηριστικού έχει οριστεί σε αυτό το χαρακτηριστικό. |
| [SetValue&lt;T&gt;](../../aspose.gis/feature/setvalue/)(string, T) | Ορίζει μια νέα τιμή για ένα χαρακτηριστικό. |
| [SetValueNull](../../aspose.gis/feature/setvaluenull/)(string) | Ορίζει την τιμή του χαρακτηριστικού σε `null`. |
| [SetValues](../../aspose.gis/feature/setvalues/)(object[]) | Ορίζει νέες τιμές για όλα τα χαρακτηριστικά. Επίσης, σκεφτείτε να χρησιμοποιήσετε τη μέθοδο [`CopyValues`](./copyvalues/) για να απλοποιήσετε τον ορισμό τιμών με μία κλήση. |
| [UnsetValue](../../aspose.gis/feature/unsetvalue/)(string) | Αφαιρεί την τιμή του χαρακτηριστικού από αυτό το χαρακτηριστικό. |

### Δείτε επίσης

* namespace [Aspose.Gis](../../aspose.gis/)
* assembly [Aspose.GIS](../../)


