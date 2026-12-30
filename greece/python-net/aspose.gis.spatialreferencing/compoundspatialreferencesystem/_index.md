---
title: "CompoundSpatialReferenceSystem Κλάση"
type: docs
weight: 30
url: /el/python-net/aspose.gis.spatialreferencing/compoundspatialreferencesystem/
---

**Summary:** Compound SRS unites two underlying SRS, none of which can be compound.

**Module:** [aspose.gis.spatialreferencing](/psd/python-net/aspose.gis.spatialreferencing/)

**Full Name:** aspose.gis.spatialreferencing.CompoundSpatialReferenceSystem

**Inheritance:** SpatialReferenceSystem

**Aspose.PSD Version:** 25.9.0

## **Properties**
| **Name** | **Type** | **Access** | **Description** |
| :- | :- | :- | :- |
| as_compound | [CompoundSpatialReferenceSystem](/psd/python-net/aspose.gis.spatialreferencing/compoundspatialreferencesystem) | r | Επιστρέψτε αυτό. |
| as_geocentric | [GeocentricSpatialReferenceSystem](/psd/python-net/aspose.gis.spatialreferencing/geocentricspatialreferencesystem) | r | Επιστρέφει αυτό το SRS μετατρεπόμενο σε [GeocentricSpatialReferenceSystem](/psd/python-net/aspose.gis.spatialreferencing/geocentricspatialreferencesystem/).<br/>            Χρησιμοποιήστε το [SpatialReferenceSystem.type](/psd/python-net/aspose.gis.spatialreferencing/spatialreferencesystem/) για να διαπιστώσετε αν η μετατροπή είναι δυνατή. |
| as_geographic | [GeographicSpatialReferenceSystem](/psd/python-net/aspose.gis.spatialreferencing/geographicspatialreferencesystem) | r | Επιστρέψτε τη γεωγραφική αναπαράσταση αυτού του SRS. Εάν αυτό το σύνθετο SRS πράγματι αντιπροσωπεύει ένα γεωγραφικό SRS, το αποτέλεσμα θα είναι<br/>            τρισδιάστατο γεωγραφικό SRS (με διαστάσεις γεωγραφικού μήκους, γεωγραφικού πλάτους, ύψους). Διαφορετικά θα εξαχθεί εξαίρεση. |
| as_local | [LocalSpatialReferenceSystem](/psd/python-net/aspose.gis.spatialreferencing/localspatialreferencesystem) | r | Επιστρέφει αυτό το SRS μετατρεπόμενο σε [LocalSpatialReferenceSystem](/psd/python-net/aspose.gis.spatialreferencing/localspatialreferencesystem/).<br/>            Χρησιμοποιήστε το [SpatialReferenceSystem.type](/psd/python-net/aspose.gis.spatialreferencing/spatialreferencesystem/) για να διαπιστώσετε αν η μετατροπή είναι δυνατή. |
| as_projected | [ProjectedSpatialReferenceSystem](/psd/python-net/aspose.gis.spatialreferencing/projectedspatialreferencesystem) | r | Επιστρέψτε την προβλεπόμενη αναπαράσταση αυτού του SRS. Εάν αυτό το σύνθετο SRS πράγματι αντιπροσωπεύει ένα προβλεπόμενο SRS, το αποτέλεσμα θα είναι<br/>            τρισδιάστατο προβλεπόμενο SRS (με διαστάσεις X, Y, ύψους). Διαφορετικά θα εξαχθεί εξαίρεση. |
| as_vertical | [VerticalSpatialReferenceSystem](/psd/python-net/aspose.gis.spatialreferencing/verticalspatialreferencesystem) | r | Επιστρέφει αυτό το SRS μετατρεπόμενο σε [VerticalSpatialReferenceSystem](/psd/python-net/aspose.gis.spatialreferencing/verticalspatialreferencesystem/).<br/>            Χρησιμοποιήστε το [SpatialReferenceSystem.type](/psd/python-net/aspose.gis.spatialreferencing/spatialreferencesystem/) για να διαπιστώσετε αν η μετατροπή είναι δυνατή. |
| dimensions_count | int | r | Αριθμός διαστάσεων. Για σύνθετο SRS αυτό είναι το άθροισμα του αριθμού διαστάσεων των υποκείμενων SRS. |
| epsg_code | int | r | Εάν το αναγνωριστικό αυτού του αντικειμένου είναι αναγνωριστικό EPSG - επιστρέφει τον κωδικό του. Διαφορετικά - επιστρέφει -1. |
| etrs89 [static] | [GeographicSpatialReferenceSystem](/psd/python-net/aspose.gis.spatialreferencing/geographicspatialreferencesystem) | r | ETRS 89 (EPSG:4258) σύστημα αναφοράς χώρου. |
| etrs_89_lambert_azimuthal_equal_area [static] | [ProjectedSpatialReferenceSystem](/psd/python-net/aspose.gis.spatialreferencing/projectedspatialreferencesystem) | r | ETRS 89 / ETRS Lambert Azimuthal Equal Area (EPSG:3035) σύστημα αναφοράς χώρου. |
| etrs_89_lambert_conformal_conic [static] | [ProjectedSpatialReferenceSystem](/psd/python-net/aspose.gis.spatialreferencing/projectedspatialreferencesystem) | r | ETRS 89 / Lambert Conformal Conic (EPSG:3034) σύστημα αναφοράς χώρου. |
| geographic_datum | [GeographicDatum](/psd/python-net/aspose.gis.spatialreferencing/geographicdatum) | r | Επιστρέψτε το γεωγραφικό datum αυτού του SRS.<br/>            Εάν και τα [CompoundSpatialReferenceSystem.head](/psd/python-net/aspose.gis.spatialreferencing/compoundspatialreferencesystem/) και [CompoundSpatialReferenceSystem.tail](/psd/python-net/aspose.gis.spatialreferencing/compoundspatialreferencesystem/) έχουν γεωγραφικό datum - επιστρέψτε το γεωγραφικό datum του head. |
| has_geographic_datum | bool | r | Το σύνθετο SRS έχει γεωγραφικό datum εάν οποιοδήποτε από τα υποκείμενα SRS έχει γεωγραφικό datum. |
| has_prime_meridian | bool | r | Το σύνθετο SRS έχει πρωτεύον μεσημβρινό εάν οποιοδήποτε από τα υποκείμενα SRS έχει πρωτεύον μεσημβρινό. |
| head | [SpatialReferenceSystem](/psd/python-net/aspose.gis.spatialreferencing/spatialreferencesystem) | r | Πρώτο υποκείμενο SRS. |
| identifier | [Identifier](/psd/python-net/aspose.gis.spatialreferencing/identifier) | r | Αναγνωριστικό αυτού του αναγνωρίσιμου αντικειμένου. |
| is_compound | bool | r | Επιστρέφει <see langword="true" />. |
| is_single | bool | r | Επιστρέφει εάν αυτό το SRS είναι μοναδικό (δεν είναι ένωση δύο SRS). |
| is_valid | bool | r | Το ίδιο με <see cref="M:Aspose.Gis.SpatialReferencing.SpatialReferenceSystem.Validate(string@)" />, αλλά δεν επιστρέφει μήνυμα σφάλματος. |
| nad83 [static] | [GeographicSpatialReferenceSystem](/psd/python-net/aspose.gis.spatialreferencing/geographicspatialreferencesystem) | r | NAD 83 (EPSG:4269) σύστημα αναφοράς χώρου. |
| όνομα | string | r | Όνομα αυτού του αντικειμένου. |
| osgb36 [static] | [GeographicSpatialReferenceSystem](/psd/python-net/aspose.gis.spatialreferencing/geographicspatialreferencesystem) | r | OSGB 36 (EPSG:4277) σύστημα αναφοράς χώρου. |
| osgb_36_british_national_grid [static] | [ProjectedSpatialReferenceSystem](/psd/python-net/aspose.gis.spatialreferencing/projectedspatialreferencesystem) | r | OSGB 36 / British National Grid (EPSG:27700) σύστημα αναφοράς χώρου. |
| prime_meridian | [PrimeMeridian](/psd/python-net/aspose.gis.spatialreferencing/primemeridian) | r | Επιστρέψτε τον αρχικό μεσημβριακό του SRS αυτού.<br/> Εάν και τα δύο [CompoundSpatialReferenceSystem.head](/psd/python-net/aspose.gis.spatialreferencing/compoundspatialreferencesystem/) και [CompoundSpatialReferenceSystem.tail](/psd/python-net/aspose.gis.spatialreferencing/compoundspatialreferencesystem/) έχουν αρχικό μεσημβριακό - επιστρέψτε τον αρχικό μεσημβριακό του head. |
| tail | [SpatialReferenceSystem](/psd/python-net/aspose.gis.spatialreferencing/spatialreferencesystem) | r | Δεύτερο υποκείμενο SRS. |
| type | [SpatialReferenceSystemType](/psd/python-net/aspose.gis.spatialreferencing/spatialreferencesystemtype) | r | Τύπος αυτού του Compound SRS. Μπορεί να είναι [SpatialReferenceSystemType.GEOGRAPHIC](/psd/python-net/aspose.gis.spatialreferencing/spatialreferencesystemtype/) εάν<br/> αυτό το Compound SRS είναι συνδυασμός γεωγραφικού και κατακόρυφου SRS, ή [SpatialReferenceSystemType.PROJECTED](/psd/python-net/aspose.gis.spatialreferencing/spatialreferencesystemtype/) εάν<br/> αυτό το Compound SRS είναι συνδυασμός προβολικού και κατακόρυφου SRS. |
| web_mercator [static] | [ProjectedSpatialReferenceSystem](/psd/python-net/aspose.gis.spatialreferencing/projectedspatialreferencesystem) | r | Web Mercator (EPSG:3857) σύστημα αναφοράς χώρου. |
| wgs72 [static] | [GeographicSpatialReferenceSystem](/psd/python-net/aspose.gis.spatialreferencing/geographicspatialreferencesystem) | r | WGS 72 (EPSG:4322) σύστημα αναφοράς χώρου. |
| wgs84 [static] | [GeographicSpatialReferenceSystem](/psd/python-net/aspose.gis.spatialreferencing/geographicspatialreferencesystem) | r | WGS 84 (EPSG:4326) σύστημα αναφοράς χώρου. |
## **Methods**
| **Name** | **Description** |
| :- | :- |
| [create_compound(name, head, tail, identifier)](#create_compound_name_head_tail_identifier_1) | Δημιουργήστε σύνθετο SRS. |
| [create_from_epsg(epsg)](#create_from_epsg_epsg_2) | Δημιουργήστε ένα σύστημα αναφοράς χώρου βάσει του καθορισμένου κώδικα EPSG. |
| [create_from_wkt(wkt)](#create_from_wkt_wkt_3) | Δημιουργεί ένα νέο <c>SpatialReferenceSystem</c> βασισμένο σε συμβολοσειρά WKT (Well-Known Text). |
| [create_geocentric(parameters, identifier)](#create_geocentric_parameters_identifier_4) | Δημιουργήστε γεωκεντρικό SRS από προσαρμοσμένες παραμέτρους. |
| [create_geographic(parameters, identifier)](#create_geographic_parameters_identifier_5) | Δημιουργήστε γεωγραφικό SRS από προσαρμοσμένες παραμέτρους. |
| [create_local(name, datum, unit, axises, identifier)](#create_local_name_datum_unit_axises_identifier_6) | Δημιουργήστε τοπικό Σύστημα Αναφοράς Χώρου. |
| [create_projected(parameters, identifier)](#create_projected_parameters_identifier_7) | Δημιουργήστε προβολικό SRS από προσαρμοσμένες παραμέτρους. |
| [create_transformation_to(target_srs)](#create_transformation_to_target_srs_8) | Δημιουργεί μετασχηματισμό από αυτό το <c>SpatialReferenceSystem</c> σε άλλο <c>SpatialReferenceSystem</c>. |
| [create_vertical(name, vertical_datum, vertical_unit, vertical_axis, identifier)](#create_vertical_name_vertical_datum_vertical_unit_vertical_axis_identifier_9) | Δημιουργήστε κάθετο SRS. |
| [export_to_wkt()](#export_to_wkt__10) | Επιστρέφει την αναπαράσταση αυτού του SRS ως συμβολοσειρά WKT.<br/>            Η παραγόμενη συμβολοσειρά WKT θα ταιριάζει με την προδιαγραφή OGC 01-009, συνήθως ονομαζόμενη "WKT1". |
| [get_axis(dimension)](#get_axis_dimension_11) | Αποκτήστε το [Axis](/psd/python-net/aspose.gis.spatialreferencing/axis/) που περιγράφει τη διάσταση. |
| [get_unit(dimension)](#get_unit_dimension_12) | Αποκτήστε τη [Unit](/psd/python-net/aspose.gis.spatialreferencing/unit/) της διάστασης. |
| [is_equivalent(other)](#is_equivalent_other_13) | Εντοπίζει αν αυτό το SRS είναι ισοδύναμο με άλλο SRS. [SpatialReferenceSystem.is_equivalent(srs1, srs2)](/psd/python-net/aspose.gis.spatialreferencing/spatialreferencesystem/). |
| [is_equivalent(srs1, srs2)](#is_equivalent_srs1_srs2_14) | Καθορίζει αν δύο SRS είναι ισοδύναμα.<br/>            Οι ίδιες συντεταγμένες ενός ισοδύναμου SRS αντιστοιχούν στο ίδιο σημείο στη Γη.<br/>            Ορισμένες παράμετροι του ισοδύναμου SRS μπορούν να διαφέρουν, για παράδειγμα [IdentifiableObject.name](/psd/python-net/aspose.gis.spatialreferencing/identifiableobject/). |
| [try_create_from_epsg(epsg, value)](#try_create_from_epsg_epsg_value_15) | Δημιουργήστε ένα σύστημα αναφοράς χώρου βάσει του καθορισμένου κώδικα EPSG. |
| [try_create_from_wkt(wkt, value)](#try_create_from_wkt_wkt_value_16) | Δημιουργεί ένα νέο <c>SpatialReferenceSystem</c> βασισμένο σε συμβολοσειρά WKT (Well-Known Text). |
| [try_create_transformation_to(target_srs, value)](#try_create_transformation_to_target_srs_value_17) | Δημιουργεί μετασχηματισμό από αυτό το <c>SpatialReferenceSystem</c> σε άλλο <c>SpatialReferenceSystem</c>. |
| [validate(error_message)](#validate_error_message_18) | Καθορίστε εάν αυτό το SRS είναι έγκυρο. Δείτε το <see cref="M:Aspose.Gis.SpatialReferencing.SpatialReferenceSystem.Validate(string@)" /> για περιγραφή της εγκυρότητας. |


### Method: create_compound(name, head, tail, identifier)  [static] {#create_compound_name_head_tail_identifier_1}


```
 create_compound(name, head, tail, identifier) 
```

Δημιουργήστε σύνθετο SRS.

**Parameters:**

| Παράμετρος | Τύπος | Περιγραφή |
| :- | :- | :- |
| όνομα | string | Όνομα του νέου SRS. |
| head | [SpatialReferenceSystem](/psd/python-net/aspose.gis.spatialreferencing/spatialreferencesystem) | Αρχικό SRS του νέου SRS. |
| tail | [SpatialReferenceSystem](/psd/python-net/aspose.gis.spatialreferencing/spatialreferencesystem) | Τελικό SRS του νέου SRS. |
| identifier | [Identifier](/psd/python-net/aspose.gis.spatialreferencing/identifier) | Αναγνωριστικό, που θα προσαρτηθεί στο SRS. Η προσθήκη ενός Αναγνωριστικού δεν θα τροποποιήσει άλλες παραμέτρους του SRS.<br/>            Εξαρτάται από εσάς να διασφαλίσετε τη συνέπεια του αναγνωριστικού και των παραμέτρων του SRS. |

**Returns**

| Τύπος | Περιγραφή |
| :- | :- |
| [CompoundSpatialReferenceSystem](/psd/python-net/aspose.gis.spatialreferencing/compoundspatialreferencesystem) | Νέο Σύνθετο SRS. |


### Method: create_from_epsg(epsg)  [static] {#create_from_epsg_epsg_2}


```
 create_from_epsg(epsg) 
```

Δημιουργήστε ένα σύστημα αναφοράς χώρου βάσει του καθορισμένου κώδικα EPSG.

**Parameters:**

| Παράμετρος | Τύπος | Περιγραφή |
| :- | :- | :- |
| epsg | int | Κωδικός EPSG του συστήματος αναφοράς χώρου. |

**Returns**

| Τύπος | Περιγραφή |
| :- | :- |
| [SpatialReferenceSystem](/psd/python-net/aspose.gis.spatialreferencing/spatialreferencesystem) | Ένα νέο σύστημα αναφοράς χώρου με τον καθορισμένο κωδικό EPSG. |


### Method: create_from_wkt(wkt)  [static] {#create_from_wkt_wkt_3}


```
 create_from_wkt(wkt) 
```

Δημιουργεί ένα νέο <c>SpatialReferenceSystem</c> βασισμένο σε συμβολοσειρά WKT (Well-Known Text).

**Parameters:**

| Παράμετρος | Τύπος | Περιγραφή |
| :- | :- | :- |
| wkt | string | Συμβολοσειρά WKT. |

**Returns**

| Τύπος | Περιγραφή |
| :- | :- |
| [SpatialReferenceSystem](/psd/python-net/aspose.gis.spatialreferencing/spatialreferencesystem) | Νέο <c>SpatialReferenceSystem</c>. |


### Method: create_geocentric(parameters, identifier)  [static] {#create_geocentric_parameters_identifier_4}


```
 create_geocentric(parameters, identifier) 
```

Δημιουργήστε γεωκεντρικό SRS από προσαρμοσμένες παραμέτρους.

**Parameters:**

| Παράμετρος | Τύπος | Περιγραφή |
| :- | :- | :- |
| parameters | [GeocentricSpatialReferenceSystemParameters](/psd/python-net/aspose.gis.spatialreferencing/geocentricspatialreferencesystemparameters) | Παράμετροι για δημιουργία. |
| identifier | [Identifier](/psd/python-net/aspose.gis.spatialreferencing/identifier) | Αναγνωριστικό, που θα προσαρτηθεί στο SRS. Η προσθήκη ενός Αναγνωριστικού δεν θα τροποποιήσει άλλες παραμέτρους του SRS.<br/>            Εξαρτάται από εσάς να διασφαλίσετε τη συνέπεια του αναγνωριστικού και των παραμέτρων του SRS. |

**Returns**

| Τύπος | Περιγραφή |
| :- | :- |
| [GeocentricSpatialReferenceSystem](/psd/python-net/aspose.gis.spatialreferencing/geocentricspatialreferencesystem) | Νέο Γεωκεντρικό SRS. |


### Method: create_geographic(parameters, identifier)  [static] {#create_geographic_parameters_identifier_5}


```
 create_geographic(parameters, identifier) 
```

Δημιουργήστε γεωγραφικό SRS από προσαρμοσμένες παραμέτρους.

**Parameters:**

| Παράμετρος | Τύπος | Περιγραφή |
| :- | :- | :- |
| parameters | [GeographicSpatialReferenceSystemParameters](/psd/python-net/aspose.gis.spatialreferencing/geographicspatialreferencesystemparameters) | Παράμετροι για δημιουργία. |
| identifier | [Identifier](/psd/python-net/aspose.gis.spatialreferencing/identifier) | Αναγνωριστικό, που θα προσαρτηθεί στο SRS. Η προσθήκη ενός Αναγνωριστικού δεν θα τροποποιήσει άλλες παραμέτρους του SRS.<br/>            Εξαρτάται από εσάς να διασφαλίσετε τη συνέπεια του αναγνωριστικού και των παραμέτρων του SRS. |

**Returns**

| Τύπος | Περιγραφή |
| :- | :- |
| [GeographicSpatialReferenceSystem](/psd/python-net/aspose.gis.spatialreferencing/geographicspatialreferencesystem) | Νέο Γεωγραφικό SRS. |


### Method: create_local(name, datum, unit, axises, identifier)  [static] {#create_local_name_datum_unit_axises_identifier_6}


```
 create_local(name, datum, unit, axises, identifier) 
```

Δημιουργήστε τοπικό Σύστημα Αναφοράς Χώρου.

**Parameters:**

| Παράμετρος | Τύπος | Περιγραφή |
| :- | :- | :- |
| όνομα | string | Όνομα του Συστήματος Αναφοράς Χώρου. |
| datum | [LocalDatum](/psd/python-net/aspose.gis.spatialreferencing/localdatum) | Δεδομένο που θα χρησιμοποιηθεί στο SRS. |
| unit | [Unit](/psd/python-net/aspose.gis.spatialreferencing/unit) | Μονάδα που θα χρησιμοποιηθεί στο SRS. |
| άξονες | System.Collections.Generic.ICollection<Axis> | Άξονες που θα χρησιμοποιηθούν στο SRS. Πρέπει να μην είναι κενά |
| identifier | [Identifier](/psd/python-net/aspose.gis.spatialreferencing/identifier) | Αναγνωριστικό, που θα προσαρτηθεί στο SRS. Η προσθήκη ενός Αναγνωριστικού δεν θα τροποποιήσει άλλες παραμέτρους του SRS.<br/>            Εξαρτάται από εσάς να διασφαλίσετε τη συνέπεια του αναγνωριστικού και των παραμέτρων του SRS. |

**Returns**

| Τύπος | Περιγραφή |
| :- | :- |
| [LocalSpatialReferenceSystem](/psd/python-net/aspose.gis.spatialreferencing/localspatialreferencesystem) | Νέο Τοπικό Σύστημα Αναφοράς Χώρου. |


### Method: create_projected(parameters, identifier)  [static] {#create_projected_parameters_identifier_7}


```
 create_projected(parameters, identifier) 
```

Δημιουργήστε προβολικό SRS από προσαρμοσμένες παραμέτρους.

**Parameters:**

| Παράμετρος | Τύπος | Περιγραφή |
| :- | :- | :- |
| parameters | [ProjectedSpatialReferenceSystemParameters](/psd/python-net/aspose.gis.spatialreferencing/projectedspatialreferencesystemparameters) | Παράμετροι για δημιουργία. |
| identifier | [Identifier](/psd/python-net/aspose.gis.spatialreferencing/identifier) | Αναγνωριστικό, που θα προσαρτηθεί στο SRS. Η προσθήκη ενός Αναγνωριστικού δεν θα τροποποιήσει άλλες παραμέτρους του SRS.<br/>            Εξαρτάται από εσάς να διασφαλίσετε τη συνέπεια του αναγνωριστικού και των παραμέτρων του SRS. |

**Returns**

| Τύπος | Περιγραφή |
| :- | :- |
| [ProjectedSpatialReferenceSystem](/psd/python-net/aspose.gis.spatialreferencing/projectedspatialreferencesystem) | Νέο Προβολικό SRS. |


### Method: create_transformation_to(target_srs) {#create_transformation_to_target_srs_8}


```
 create_transformation_to(target_srs) 
```

Δημιουργεί μετασχηματισμό από αυτό το <c>SpatialReferenceSystem</c> σε άλλο <c>SpatialReferenceSystem</c>.

**Parameters:**

| Παράμετρος | Τύπος | Περιγραφή |
| :- | :- | :- |
| target_srs | [SpatialReferenceSystem](/psd/python-net/aspose.gis.spatialreferencing/spatialreferencesystem) | Άλλο <c>SpatialReferenceSystem</c>. |

**Returns**

| Τύπος | Περιγραφή |
| :- | :- |
| [SpatialReferenceSystemTransformation](/psd/python-net/aspose.gis.spatialreferencing/spatialreferencesystemtransformation) | Μετασχηματισμός από αυτό το <c>SpatialReferenceSystem</c> σε άλλο <c>SpatialReferenceSystem</c>. |


### Method: create_vertical(name, vertical_datum, vertical_unit, vertical_axis, identifier)  [static] {#create_vertical_name_vertical_datum_vertical_unit_vertical_axis_identifier_9}


```
 create_vertical(name, vertical_datum, vertical_unit, vertical_axis, identifier) 
```

Δημιουργήστε κάθετο SRS.

**Parameters:**

| Παράμετρος | Τύπος | Περιγραφή |
| :- | :- | :- |
| όνομα | string | Όνομα του SRS. Εάν <see langword=\"null\" />. |
| vertical_datum | [VerticalDatum](/psd/python-net/aspose.gis.spatialreferencing/verticaldatum) | Δεδομένο που θα χρησιμοποιηθεί στο SRS. |
| vertical_unit | [Unit](/psd/python-net/aspose.gis.spatialreferencing/unit) | Μονάδα που θα χρησιμοποιηθεί στο SRS. Εάν <see langword=\"null\" />, θα χρησιμοποιηθεί [Unit.meter](/psd/python-net/aspose.gis.spatialreferencing/unit/). |
| vertical_axis | [Axis](/psd/python-net/aspose.gis.spatialreferencing/axis) | Άξονας με κατεύθυνση \"up\" ή \"down\", που θα χρησιμοποιηθεί στο SRS. Εάν <see langword=\"null\" />, θα χρησιμοποιηθεί άξονας με κατεύθυνση up. |
| identifier | [Identifier](/psd/python-net/aspose.gis.spatialreferencing/identifier) | Αναγνωριστικό, που θα προσαρτηθεί στο SRS. Η προσθήκη ενός Αναγνωριστικού δεν θα τροποποιήσει άλλες παραμέτρους του SRS.<br/>            Εξαρτάται από εσάς να διασφαλίσετε τη συνέπεια του αναγνωριστικού και των παραμέτρων του SRS. |

**Returns**

| Τύπος | Περιγραφή |
| :- | :- |
| [VerticalSpatialReferenceSystem](/psd/python-net/aspose.gis.spatialreferencing/verticalspatialreferencesystem) | Νέο Κατακόρυφο SRS. |


### Method: export_to_wkt() {#export_to_wkt__10}


```
 export_to_wkt() 
```

Επιστρέφει την αναπαράσταση αυτού του SRS ως συμβολοσειρά WKT.<br/>            Η παραγόμενη συμβολοσειρά WKT θα ταιριάζει με την προδιαγραφή OGC 01-009, συνήθως ονομαζόμενη "WKT1".

**Returns**

| Τύπος | Περιγραφή |
| :- | :- |
| string | Αναπαράσταση WKT αυτού του SRS. |


### Method: get_axis(dimension) {#get_axis_dimension_11}


```
 get_axis(dimension) 
```

Αποκτήστε το [Axis](/psd/python-net/aspose.gis.spatialreferencing/axis/) που περιγράφει τη διάσταση.

**Parameters:**

| Παράμετρος | Τύπος | Περιγραφή |
| :- | :- | :- |
| διάσταση | int | Αριθμός διαστάσεων. |

**Returns**

| Τύπος | Περιγραφή |
| :- | :- |
| [Axis](/psd/python-net/aspose.gis.spatialreferencing/axis) | Άξονας που περιγράφει τη διάσταση. |


### Method: get_unit(dimension) {#get_unit_dimension_12}


```
 get_unit(dimension) 
```

Αποκτήστε τη [Unit](/psd/python-net/aspose.gis.spatialreferencing/unit/) της διάστασης.

**Parameters:**

| Παράμετρος | Τύπος | Περιγραφή |
| :- | :- | :- |
| διάσταση | int | Αριθμός διαστάσεων. |

**Returns**

| Τύπος | Περιγραφή |
| :- | :- |
| [Unit](/psd/python-net/aspose.gis.spatialreferencing/unit) | Μονάδα της διάστασης. |


### Method: is_equivalent(other) {#is_equivalent_other_13}


```
 is_equivalent(other) 
```

Εντοπίζει αν αυτό το SRS είναι ισοδύναμο με άλλο SRS. [SpatialReferenceSystem.is_equivalent(srs1, srs2)](/psd/python-net/aspose.gis.spatialreferencing/spatialreferencesystem/).

**Parameters:**

| Παράμετρος | Τύπος | Περιγραφή |
| :- | :- | :- |
| other | [SpatialReferenceSystem](/psd/python-net/aspose.gis.spatialreferencing/spatialreferencesystem) | Άλλο SRS. |

**Returns**

| Τύπος | Περιγραφή |
| :- | :- |
| bool | Τιμή bool, που υποδεικνύει αν αυτό το SRS είναι ισοδύναμο με άλλο SRS. |


### Method: is_equivalent(srs1, srs2)  [static] {#is_equivalent_srs1_srs2_14}


```
 is_equivalent(srs1, srs2) 
```

Καθορίζει αν δύο SRS είναι ισοδύναμα.<br/>            Οι ίδιες συντεταγμένες ενός ισοδύναμου SRS αντιστοιχούν στο ίδιο σημείο στη Γη.<br/>            Ορισμένες παράμετροι του ισοδύναμου SRS μπορούν να διαφέρουν, για παράδειγμα [IdentifiableObject.name](/psd/python-net/aspose.gis.spatialreferencing/identifiableobject/).

**Parameters:**

| Παράμετρος | Τύπος | Περιγραφή |
| :- | :- | :- |
| srs1 | [SpatialReferenceSystem](/psd/python-net/aspose.gis.spatialreferencing/spatialreferencesystem) | Πρώτο SRS. |
| srs2 | [SpatialReferenceSystem](/psd/python-net/aspose.gis.spatialreferencing/spatialreferencesystem) | Δεύτερο SRS. |

**Returns**

| Τύπος | Περιγραφή |
| :- | :- |
| bool | Τιμή bool, που υποδεικνύει αν δύο SRS είναι ισοδύναμα. |


### Method: try_create_from_epsg(epsg, value)  [static] {#try_create_from_epsg_epsg_value_15}


```
 try_create_from_epsg(epsg, value) 
```

Δημιουργήστε ένα σύστημα αναφοράς χώρου βάσει του καθορισμένου κώδικα EPSG.

**Parameters:**

| Παράμετρος | Τύπος | Περιγραφή |
| :- | :- | :- |
| epsg | int | Κωδικός EPSG του συστήματος αναφοράς χώρου. |
| value | [SpatialReferenceSystem[]](/psd/python-net/aspose.gis.spatialreferencing/spatialreferencesystem) | Όταν αυτή η μέθοδος επιστρέφει <see langword="true" />, περιέχει ένα SRS με τον καθορισμένο κωδικό EPSG· διαφορετικά,<br/>            περιέχει <see langword="null" />. |

**Returns**

| Τύπος | Περιγραφή |
| :- | :- |
| bool | <see langword="true" /> εάν ο καθορισμένος κωδικός EPSG είναι γνωστός και το SRS δημιουργήθηκε· <see langword="false" /> διαφορετικά. |


### Method: try_create_from_wkt(wkt, value)  [static] {#try_create_from_wkt_wkt_value_16}


```
 try_create_from_wkt(wkt, value) 
```

Δημιουργεί ένα νέο <c>SpatialReferenceSystem</c> βασισμένο σε συμβολοσειρά WKT (Well-Known Text).

**Parameters:**

| Παράμετρος | Τύπος | Περιγραφή |
| :- | :- | :- |
| wkt | string | Συμβολοσειρά WKT. |
| value | [SpatialReferenceSystem[]](/psd/python-net/aspose.gis.spatialreferencing/spatialreferencesystem) | Όταν αυτή η μέθοδος επιστρέφει <see langword="true" />, περιέχει ένα SRS που δημιουργήθηκε από WKT· διαφορετικά,<br/>            περιέχει <see langword="null" />. |

**Returns**

| Τύπος | Περιγραφή |
| :- | :- |
| bool | <see langword="true" /> εάν το SRS δημιουργήθηκε επιτυχώς· <see langword="false" /> διαφορετικά. |


### Method: try_create_transformation_to(target_srs, value) {#try_create_transformation_to_target_srs_value_17}


```
 try_create_transformation_to(target_srs, value) 
```

Δημιουργεί μετασχηματισμό από αυτό το <c>SpatialReferenceSystem</c> σε άλλο <c>SpatialReferenceSystem</c>.

**Parameters:**

| Παράμετρος | Τύπος | Περιγραφή |
| :- | :- | :- |
| target_srs | [SpatialReferenceSystem](/psd/python-net/aspose.gis.spatialreferencing/spatialreferencesystem) | Άλλο <c>SpatialReferenceSystem</c>. |
| value | [SpatialReferenceSystemTransformation[]](/psd/python-net/aspose.gis.spatialreferencing/spatialreferencesystemtransformation) | Όταν αυτή η μέθοδος επιστρέφει <see langword="true" />, περιέχει έναν μετασχηματισμό· διαφορετικά, περιέχει <see langword="null" />. |

**Returns**

| Τύπος | Περιγραφή |
| :- | :- |
| bool | Μετασχηματισμός από αυτό το <c>SpatialReferenceSystem</c> σε άλλο <c>SpatialReferenceSystem</c>. |


### Method: validate(error_message) {#validate_error_message_18}


```
 validate(error_message) 
```

Καθορίστε εάν αυτό το SRS είναι έγκυρο. Δείτε το <see cref="M:Aspose.Gis.SpatialReferencing.SpatialReferenceSystem.Validate(string@)" /> για περιγραφή της εγκυρότητας.

**Parameters:**

| Παράμετρος | Τύπος | Περιγραφή |
| :- | :- | :- |
| error_message | Συμβολοσειρά | Περιγραφή της μη εγκυρότητας (εάν το αποτέλεσμα είναι <see langword="false" />) |

**Returns**

| Τύπος | Περιγραφή |
| :- | :- |
| bool | Εάν αυτό το SRS είναι έγκυρο - <see langword="true" />, διαφορετικά - <see langword="false" />. |


