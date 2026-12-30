---
title: "Κλάση Ellipsoid"
type: docs
weight: 40
url: /el/python-net/aspose.gis.spatialreferencing/ellipsoid/
---

**Summary:** Ellipsoid represents an ellipsoid, which approximates earth.

**Module:** [aspose.gis.spatialreferencing](/psd/python-net/aspose.gis.spatialreferencing/)

**Full Name:** aspose.gis.spatialreferencing.Ellipsoid

**Inheritance:** IdentifiableObject

**Aspose.PSD Version:** 25.9.0

## **Constructors**
| **Name** | **Description** |
| :- | :- |
| [Ellipsoid(name, semi_major_axis, inverse_flattening, identifier)](#Ellipsoid_name_semi_major_axis_inverse_flattening_identifier_1) | Δημιουργεί νέο Ellipsoid. |
## **Properties**
| **Name** | **Type** | **Access** | **Description** |
| :- | :- | :- | :- |
| airy [static] | [Ellipsoid](/psd/python-net/aspose.gis.spatialreferencing/ellipsoid) | r | Ellipsoid Airy. |
| epsg_code | int | r | Εάν το αναγνωριστικό αυτού του αντικειμένου είναι αναγνωριστικό EPSG - επιστρέφει τον κωδικό του. Διαφορετικά - επιστρέφει -1. |
| grs80 [static] | [Ellipsoid](/psd/python-net/aspose.gis.spatialreferencing/ellipsoid) | r | Ellipsoid GRS 1980. |
| identifier | [Identifier](/psd/python-net/aspose.gis.spatialreferencing/identifier) | r | Αναγνωριστικό αυτού του αναγνωρίσιμου αντικειμένου. |
| inverse_flattening | double | r | Αντίστροφη επίπεδωση του ellipsoid. 0 εάν αυτό είναι σφαίρα. |
| is_sphere | bool | r | Ανιχνεύει εάν αυτό το ellipsoid είναι σφαίρα. |
| is_valid | bool | r | Ανιχνεύει εάν το ellipsoid είναι έγκυρο: ο ημικύριος άξονας του είναι μεγαλύτερος από 0 και η αντίστροφη επίπεδωση είναι θετική ή ίση με 0. |
| όνομα | string | r | Όνομα αυτού του αντικειμένου. |
| semi_major_axis | double | r | Ημι-κύριος άξονας του ellipsoid. |
| semi_minor_axis | double | r | Η semi minor axis του ελλειψοειδούς. Ισούται με τη semi major axis αν αυτό είναι σφαίρα. |
| wgs72 [static] | [Ellipsoid](/psd/python-net/aspose.gis.spatialreferencing/ellipsoid) | r | WGS 72 Ellipsoid. |
| wgs84 [static] | [Ellipsoid](/psd/python-net/aspose.gis.spatialreferencing/ellipsoid) | r | WGS 84 Ellipsoid. |
## **Methods**
| **Name** | **Description** |
| :- | :- |
| [is_equivalent(ellipsoid1, ellipsoid2)](#is_equivalent_ellipsoid1_ellipsoid2_1) | Καθορίζει αν δύο ελλειψοειδή είναι ισοδύναμα.<br/>            Αν το ελλειψοειδές A είναι ισοδύναμο με το ελλειψοειδές B, τότε έχουν τον ίδιο semi major axis και inverse flattening. |
| [is_equivalent(other)](#is_equivalent_other_2) | Καθορίζει αν δύο ελλειψοειδή είναι ισοδύναμα.<br/>            Αν το ελλειψοειδές A είναι ισοδύναμο με το ελλειψοειδές B, τότε έχουν τον ίδιο semi major axis και inverse flattening. |


### Constructor: Ellipsoid(name, semi_major_axis, inverse_flattening, identifier) {#Ellipsoid_name_semi_major_axis_inverse_flattening_identifier_1}


```
 Ellipsoid(name, semi_major_axis, inverse_flattening, identifier) 
```

Δημιουργεί νέο Ellipsoid.

**Parameters:**

| Παράμετρος | Τύπος | Περιγραφή |
| :- | :- | :- |
| όνομα | string | Όνομα του ελλειψοειδούς. |
| semi_major_axis | double | Ημι-κύριος άξονας του ellipsoid. |
| inverse_flattening | double | Inverse flattening του ελλειψοειδούς. Θα πρέπει να είναι 0 για να δημιουργηθεί σφαίροειδος. |
| identifier | [Identifier](/psd/python-net/aspose.gis.spatialreferencing/identifier) | Αναγνωριστικό του ελλειψοειδούς. |

### Method: is_equivalent(ellipsoid1, ellipsoid2)  [static] {#is_equivalent_ellipsoid1_ellipsoid2_1}


```
 is_equivalent(ellipsoid1, ellipsoid2) 
```

Καθορίζει αν δύο ελλειψοειδή είναι ισοδύναμα.<br/>            Αν το ελλειψοειδές A είναι ισοδύναμο με το ελλειψοειδές B, τότε έχουν τον ίδιο semi major axis και inverse flattening.

**Parameters:**

| Παράμετρος | Τύπος | Περιγραφή |
| :- | :- | :- |
| ellipsoid1 | [Ellipsoid](/psd/python-net/aspose.gis.spatialreferencing/ellipsoid) | Πρώτο ελλειψοειδές. |
| ellipsoid2 | [Ellipsoid](/psd/python-net/aspose.gis.spatialreferencing/ellipsoid) | Δεύτερο ελλειψοειδές. |

**Returns**

| Τύπος | Περιγραφή |
| :- | :- |
| bool | Τιμή bool, που υποδεικνύει αν δύο ελλειψοειδή είναι ισοδύναμα. |


### Method: is_equivalent(other) {#is_equivalent_other_2}


```
 is_equivalent(other) 
```

Καθορίζει αν δύο ελλειψοειδή είναι ισοδύναμα.<br/>            Αν το ελλειψοειδές A είναι ισοδύναμο με το ελλειψοειδές B, τότε έχουν τον ίδιο semi major axis και inverse flattening.

**Parameters:**

| Παράμετρος | Τύπος | Περιγραφή |
| :- | :- | :- |
| other | [Ellipsoid](/psd/python-net/aspose.gis.spatialreferencing/ellipsoid) | Άλλο ελλειψοειδές. |

**Returns**

| Τύπος | Περιγραφή |
| :- | :- |
| bool | Τιμή bool, που υποδεικνύει αν δύο ελλειψοειδή είναι ισοδύναμα. |


