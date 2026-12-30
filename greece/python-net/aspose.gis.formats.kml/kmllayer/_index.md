---
title: "KmlLayer Κλάση"
type: docs
weight: 140
url: /el/python-net/aspose.gis.formats.kml/kmllayer/
---

**Summary:** Represents a Kml layer with non-destructive behavior that supports read and writing of features and attributes at one time.<br/>            A Kml layer is a collection of geographic features, stored in a file.

**Module:** [aspose.gis.formats.kml](/psd/python-net/aspose.gis.formats.kml/)

**Full Name:** aspose.gis.formats.kml.KmlLayer

**Inheritance:** VectorLayer

**Aspose.PSD Version:** 25.9.0

## **Properties**
| **Name** | **Type** | **Access** | **Description** |
| :- | :- | :- | :- |
| attributes | [BaseFeatureAttributeCollection](/psd/python-net/aspose.gis/basefeatureattributecollection) | r | Λαμβάνει τη συλλογή των προσαρμοσμένων ιδιοτήτων για τα χαρακτηριστικά σε αυτό το [VectorLayer](/psd/python-net/aspose.gis/vectorlayer/). |
| αριθμός | int | r | Λαμβάνει τον αριθμό των χαρακτηριστικών σε αυτό το επίπεδο. |
| driver | [Driver](/psd/python-net/aspose.gis/driver) | r | Λαμβάνει το [KmlLayer.driver](/psd/python-net/aspose.gis.formats.kml/kmllayer/) που δημιούργησε αυτό το επίπεδο. |
| features | [Feature[]](/psd/python-net/aspose.gis/feature) | r | Λαμβάνει τη λίστα των χαρακτηριστικών. |
| geometry_type | [GeometryType](/psd/python-net/aspose.gis.geometries/geometrytype/) | r | Λαμβάνει τον τύπο της γεωμετρίας για το επίπεδο. |
| ground_overlay_list | System.Collections.Generic.List<Aspose.Gis.Formats.Kml.SpecificFields.KmlGroundOverlayInfo> | r | Λίστα των KmlGroundOverlayInfo από κόμβους GroundOverlay |
| network_link_list | System.Collections.Generic.List<Aspose.Gis.Formats.Kml.SpecificFields.KmlNetworkLinkInfo> | r | Λίστα των KmlNetworkLinkInfo από κόμβους NetworkLink |
| region_list | System.Collections.Generic.List<Aspose.Gis.Formats.Kml.SpecificFields.KmlRegionInfo> | r | Λίστα των KmlRegionInfo από κόμβους Region |
| spatial_reference_system | [SpatialReferenceSystem](/psd/python-net/aspose.gis.spatialreferencing/spatialreferencesystem/) | r | Λάβετε το σύστημα αναφοράς χώρου αυτού του επιπέδου. Για KML αυτό είναι πάντα WGS84. |
## **Methods**
| **Name** | **Description** |
| :- | :- |
| [add(feature)](#add_feature_1) | Προσθέτει ένα νέο χαρακτηριστικό στο επίπεδο, εάν υποστηρίζεται από το [VectorLayer](/psd/python-net/aspose.gis/vectorlayer/) του [VectorLayer.driver](/psd/python-net/aspose.gis/vectorlayer/). |
| [add(feature, style)](#add_feature_style_2) | Προσθέτει ένα νέο χαρακτηριστικό με το καθορισμένο στυλ στο επίπεδο, εάν υποστηρίζεται από το [VectorLayer](/psd/python-net/aspose.gis/vectorlayer/) του [VectorLayer.driver](/psd/python-net/aspose.gis/vectorlayer/). |
| [as_in_memory()](#as_in_memory__3) | Δημιουργήστε ένα αντίγραφο επιπέδου ως μορφή InMemory. |
| [construct_feature()](#construct_feature__4) | Δημιουργεί (αλλά δεν προσθέτει στο επίπεδο) ένα νέο χαρακτηριστικό με ιδιότητες που ταιριάζουν με τη συλλογή ιδιοτήτων αυτού του επιπέδου.<br/>            Όταν ολοκληρωθεί η ρύθμιση των δεδομένων για το χαρακτηριστικό, χρησιμοποιήστε το [VectorLayer.add(feature)](/psd/python-net/aspose.gis/vectorlayer/) για να προσθέσετε το χαρακτηριστικό στο επίπεδο. |
| [convert(source_path, source_driver, destination_path, destination_driver)](#convert_source_path_source_driver_destination_path_destination_driver_5) | Μετατρέψτε ένα στρώμα σε διαφορετική μορφή. |
| [convert(source_path, source_driver, destination_path, destination_driver)](#convert_source_path_source_driver_destination_path_destination_driver_6) | Μετατρέψτε ένα στρώμα σε διαφορετική μορφή. |
| [convert(source_path, source_driver, destination_path, destination_driver, options)](#convert_source_path_source_driver_destination_path_destination_driver_options_7) | Μετατρέψτε ένα στρώμα σε διαφορετική μορφή. |
| [convert(source_path, source_driver, destination_path, destination_driver, options)](#convert_source_path_source_driver_destination_path_destination_driver_options_8) | Μετατρέψτε ένα στρώμα σε διαφορετική μορφή. |
| [copy_attributes(features_sequence)](#copy_attributes_features_sequence_9) | Αντιγράφει τα χαρακτηριστικά άλλου [VectorLayer](/psd/python-net/aspose.gis/vectorlayer/) σε αυτό. |
| [copy_attributes(features_sequence, converter)](#copy_attributes_features_sequence_converter_10) | Αντιγράφει τα χαρακτηριστικά άλλου [VectorLayer](/psd/python-net/aspose.gis/vectorlayer/) σε αυτό. |
| [create(path, driver)](#create_path_driver_11) | Δημιουργεί το στρώμα και το ανοίγει για προσθήκη νέων χαρακτηριστικών. |
| [create(path, driver)](#create_path_driver_12) | Δημιουργεί το στρώμα και το ανοίγει για προσθήκη νέων χαρακτηριστικών. |
| [create(path, driver, options)](#create_path_driver_options_13) | Δημιουργεί το στρώμα και το ανοίγει για προσθήκη νέων χαρακτηριστικών. |
| [create(path, driver, options)](#create_path_driver_options_14) | Δημιουργεί το στρώμα και το ανοίγει για προσθήκη νέων χαρακτηριστικών. |
| [create(path, driver, options, spatial_reference_system)](#create_path_driver_options_spatial_reference_system_15) | Δημιουργεί το στρώμα και το ανοίγει για προσθήκη. |
| [create(path, driver, options, spatial_reference_system)](#create_path_driver_options_spatial_reference_system_16) | Δημιουργεί το στρώμα και το ανοίγει για προσθήκη. |
| [create(path, driver, spatial_reference_system)](#create_path_driver_spatial_reference_system_17) | Δημιουργεί το στρώμα και το ανοίγει για προσθήκη. |
| [create(path, driver, spatial_reference_system)](#create_path_driver_spatial_reference_system_18) | Δημιουργεί το στρώμα και το ανοίγει για προσθήκη. |
| [get_extent()](#get_extent__19) | Λαμβάνει το χωρικό εύρος αυτού του στρώματος. |
| [intersection_by_geometry(layer)](#intersection_by_geometry_layer_20) | Διασταυρώνει ένα στρώμα με το τρέχον στρώμα βάσει γεωμετρίας. |
| [join(layer, options)](#join_layer_options_21) | Συνδέει ένα στρώμα με το τρέχον στρώμα. |
| [join_by_geometry(layer, options)](#join_by_geometry_layer_options_22) | Συνδέει ένα στρώμα με το τρέχον στρώμα βάσει γεωμετρίας. |
| [nearest_to(point)](#nearest_to_point_23) | Λαμβάνει το πλησιέστερο χαρακτηριστικό προς το δοσμένο σημείο. |
| [nearest_to(x, y)](#nearest_to_x_y_24) | Λαμβάνει το πλησιέστερο χαρακτηριστικό προς τη δοσμένη συντεταγμένη. |
| [open(path, driver)](#open_path_driver_25) | Ανοίξτε το στρώμα για ανάγνωση. |
| [open(path, driver)](#open_path_driver_26) | Ανοίξτε το στρώμα για ανάγνωση. |
| [open(path, driver, options)](#open_path_driver_options_27) | Ανοίξτε το στρώμα για ανάγνωση. |
| [open(path, driver, options)](#open_path_driver_options_28) | Ανοίξτε το στρώμα για ανάγνωση. |
| [remove_at(index)](#remove_at_index_29) | Αφαιρέστε το [Feature](/psd/python-net/aspose.gis/feature/) στον καθορισμένο δείκτη. |
| [replace_at(index, feature)](#replace_at_index_feature_30) | Αντικαταστήστε το [Feature](/psd/python-net/aspose.gis/feature/) στον καθορισμένο δείκτη. |
| [save_to(destination_path, destination_driver)](#save_to_destination_path_destination_driver_31) | Αποθηκεύει τη σειρά χαρακτηριστικών στο στρώμα. |
| [save_to(destination_path, destination_driver)](#save_to_destination_path_destination_driver_32) | Αποθηκεύει τη σειρά χαρακτηριστικών στο στρώμα. |
| [save_to(destination_path, destination_driver, options)](#save_to_destination_path_destination_driver_options_33) | Αποθηκεύει τη σειρά χαρακτηριστικών στο στρώμα. |
| [save_to(destination_path, destination_driver, options)](#save_to_destination_path_destination_driver_options_34) | Αποθηκεύει τη σειρά χαρακτηριστικών στο στρώμα. |
| [split_to()](#split_to__35) | Διαχωρίζει τα χαρακτηριστικά ανά τύπο γεωμετρίας. |
| [use_attributes_index(index_path, attribute_name, force_rebuild)](#use_attributes_index_index_path_attribute_name_force_rebuild_36) | Φορτώνει το ευρετήριο χαρακτηριστικών για να επιταχύνει το φιλτράρισμα κατά τιμή χαρακτηριστικών σε μεθόδους φιλτραρίσματος όπως Aspose.Gis.FeaturesSequence.WhereGreater``1(string,``0).<br/>            Εάν το ευρετήριο δεν υπάρχει, το δημιουργεί πρώτα. Χρησιμοποιήστε <paramref name=\"forceRebuild\" /> για να εξαναγκάσετε την επαναδημιουργία του ευρετηρίου. |
| [use_attributes_index(index_path, attribute_name, force_rebuild)](#use_attributes_index_index_path_attribute_name_force_rebuild_37) | Φορτώνει το ευρετήριο χαρακτηριστικών για να επιταχύνει το φιλτράρισμα κατά τιμή χαρακτηριστικών σε μεθόδους φιλτραρίσματος όπως Aspose.Gis.FeaturesSequence.WhereGreater``1(string,``0).<br/>            Εάν το ευρετήριο δεν υπάρχει, το δημιουργεί πρώτα. Χρησιμοποιήστε <paramref name=\"forceRebuild\" /> για να εξαναγκάσετε την επαναδημιουργία του ευρετηρίου. |
| [use_spatial_index(index_path, force_rebuild)](#use_spatial_index_index_path_force_rebuild_38) | Φορτώνει το χωρικό ευρετήριο για να επιταχύνει το φιλτράρισμα κατά τιμή χαρακτηριστικών σε μεθόδους φιλτραρίσματος όπως Aspose.Gis.FeaturesSequence.WhereIntersects(Aspose.Gis.Geometries.IGeometry)<br/>            και Aspose.Gis.VectorLayer.NearestTo(float,float).<br/>            Εάν το ευρετήριο δεν υπάρχει, το δημιουργεί πρώτα. Χρησιμοποιήστε <paramref name=\"forceRebuild\" /> για να εξαναγκάσετε την επαναδημιουργία του ευρετηρίου. |
| [use_spatial_index(index_path, force_rebuild)](#use_spatial_index_index_path_force_rebuild_39) | Φορτώνει το χωρικό ευρετήριο για να επιταχύνει το φιλτράρισμα κατά τιμή χαρακτηριστικών σε μεθόδους φιλτραρίσματος όπως Aspose.Gis.FeaturesSequence.WhereIntersects(Aspose.Gis.Geometries.IGeometry)<br/>            και Aspose.Gis.VectorLayer.NearestTo(float,float).<br/>            Εάν το ευρετήριο δεν υπάρχει, το δημιουργεί πρώτα. Χρησιμοποιήστε <paramref name=\"forceRebuild\" /> για να εξαναγκάσετε την επαναδημιουργία του ευρετηρίου. |
| [where_equal(attribute_name, value)](#where_equal_attribute_name_value_40) | Επιλέγει χαρακτηριστικά με τιμή ιδιότητας ίση με την δοσμένη τιμή. |
| [where_greater(attribute_name, value)](#where_greater_attribute_name_value_41) | Επιλέγει χαρακτηριστικά με τιμή ιδιότητας μεγαλύτερη από την δοσμένη τιμή. |
| [where_greater_or_equal(attribute_name, value)](#where_greater_or_equal_attribute_name_value_42) | Επιλέγει χαρακτηριστικά με τιμή ιδιότητας μεγαλύτερη ή ίση με την δοσμένη τιμή. |
| [where_intersects(extent)](#where_intersects_extent_43) | Φιλτράρει χαρακτηριστικά βάσει του εύρους. |
| [where_intersects(geometry)](#where_intersects_geometry_44) | Φιλτράρει χαρακτηριστικά βάσει της δοσμένης γεωμετρίας. |
| [where_intersects(sequence)](#where_intersects_sequence_45) | Φιλτράρει χαρακτηριστικά βάσει της ένωσης όλων των γεωμετριών σε άλλη σειρά χαρακτηριστικών. |
| [where_not_equal(attribute_name, value)](#where_not_equal_attribute_name_value_46) | Επιλέγει χαρακτηριστικά με τιμή ιδιότητας διαφορετική από την δοσμένη τιμή. |
| [where_not_null(attribute_name)](#where_not_null_attribute_name_47) | Επιλέγει χαρακτηριστικά με ιδιότητα διαφορετική από το null. |
| [where_null(attribute_name)](#where_null_attribute_name_48) | Επιλέγει χαρακτηριστικά με ιδιότητα ίση με το null. |
| [where_set(attribute_name)](#where_set_attribute_name_49) | Επιλέγει χαρακτηριστικά με το χαρακτηριστικό ορισμένο. |
| [where_smaller(attribute_name, value)](#where_smaller_attribute_name_value_50) | Επιλέγει χαρακτηριστικά με τιμή χαρακτηριστικού μικρότερη από την παρεχόμενη τιμή. |
| [where_smaller_or_equal(attribute_name, value)](#where_smaller_or_equal_attribute_name_value_51) | Επιλέγει χαρακτηριστικά με τιμή χαρακτηριστικού μικρότερη ή ίση με την παρεχόμενη τιμή. |
| [where_unset(attribute_name)](#where_unset_attribute_name_52) | Επιλέγει χαρακτηριστικά όπου το καθορισμένο χαρακτηριστικό δεν είναι ορισμένο. |


### Method: add(feature) {#add_feature_1}


```
 add(feature) 
```

Προσθέτει ένα νέο χαρακτηριστικό στο επίπεδο, εάν υποστηρίζεται από το [VectorLayer](/psd/python-net/aspose.gis/vectorlayer/) του [VectorLayer.driver](/psd/python-net/aspose.gis/vectorlayer/).

**Parameters:**

| Παράμετρος | Τύπος | Περιγραφή |
| :- | :- | :- |
| feature | [Feature](/psd/python-net/aspose.gis/feature) | Το χαρακτηριστικό προς προσθήκη. |

### Method: add(feature, style) {#add_feature_style_2}


```
 add(feature, style) 
```

Προσθέτει ένα νέο χαρακτηριστικό με το καθορισμένο στυλ στο επίπεδο, εάν υποστηρίζεται από το [VectorLayer](/psd/python-net/aspose.gis/vectorlayer/) του [VectorLayer.driver](/psd/python-net/aspose.gis/vectorlayer/).

**Parameters:**

| Παράμετρος | Τύπος | Περιγραφή |
| :- | :- | :- |
| feature | [Feature](/psd/python-net/aspose.gis/feature) | Το χαρακτηριστικό προς προσθήκη. |
| style | [IFeatureStyle](/psd/python-net/aspose.gis/ifeaturestyle) | Το στυλ του χαρακτηριστικού. Χρησιμοποιήστε <see langword="null" /> για να υποδείξετε ότι λείπει το στυλ. |

### Method: as_in_memory() {#as_in_memory__3}


```
 as_in_memory() 
```

Δημιουργήστε ένα αντίγραφο επιπέδου ως μορφή InMemory.

**Returns**

| Τύπος | Περιγραφή |
| :- | :- |
| [VectorLayer](/psd/python-net/aspose.gis/vectorlayer) | Το InMemory Layer. |


### Method: construct_feature() {#construct_feature__4}


```
 construct_feature() 
```

Δημιουργεί (αλλά δεν προσθέτει στο επίπεδο) ένα νέο χαρακτηριστικό με ιδιότητες που ταιριάζουν με τη συλλογή ιδιοτήτων αυτού του επιπέδου.<br/>            Όταν ολοκληρωθεί η ρύθμιση των δεδομένων για το χαρακτηριστικό, χρησιμοποιήστε το [VectorLayer.add(feature)](/psd/python-net/aspose.gis/vectorlayer/) για να προσθέσετε το χαρακτηριστικό στο επίπεδο.

**Returns**

| Τύπος | Περιγραφή |
| :- | :- |
| [Feature](/psd/python-net/aspose.gis/feature) | Ένα νέο χαρακτηριστικό. |


### Method: convert(source_path, source_driver, destination_path, destination_driver)  [static] {#convert_source_path_source_driver_destination_path_destination_driver_5}


```
 convert(source_path, source_driver, destination_path, destination_driver) 
```

Μετατρέψτε ένα στρώμα σε διαφορετική μορφή.

**Parameters:**

| Παράμετρος | Τύπος | Περιγραφή |
| :- | :- | :- |
| source_path | string | Διαδρομή προς το στρώμα που θα μετατραπεί. |
| source_driver | [FileDriver](/psd/python-net/aspose.gis/filedriver) | Ο οδηγός μορφής για το πηγαίο στρώμα. |
| destination_path | string | Διαδρομή προς το στρώμα που θα δημιουργηθεί ως αποτέλεσμα της μετατροπής. |
| destination_driver | [FileDriver](/psd/python-net/aspose.gis/filedriver) | Ο οδηγός μορφής για το προοριστικό στρώμα. |

### Method: convert(source_path, source_driver, destination_path, destination_driver)  [static] {#convert_source_path_source_driver_destination_path_destination_driver_6}


```
 convert(source_path, source_driver, destination_path, destination_driver) 
```

Μετατρέψτε ένα στρώμα σε διαφορετική μορφή.

**Parameters:**

| Παράμετρος | Τύπος | Περιγραφή |
| :- | :- | :- |
| source_path | [AbstractPath](/psd/python-net/aspose.gis/abstractpath) | Διαδρομή προς το στρώμα που θα μετατραπεί. |
| source_driver | [FileDriver](/psd/python-net/aspose.gis/filedriver) | Ο οδηγός μορφής για το πηγαίο στρώμα. |
| destination_path | [AbstractPath](/psd/python-net/aspose.gis/abstractpath) | Διαδρομή προς το στρώμα που θα δημιουργηθεί ως αποτέλεσμα της μετατροπής. |
| destination_driver | [FileDriver](/psd/python-net/aspose.gis/filedriver) | Ο οδηγός μορφής για το προοριστικό στρώμα. |

### Method: convert(source_path, source_driver, destination_path, destination_driver, options)  [static] {#convert_source_path_source_driver_destination_path_destination_driver_options_7}


```
 convert(source_path, source_driver, destination_path, destination_driver, options) 
```

Μετατρέψτε ένα στρώμα σε διαφορετική μορφή.

**Parameters:**

| Παράμετρος | Τύπος | Περιγραφή |
| :- | :- | :- |
| source_path | string | Διαδρομή προς το στρώμα που θα μετατραπεί. |
| source_driver | [FileDriver](/psd/python-net/aspose.gis/filedriver) | Ο οδηγός μορφής για το πηγαίο στρώμα. |
| destination_path | string | Διαδρομή προς το στρώμα που θα δημιουργηθεί ως αποτέλεσμα της μετατροπής. |
| destination_driver | [FileDriver](/psd/python-net/aspose.gis/filedriver) | Ο οδηγός μορφής για το προοριστικό στρώμα. |
| options | [ConversionOptions](/psd/python-net/aspose.gis/conversionoptions) | Επιλογές για τη διαδικασία μετατροπής. |

### Method: convert(source_path, source_driver, destination_path, destination_driver, options)  [static] {#convert_source_path_source_driver_destination_path_destination_driver_options_8}


```
 convert(source_path, source_driver, destination_path, destination_driver, options) 
```

Μετατρέψτε ένα στρώμα σε διαφορετική μορφή.

**Parameters:**

| Παράμετρος | Τύπος | Περιγραφή |
| :- | :- | :- |
| source_path | [AbstractPath](/psd/python-net/aspose.gis/abstractpath) | Διαδρομή προς το στρώμα που θα μετατραπεί. |
| source_driver | [FileDriver](/psd/python-net/aspose.gis/filedriver) | Ο οδηγός μορφής για το πηγαίο στρώμα. |
| destination_path | [AbstractPath](/psd/python-net/aspose.gis/abstractpath) | Διαδρομή προς το στρώμα που θα δημιουργηθεί ως αποτέλεσμα της μετατροπής. |
| destination_driver | [FileDriver](/psd/python-net/aspose.gis/filedriver) | Ο οδηγός μορφής για το προοριστικό στρώμα. |
| options | [ConversionOptions](/psd/python-net/aspose.gis/conversionoptions) | Επιλογές για τη διαδικασία μετατροπής. |

### Method: copy_attributes(features_sequence) {#copy_attributes_features_sequence_9}


```
 copy_attributes(features_sequence) 
```

Αντιγράφει τα χαρακτηριστικά άλλου [VectorLayer](/psd/python-net/aspose.gis/vectorlayer/) σε αυτό.

**Parameters:**

| Παράμετρος | Τύπος | Περιγραφή |
| :- | :- | :- |
| features_sequence | [FeaturesSequence](/psd/python-net/aspose.gis/featuressequence) | Η ακολουθία χαρακτηριστικών από την οποία θα αντιγραφούν τα χαρακτηριστικά. |

### Method: copy_attributes(features_sequence, converter) {#copy_attributes_features_sequence_converter_10}


```
 copy_attributes(features_sequence, converter) 
```

Αντιγράφει τα χαρακτηριστικά άλλου [VectorLayer](/psd/python-net/aspose.gis/vectorlayer/) σε αυτό.

**Parameters:**

| Παράμετρος | Τύπος | Περιγραφή |
| :- | :- | :- |
| features_sequence | [FeaturesSequence](/psd/python-net/aspose.gis/featuressequence) | Η ακολουθία χαρακτηριστικών από την οποία θα αντιγραφούν τα χαρακτηριστικά. |
| converter | [IAttributesConverter](/psd/python-net/aspose.gis/iattributesconverter) | Μια παρουσία προσαρμοσμένου [IAttributesConverter](/psd/python-net/aspose.gis/iattributesconverter/) που θα επεξεργάζεται τα χαρακτηριστικά ένα-ένα. |

### Method: create(path, driver)  [static] {#create_path_driver_11}


```
 create(path, driver) 
```

Δημιουργεί το στρώμα και το ανοίγει για προσθήκη νέων χαρακτηριστικών.

**Parameters:**

| Παράμετρος | Τύπος | Περιγραφή |
| :- | :- | :- |
| path | string | Διαδρομή προς το αρχείο. |
| driver | [FileDriver](/psd/python-net/aspose.gis/filedriver) | Οδηγός προς χρήση. |

**Returns**

| Τύπος | Περιγραφή |
| :- | :- |
| [VectorLayer](/psd/python-net/aspose.gis/vectorlayer) | Ένα στρώμα μόνο για εγγραφή. |


### Method: create(path, driver)  [static] {#create_path_driver_12}


```
 create(path, driver) 
```

Δημιουργεί το στρώμα και το ανοίγει για προσθήκη νέων χαρακτηριστικών.

**Parameters:**

| Παράμετρος | Τύπος | Περιγραφή |
| :- | :- | :- |
| path | [AbstractPath](/psd/python-net/aspose.gis/abstractpath) | Διαδρομή προς το αρχείο. |
| driver | [FileDriver](/psd/python-net/aspose.gis/filedriver) | Οδηγός προς χρήση. |

**Returns**

| Τύπος | Περιγραφή |
| :- | :- |
| [VectorLayer](/psd/python-net/aspose.gis/vectorlayer) | Ένα στρώμα μόνο για εγγραφή. |


### Method: create(path, driver, options)  [static] {#create_path_driver_options_13}


```
 create(path, driver, options) 
```

Δημιουργεί το στρώμα και το ανοίγει για προσθήκη νέων χαρακτηριστικών.

**Parameters:**

| Παράμετρος | Τύπος | Περιγραφή |
| :- | :- | :- |
| path | string | Διαδρομή προς το αρχείο. |
| driver | [FileDriver](/psd/python-net/aspose.gis/filedriver) | Οδηγός προς χρήση. |
| options | [DriverOptions](/psd/python-net/aspose.gis/driveroptions) | Επιλογές ειδικές για τον οδηγό. |

**Returns**

| Τύπος | Περιγραφή |
| :- | :- |
| [VectorLayer](/psd/python-net/aspose.gis/vectorlayer) | Ένα στρώμα μόνο για εγγραφή. |


### Method: create(path, driver, options)  [static] {#create_path_driver_options_14}


```
 create(path, driver, options) 
```

Δημιουργεί το στρώμα και το ανοίγει για προσθήκη νέων χαρακτηριστικών.

**Parameters:**

| Παράμετρος | Τύπος | Περιγραφή |
| :- | :- | :- |
| path | [AbstractPath](/psd/python-net/aspose.gis/abstractpath) | Διαδρομή προς το αρχείο. |
| driver | [FileDriver](/psd/python-net/aspose.gis/filedriver) | Οδηγός προς χρήση. |
| options | [DriverOptions](/psd/python-net/aspose.gis/driveroptions) | Επιλογές ειδικές για τον οδηγό. |

**Returns**

| Τύπος | Περιγραφή |
| :- | :- |
| [VectorLayer](/psd/python-net/aspose.gis/vectorlayer) | Ένα στρώμα μόνο για εγγραφή. |


### Method: create(path, driver, options, spatial_reference_system)  [static] {#create_path_driver_options_spatial_reference_system_15}


```
 create(path, driver, options, spatial_reference_system) 
```

Δημιουργεί το στρώμα και το ανοίγει για προσθήκη.

**Parameters:**

| Παράμετρος | Τύπος | Περιγραφή |
| :- | :- | :- |
| path | string | Διαδρομή προς το αρχείο. |
| driver | [FileDriver](/psd/python-net/aspose.gis/filedriver) | Οδηγός προς χρήση. |
| options | [DriverOptions](/psd/python-net/aspose.gis/driveroptions) | Επιλογές ειδικές για τον οδηγό. |
| spatial_reference_system | [SpatialReferenceSystem](/psd/python-net/aspose.gis.spatialreferencing/spatialreferencesystem/) | Σύστημα αναφοράς χώρου. |

**Returns**

| Τύπος | Περιγραφή |
| :- | :- |
| [VectorLayer](/psd/python-net/aspose.gis/vectorlayer) | Μία παρουσία του [VectorLayer](/psd/python-net/aspose.gis/vectorlayer/). |


### Method: create(path, driver, options, spatial_reference_system)  [static] {#create_path_driver_options_spatial_reference_system_16}


```
 create(path, driver, options, spatial_reference_system) 
```

Δημιουργεί το στρώμα και το ανοίγει για προσθήκη.

**Parameters:**

| Παράμετρος | Τύπος | Περιγραφή |
| :- | :- | :- |
| path | [AbstractPath](/psd/python-net/aspose.gis/abstractpath) | Διαδρομή προς το αρχείο. |
| driver | [FileDriver](/psd/python-net/aspose.gis/filedriver) | Οδηγός προς χρήση. |
| options | [DriverOptions](/psd/python-net/aspose.gis/driveroptions) | Επιλογές ειδικές για τον οδηγό. |
| spatial_reference_system | [SpatialReferenceSystem](/psd/python-net/aspose.gis.spatialreferencing/spatialreferencesystem/) | Σύστημα αναφοράς χώρου. |

**Returns**

| Τύπος | Περιγραφή |
| :- | :- |
| [VectorLayer](/psd/python-net/aspose.gis/vectorlayer) | Μία παρουσία του [VectorLayer](/psd/python-net/aspose.gis/vectorlayer/). |


### Method: create(path, driver, spatial_reference_system)  [static] {#create_path_driver_spatial_reference_system_17}


```
 create(path, driver, spatial_reference_system) 
```

Δημιουργεί το στρώμα και το ανοίγει για προσθήκη.

**Parameters:**

| Παράμετρος | Τύπος | Περιγραφή |
| :- | :- | :- |
| path | string | Διαδρομή προς το αρχείο. |
| driver | [FileDriver](/psd/python-net/aspose.gis/filedriver) | Οδηγός προς χρήση. |
| spatial_reference_system | [SpatialReferenceSystem](/psd/python-net/aspose.gis.spatialreferencing/spatialreferencesystem/) | Σύστημα αναφοράς χώρου. |

**Returns**

| Τύπος | Περιγραφή |
| :- | :- |
| [VectorLayer](/psd/python-net/aspose.gis/vectorlayer) | Μία παρουσία του [VectorLayer](/psd/python-net/aspose.gis/vectorlayer/). |


### Method: create(path, driver, spatial_reference_system)  [static] {#create_path_driver_spatial_reference_system_18}


```
 create(path, driver, spatial_reference_system) 
```

Δημιουργεί το στρώμα και το ανοίγει για προσθήκη.

**Parameters:**

| Παράμετρος | Τύπος | Περιγραφή |
| :- | :- | :- |
| path | [AbstractPath](/psd/python-net/aspose.gis/abstractpath) | Διαδρομή προς το αρχείο. |
| driver | [FileDriver](/psd/python-net/aspose.gis/filedriver) | Οδηγός προς χρήση. |
| spatial_reference_system | [SpatialReferenceSystem](/psd/python-net/aspose.gis.spatialreferencing/spatialreferencesystem/) | Σύστημα αναφοράς χώρου. |

**Returns**

| Τύπος | Περιγραφή |
| :- | :- |
| [VectorLayer](/psd/python-net/aspose.gis/vectorlayer) | Μία παρουσία του [VectorLayer](/psd/python-net/aspose.gis/vectorlayer/). |


### Method: get_extent() {#get_extent__19}


```
 get_extent() 
```

Λαμβάνει το χωρικό εύρος αυτού του στρώματος.

**Returns**

| Τύπος | Περιγραφή |
| :- | :- |
| [Extent](/psd/python-net/aspose.gis/extent) | Ένα χωρικό εύρος αυτού του στρώματος. |


### Method: intersection_by_geometry(layer) {#intersection_by_geometry_layer_20}


```
 intersection_by_geometry(layer) 
```

Διασταυρώνει ένα στρώμα με το τρέχον στρώμα βάσει γεωμετρίας.

**Parameters:**

| Παράμετρος | Τύπος | Περιγραφή |
| :- | :- | :- |
| layer | [VectorLayer](/psd/python-net/aspose.gis/vectorlayer) | Ένα στρώμα για τομή. |

**Returns**

| Τύπος | Περιγραφή |
| :- | :- |
| [VectorLayer](/psd/python-net/aspose.gis/vectorlayer) | Ένα νέο στρώμα ως αποτέλεσμα της τομής δύο στρωμάτων. |


### Method: join(layer, options) {#join_layer_options_21}


```
 join(layer, options) 
```

Συνδέει ένα στρώμα με το τρέχον στρώμα.

**Parameters:**

| Παράμετρος | Τύπος | Περιγραφή |
| :- | :- | :- |
| layer | [VectorLayer](/psd/python-net/aspose.gis/vectorlayer) | Ένα στρώμα για ένωση. |
| options | [JoinOptions](/psd/python-net/aspose.gis.relationship.joins/joinoptions/) | Παράμετροι ένωσης. |

**Returns**

| Τύπος | Περιγραφή |
| :- | :- |
| [VectorLayer](/psd/python-net/aspose.gis/vectorlayer) | Ένα νέο στρώμα ως αποτέλεσμα της ένωσης δύο στρωμάτων. |


### Method: join_by_geometry(layer, options) {#join_by_geometry_layer_options_22}


```
 join_by_geometry(layer, options) 
```

Συνδέει ένα στρώμα με το τρέχον στρώμα βάσει γεωμετρίας.

**Parameters:**

| Παράμετρος | Τύπος | Περιγραφή |
| :- | :- | :- |
| layer | [VectorLayer](/psd/python-net/aspose.gis/vectorlayer) | Ένα στρώμα για ένωση. |
| options | [JoinByGeometryOptions](/psd/python-net/aspose.gis.relationship.joins/joinbygeometryoptions/) | Παράμετροι ένωσης. |

**Returns**

| Τύπος | Περιγραφή |
| :- | :- |
| [VectorLayer](/psd/python-net/aspose.gis/vectorlayer) | Ένα νέο στρώμα ως αποτέλεσμα της ένωσης δύο στρωμάτων. |


### Method: nearest_to(point) {#nearest_to_point_23}


```
 nearest_to(point) 
```

Λαμβάνει το πλησιέστερο χαρακτηριστικό προς το δοσμένο σημείο.

**Parameters:**

| Παράμετρος | Τύπος | Περιγραφή |
| :- | :- | :- |
| point | [IPoint](/psd/python-net/aspose.gis.geometries/ipoint/) | Το σημείο. |

**Returns**

| Τύπος | Περιγραφή |
| :- | :- |
| [Feature](/psd/python-net/aspose.gis/feature) | Το πλησιέστερο χαρακτηριστικό στο δοσμένο σημείο. |


### Method: nearest_to(x, y) {#nearest_to_x_y_24}


```
 nearest_to(x, y) 
```

Λαμβάνει το πλησιέστερο χαρακτηριστικό προς τη δοσμένη συντεταγμένη.

**Parameters:**

| Παράμετρος | Τύπος | Περιγραφή |
| :- | :- | :- |
| x | double | X της συντεταγμένης. |
| y | double | Y της συντεταγμένης. |

**Returns**

| Τύπος | Περιγραφή |
| :- | :- |
| [Feature](/psd/python-net/aspose.gis/feature) | Το πλησιέστερο χαρακτηριστικό στη δοσμένη συντεταγμένη. |


### Method: open(path, driver)  [static] {#open_path_driver_25}


```
 open(path, driver) 
```

Ανοίξτε το στρώμα για ανάγνωση.

**Parameters:**

| Παράμετρος | Τύπος | Περιγραφή |
| :- | :- | :- |
| path | string | Διαδρομή προς το αρχείο. |
| driver | [FileDriver](/psd/python-net/aspose.gis/filedriver) | Οδηγός προς χρήση. |

**Returns**

| Τύπος | Περιγραφή |
| :- | :- |
| [VectorLayer](/psd/python-net/aspose.gis/vectorlayer) | Ένα στρώμα μόνο για ανάγνωση. |


### Method: open(path, driver)  [static] {#open_path_driver_26}


```
 open(path, driver) 
```

Ανοίξτε το στρώμα για ανάγνωση.

**Parameters:**

| Παράμετρος | Τύπος | Περιγραφή |
| :- | :- | :- |
| path | [AbstractPath](/psd/python-net/aspose.gis/abstractpath) | Διαδρομή προς το αρχείο. |
| driver | [FileDriver](/psd/python-net/aspose.gis/filedriver) | Οδηγός προς χρήση. |

**Returns**

| Τύπος | Περιγραφή |
| :- | :- |
| [VectorLayer](/psd/python-net/aspose.gis/vectorlayer) | Ένα στρώμα μόνο για ανάγνωση. |


### Method: open(path, driver, options)  [static] {#open_path_driver_options_27}


```
 open(path, driver, options) 
```

Ανοίξτε το στρώμα για ανάγνωση.

**Parameters:**

| Παράμετρος | Τύπος | Περιγραφή |
| :- | :- | :- |
| path | string | Διαδρομή προς το αρχείο. |
| driver | [FileDriver](/psd/python-net/aspose.gis/filedriver) | Οδηγός προς χρήση. |
| options | [DriverOptions](/psd/python-net/aspose.gis/driveroptions) | Επιλογές ειδικές για τον οδηγό. |

**Returns**

| Τύπος | Περιγραφή |
| :- | :- |
| [VectorLayer](/psd/python-net/aspose.gis/vectorlayer) | Ένα στρώμα μόνο για ανάγνωση. |


### Method: open(path, driver, options)  [static] {#open_path_driver_options_28}


```
 open(path, driver, options) 
```

Ανοίξτε το στρώμα για ανάγνωση.

**Parameters:**

| Παράμετρος | Τύπος | Περιγραφή |
| :- | :- | :- |
| path | [AbstractPath](/psd/python-net/aspose.gis/abstractpath) | Διαδρομή προς το αρχείο. |
| driver | [FileDriver](/psd/python-net/aspose.gis/filedriver) | Οδηγός προς χρήση. |
| options | [DriverOptions](/psd/python-net/aspose.gis/driveroptions) | Επιλογές ειδικές για τον οδηγό. |

**Returns**

| Τύπος | Περιγραφή |
| :- | :- |
| [VectorLayer](/psd/python-net/aspose.gis/vectorlayer) | Ένα στρώμα μόνο για ανάγνωση. |


### Method: remove_at(index) {#remove_at_index_29}


```
 remove_at(index) 
```

Αφαιρέστε το [Feature](/psd/python-net/aspose.gis/feature/) στον καθορισμένο δείκτη.

**Parameters:**

| Παράμετρος | Τύπος | Περιγραφή |
| :- | :- | :- |
| index | int | Ο δείκτης του χαρακτηριστικού. |

### Method: replace_at(index, feature) {#replace_at_index_feature_30}


```
 replace_at(index, feature) 
```

Αντικαταστήστε το [Feature](/psd/python-net/aspose.gis/feature/) στον καθορισμένο δείκτη.

**Parameters:**

| Παράμετρος | Τύπος | Περιγραφή |
| :- | :- | :- |
| index | int | Ο δείκτης του χαρακτηριστικού. |
| feature | [Feature](/psd/python-net/aspose.gis/feature) | Το χαρακτηριστικό για ορισμό. |

### Method: save_to(destination_path, destination_driver) {#save_to_destination_path_destination_driver_31}


```
 save_to(destination_path, destination_driver) 
```

Αποθηκεύει τη σειρά χαρακτηριστικών στο στρώμα.

**Parameters:**

| Παράμετρος | Τύπος | Περιγραφή |
| :- | :- | :- |
| destination_path | string | Διαδρομή προς το στρώμα εξόδου. |
| destination_driver | [FileDriver](/psd/python-net/aspose.gis/filedriver) | Ο οδηγός μορφής για το στρώμα εξόδου. |

### Method: save_to(destination_path, destination_driver) {#save_to_destination_path_destination_driver_32}


```
 save_to(destination_path, destination_driver) 
```

Αποθηκεύει τη σειρά χαρακτηριστικών στο στρώμα.

**Parameters:**

| Παράμετρος | Τύπος | Περιγραφή |
| :- | :- | :- |
| destination_path | [AbstractPath](/psd/python-net/aspose.gis/abstractpath) | Διαδρομή προς το στρώμα εξόδου. |
| destination_driver | [FileDriver](/psd/python-net/aspose.gis/filedriver) | Ο οδηγός μορφής για το στρώμα εξόδου. |

### Method: save_to(destination_path, destination_driver, options) {#save_to_destination_path_destination_driver_options_33}


```
 save_to(destination_path, destination_driver, options) 
```

Αποθηκεύει τη σειρά χαρακτηριστικών στο στρώμα.

**Parameters:**

| Παράμετρος | Τύπος | Περιγραφή |
| :- | :- | :- |
| destination_path | string | Διαδρομή προς το στρώμα εξόδου. |
| destination_driver | [FileDriver](/psd/python-net/aspose.gis/filedriver) | Ο οδηγός μορφής για το στρώμα εξόδου. |
| options | [SavingOptions](/psd/python-net/aspose.gis/savingoptions) | Επιλογές για τη διαδικασία αποθήκευσης. |

### Method: save_to(destination_path, destination_driver, options) {#save_to_destination_path_destination_driver_options_34}


```
 save_to(destination_path, destination_driver, options) 
```

Αποθηκεύει τη σειρά χαρακτηριστικών στο στρώμα.

**Parameters:**

| Παράμετρος | Τύπος | Περιγραφή |
| :- | :- | :- |
| destination_path | [AbstractPath](/psd/python-net/aspose.gis/abstractpath) | Διαδρομή προς το στρώμα εξόδου. |
| destination_driver | [FileDriver](/psd/python-net/aspose.gis/filedriver) | Ο οδηγός μορφής για το στρώμα εξόδου. |
| options | [SavingOptions](/psd/python-net/aspose.gis/savingoptions) | Επιλογές για τη διαδικασία αποθήκευσης. |

### Method: split_to() {#split_to__35}


```
 split_to() 
```

Διαχωρίζει τα χαρακτηριστικά ανά τύπο γεωμετρίας.

**Returns**

| Τύπος | Περιγραφή |
| :- | :- |
| [VectorLayer[]](/psd/python-net/aspose.gis/vectorlayer) | Στρώματα με τον ίδιο τύπο γεωμετρίας. |


### Method: use_attributes_index(index_path, attribute_name, force_rebuild) {#use_attributes_index_index_path_attribute_name_force_rebuild_36}


```
 use_attributes_index(index_path, attribute_name, force_rebuild) 
```

Φορτώνει το ευρετήριο χαρακτηριστικών για να επιταχύνει το φιλτράρισμα κατά τιμή χαρακτηριστικών σε μεθόδους φιλτραρίσματος όπως Aspose.Gis.FeaturesSequence.WhereGreater``1(string,``0).<br/>            Εάν το ευρετήριο δεν υπάρχει, το δημιουργεί πρώτα. Χρησιμοποιήστε <paramref name=\"forceRebuild\" /> για να εξαναγκάσετε την επαναδημιουργία του ευρετηρίου.

**Parameters:**

| Παράμετρος | Τύπος | Περιγραφή |
| :- | :- | :- |
| index_path | string | Διαδρομή προς το αρχείο δείκτη. |
| attribute_name | string | Όνομα του χαρακτηριστικού για δημιουργία δείκτη. |
| force_rebuild | bool | Εάν θα δημιουργηθεί ξανά ο δείκτης ακόμη και αν υπάρχει ήδη. |

### Method: use_attributes_index(index_path, attribute_name, force_rebuild) {#use_attributes_index_index_path_attribute_name_force_rebuild_37}


```
 use_attributes_index(index_path, attribute_name, force_rebuild) 
```

Φορτώνει το ευρετήριο χαρακτηριστικών για να επιταχύνει το φιλτράρισμα κατά τιμή χαρακτηριστικών σε μεθόδους φιλτραρίσματος όπως Aspose.Gis.FeaturesSequence.WhereGreater``1(string,``0).<br/>            Εάν το ευρετήριο δεν υπάρχει, το δημιουργεί πρώτα. Χρησιμοποιήστε <paramref name=\"forceRebuild\" /> για να εξαναγκάσετε την επαναδημιουργία του ευρετηρίου.

**Parameters:**

| Παράμετρος | Τύπος | Περιγραφή |
| :- | :- | :- |
| index_path | [AbstractPath](/psd/python-net/aspose.gis/abstractpath) | Διαδρομή προς το αρχείο δείκτη. |
| attribute_name | string | Όνομα του χαρακτηριστικού για δημιουργία δείκτη. |
| force_rebuild | bool | Εάν θα δημιουργηθεί ξανά ο δείκτης ακόμη και αν υπάρχει ήδη. |

### Method: use_spatial_index(index_path, force_rebuild) {#use_spatial_index_index_path_force_rebuild_38}


```
 use_spatial_index(index_path, force_rebuild) 
```

Φορτώνει το χωρικό ευρετήριο για να επιταχύνει το φιλτράρισμα κατά τιμή χαρακτηριστικών σε μεθόδους φιλτραρίσματος όπως Aspose.Gis.FeaturesSequence.WhereIntersects(Aspose.Gis.Geometries.IGeometry)<br/>            και Aspose.Gis.VectorLayer.NearestTo(float,float).<br/>            Εάν το ευρετήριο δεν υπάρχει, το δημιουργεί πρώτα. Χρησιμοποιήστε <paramref name=\"forceRebuild\" /> για να εξαναγκάσετε την επαναδημιουργία του ευρετηρίου.

**Parameters:**

| Παράμετρος | Τύπος | Περιγραφή |
| :- | :- | :- |
| index_path | string | Διαδρομή προς το αρχείο δείκτη. |
| force_rebuild | bool | Εάν θα δημιουργηθεί ξανά ο δείκτης ακόμη και αν υπάρχει ήδη. |

### Method: use_spatial_index(index_path, force_rebuild) {#use_spatial_index_index_path_force_rebuild_39}


```
 use_spatial_index(index_path, force_rebuild) 
```

Φορτώνει το χωρικό ευρετήριο για να επιταχύνει το φιλτράρισμα κατά τιμή χαρακτηριστικών σε μεθόδους φιλτραρίσματος όπως Aspose.Gis.FeaturesSequence.WhereIntersects(Aspose.Gis.Geometries.IGeometry)<br/>            και Aspose.Gis.VectorLayer.NearestTo(float,float).<br/>            Εάν το ευρετήριο δεν υπάρχει, το δημιουργεί πρώτα. Χρησιμοποιήστε <paramref name=\"forceRebuild\" /> για να εξαναγκάσετε την επαναδημιουργία του ευρετηρίου.

**Parameters:**

| Παράμετρος | Τύπος | Περιγραφή |
| :- | :- | :- |
| index_path | [AbstractPath](/psd/python-net/aspose.gis/abstractpath) | Διαδρομή προς το αρχείο δείκτη. |
| force_rebuild | bool | Εάν θα δημιουργηθεί ξανά ο δείκτης ακόμη και αν υπάρχει ήδη. |

### Method: where_equal(attribute_name, value) {#where_equal_attribute_name_value_40}


```
 where_equal(attribute_name, value) 
```

Επιλέγει χαρακτηριστικά με τιμή ιδιότητας ίση με την δοσμένη τιμή.

**Parameters:**

| Παράμετρος | Τύπος | Περιγραφή |
| :- | :- | :- |
| attribute_name | string | Χαρακτηριστικό για φιλτράρισμα. |
| value | αντικείμενο | Τιμή για σύγκριση. |

**Returns**

| Τύπος | Περιγραφή |
| :- | :- |
| [FeaturesSequence](/psd/python-net/aspose.gis/featuressequence) | Χαρακτηριστικά με τιμή χαρακτηριστικού ίση με τη δοσμένη τιμή. |


### Method: where_greater(attribute_name, value) {#where_greater_attribute_name_value_41}


```
 where_greater(attribute_name, value) 
```

Επιλέγει χαρακτηριστικά με τιμή ιδιότητας μεγαλύτερη από την δοσμένη τιμή.

**Parameters:**

| Παράμετρος | Τύπος | Περιγραφή |
| :- | :- | :- |
| attribute_name | string | Χαρακτηριστικό για φιλτράρισμα. |
| value | αντικείμενο | Τιμή για σύγκριση. |

**Returns**

| Τύπος | Περιγραφή |
| :- | :- |
| [FeaturesSequence](/psd/python-net/aspose.gis/featuressequence) | Χαρακτηριστικά με τιμή χαρακτηριστικού μεγαλύτερη από τη δοσμένη τιμή. |


### Method: where_greater_or_equal(attribute_name, value) {#where_greater_or_equal_attribute_name_value_42}


```
 where_greater_or_equal(attribute_name, value) 
```

Επιλέγει χαρακτηριστικά με τιμή ιδιότητας μεγαλύτερη ή ίση με την δοσμένη τιμή.

**Parameters:**

| Παράμετρος | Τύπος | Περιγραφή |
| :- | :- | :- |
| attribute_name | string | Χαρακτηριστικό για φιλτράρισμα. |
| value | αντικείμενο | Τιμή για σύγκριση. |

**Returns**

| Τύπος | Περιγραφή |
| :- | :- |
| [FeaturesSequence](/psd/python-net/aspose.gis/featuressequence) | Χαρακτηριστικά με τιμή χαρακτηριστικού μεγαλύτερη ή ίση με τη δοσμένη τιμή. |


### Method: where_intersects(extent) {#where_intersects_extent_43}


```
 where_intersects(extent) 
```

Φιλτράρει χαρακτηριστικά βάσει του εύρους.

**Parameters:**

| Παράμετρος | Τύπος | Περιγραφή |
| :- | :- | :- |
| extent | [Extent](/psd/python-net/aspose.gis/extent) | Φίλτρο έκτασης. |

**Returns**

| Τύπος | Περιγραφή |
| :- | :- |
| [FeaturesSequence](/psd/python-net/aspose.gis/featuressequence) | Χαρακτηριστικά που τέμνουν τη δοσμένη γεωμετρία. |


### Method: where_intersects(geometry) {#where_intersects_geometry_44}


```
 where_intersects(geometry) 
```

Φιλτράρει χαρακτηριστικά βάσει της δοσμένης γεωμετρίας.

**Parameters:**

| Παράμετρος | Τύπος | Περιγραφή |
| :- | :- | :- |
| geometry | [IGeometry](/psd/python-net/aspose.gis.geometries/igeometry/) | Φίλτρο γεωμετρίας. |

**Returns**

| Τύπος | Περιγραφή |
| :- | :- |
| [FeaturesSequence](/psd/python-net/aspose.gis/featuressequence) | Χαρακτηριστικά που τέμνουν τη δοσμένη γεωμετρία. |


### Method: where_intersects(sequence) {#where_intersects_sequence_45}


```
 where_intersects(sequence) 
```

Φιλτράρει χαρακτηριστικά βάσει της ένωσης όλων των γεωμετριών σε άλλη σειρά χαρακτηριστικών.

**Parameters:**

| Παράμετρος | Τύπος | Περιγραφή |
| :- | :- | :- |
| sequence | [FeaturesSequence](/psd/python-net/aspose.gis/featuressequence) | Ακολουθία άλλων χαρακτηριστικών. |

**Returns**

| Τύπος | Περιγραφή |
| :- | :- |
| [FeaturesSequence](/psd/python-net/aspose.gis/featuressequence) | Χαρακτηριστικά που τέμνουν την ένωση όλων των γεωμετριών στην ακολουθία άλλων χαρακτηριστικών. |


### Method: where_not_equal(attribute_name, value) {#where_not_equal_attribute_name_value_46}


```
 where_not_equal(attribute_name, value) 
```

Επιλέγει χαρακτηριστικά με τιμή ιδιότητας διαφορετική από την δοσμένη τιμή.

**Parameters:**

| Παράμετρος | Τύπος | Περιγραφή |
| :- | :- | :- |
| attribute_name | string | Χαρακτηριστικό για φιλτράρισμα. |
| value | αντικείμενο | Τιμή για σύγκριση. |

**Returns**

| Τύπος | Περιγραφή |
| :- | :- |
| [FeaturesSequence](/psd/python-net/aspose.gis/featuressequence) | Χαρακτηριστικά με τιμή χαρακτηριστικού διαφορετική από τη δοσμένη τιμή. |


### Method: where_not_null(attribute_name) {#where_not_null_attribute_name_47}


```
 where_not_null(attribute_name) 
```

Επιλέγει χαρακτηριστικά με ιδιότητα διαφορετική από το null.

**Parameters:**

| Παράμετρος | Τύπος | Περιγραφή |
| :- | :- | :- |
| attribute_name | string | Χαρακτηριστικό για φιλτράρισμα. |

**Returns**

| Τύπος | Περιγραφή |
| :- | :- |
| [FeaturesSequence](/psd/python-net/aspose.gis/featuressequence) | Χαρακτηριστικά με τιμή ιδιότητας διαφορετική από null. |


### Method: where_null(attribute_name) {#where_null_attribute_name_48}


```
 where_null(attribute_name) 
```

Επιλέγει χαρακτηριστικά με ιδιότητα ίση με το null.

**Parameters:**

| Παράμετρος | Τύπος | Περιγραφή |
| :- | :- | :- |
| attribute_name | string | Χαρακτηριστικό για φιλτράρισμα. |

**Returns**

| Τύπος | Περιγραφή |
| :- | :- |
| [FeaturesSequence](/psd/python-net/aspose.gis/featuressequence) | Χαρακτηριστικά με τιμή ιδιότητας ίση με null. |


### Method: where_set(attribute_name) {#where_set_attribute_name_49}


```
 where_set(attribute_name) 
```

Επιλέγει χαρακτηριστικά με το χαρακτηριστικό ορισμένο.

**Parameters:**

| Παράμετρος | Τύπος | Περιγραφή |
| :- | :- | :- |
| attribute_name | string | Χαρακτηριστικό για φιλτράρισμα. |

**Returns**

| Τύπος | Περιγραφή |
| :- | :- |
| [FeaturesSequence](/psd/python-net/aspose.gis/featuressequence) | Χαρακτηριστικά με ορισμένη τιμή ιδιότητας. |


### Method: where_smaller(attribute_name, value) {#where_smaller_attribute_name_value_50}


```
 where_smaller(attribute_name, value) 
```

Επιλέγει χαρακτηριστικά με τιμή χαρακτηριστικού μικρότερη από την παρεχόμενη τιμή.

**Parameters:**

| Παράμετρος | Τύπος | Περιγραφή |
| :- | :- | :- |
| attribute_name | string | Χαρακτηριστικό για φιλτράρισμα. |
| value | αντικείμενο | Τιμή για σύγκριση. |

**Returns**

| Τύπος | Περιγραφή |
| :- | :- |
| [FeaturesSequence](/psd/python-net/aspose.gis/featuressequence) | Χαρακτηριστικά με τιμή ιδιότητας μικρότερη από την παρεχόμενη τιμή. |


### Method: where_smaller_or_equal(attribute_name, value) {#where_smaller_or_equal_attribute_name_value_51}


```
 where_smaller_or_equal(attribute_name, value) 
```

Επιλέγει χαρακτηριστικά με τιμή χαρακτηριστικού μικρότερη ή ίση με την παρεχόμενη τιμή.

**Parameters:**

| Παράμετρος | Τύπος | Περιγραφή |
| :- | :- | :- |
| attribute_name | string | Χαρακτηριστικό για φιλτράρισμα. |
| value | αντικείμενο | Τιμή για σύγκριση. |

**Returns**

| Τύπος | Περιγραφή |
| :- | :- |
| [FeaturesSequence](/psd/python-net/aspose.gis/featuressequence) | Χαρακτηριστικά με τιμή ιδιότητας μικρότερη ή ίση με την παρεχόμενη τιμή. |


### Method: where_unset(attribute_name) {#where_unset_attribute_name_52}


```
 where_unset(attribute_name) 
```

Επιλέγει χαρακτηριστικά όπου το καθορισμένο χαρακτηριστικό δεν είναι ορισμένο.

**Parameters:**

| Παράμετρος | Τύπος | Περιγραφή |
| :- | :- | :- |
| attribute_name | string | Χαρακτηριστικό για φιλτράρισμα. |

**Returns**

| Τύπος | Περιγραφή |
| :- | :- |
| [FeaturesSequence](/psd/python-net/aspose.gis/featuressequence) | Χαρακτηριστικά με μη ορισμένη τιμή ιδιότητας. |


