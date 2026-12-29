---
title: "Dataset.CreateLayer"
second_title: "Aspose.GIS για .NET Αναφορά API"
description: "Dataset method. Δημιουργεί ένα νέο διανυσματικό στρώμα και το ανοίγει για προσθήκη"
type: docs
weight: 70
url: /el/net/aspose.gis/dataset/createlayer/
---
## CreateLayer() {#createlayer}

Δημιουργεί ένα νέο διανυσματικό στρώμα και το ανοίγει για προσθήκη.

```csharp
public virtual VectorLayer CreateLayer()
```

### Τιμή επιστροφής

Ένα [`VectorLayer`](../../vectorlayer/) ανοιχτό για εγγραφή.

### Δείτε επίσης

* class [VectorLayer](../../vectorlayer/)
* class [Dataset](../)
* namespace [Aspose.Gis](../../dataset/)
* assembly [Aspose.GIS](../../../)

---

## CreateLayer(SpatialReferenceSystem) {#createlayer_2}

Δημιουργεί ένα νέο διανυσματικό στρώμα και το ανοίγει για προσθήκη.

```csharp
public virtual VectorLayer CreateLayer(SpatialReferenceSystem spatialReferenceSystem)
```

| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| spatialReferenceSystem | SpatialReferenceSystem | Σύστημα αναφοράς χώρου του νέου στρώματος. |

### Τιμή επιστροφής

Ένα [`VectorLayer`](../../vectorlayer/) ανοιχτό για εγγραφή.

### Δείτε επίσης

* class [VectorLayer](../../vectorlayer/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [Dataset](../)
* namespace [Aspose.Gis](../../dataset/)
* assembly [Aspose.GIS](../../../)

---

## CreateLayer(DriverOptions, SpatialReferenceSystem) {#createlayer_1}

Δημιουργεί ένα νέο διανυσματικό στρώμα και το ανοίγει για προσθήκη.

```csharp
public virtual VectorLayer CreateLayer(DriverOptions options, 
    SpatialReferenceSystem spatialReferenceSystem = null)
```

| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| επιλογές | DriverOptions | Επιλογές ανοίγματος. |
| spatialReferenceSystem | SpatialReferenceSystem | Σύστημα αναφοράς χώρου του νέου στρώματος. |

### Τιμή επιστροφής

Ένα [`VectorLayer`](../../vectorlayer/) ανοιχτό για εγγραφή.

### Εξαιρέσεις

| εξαίρεση | συνθήκη |
| --- | --- |
| NotSupportedException | Η δημιουργία στρώματος δεν υποστηρίζεται για αυτό το σύνολο δεδομένων. |
| IOException | Παρουσιάστηκε σφάλμα I/O. |
| [GisException](../../gisexception/) | Σφάλμα κατά τη δημιουργία του στρώματος. |

### Δείτε επίσης

* class [VectorLayer](../../vectorlayer/)
* class [DriverOptions](../../driveroptions/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [Dataset](../)
* namespace [Aspose.Gis](../../dataset/)
* assembly [Aspose.GIS](../../../)

---

## CreateLayer(string, SpatialReferenceSystem) {#createlayer_4}

Δημιουργεί ένα νέο διανυσματικό στρώμα με το καθορισμένο όνομα και το ανοίγει για προσθήκη.

```csharp
public virtual VectorLayer CreateLayer(string name, 
    SpatialReferenceSystem spatialReferenceSystem = null)
```

| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| όνομα | String | Όνομα του στρώματος. |
| spatialReferenceSystem | SpatialReferenceSystem | Σύστημα αναφοράς χώρου του νέου στρώματος. |

### Τιμή επιστροφής

Ένα [`VectorLayer`](../../vectorlayer/) ανοιχτό για εγγραφή.

### Εξαιρέσεις

| εξαίρεση | συνθήκη |
| --- | --- |
| NotSupportedException | Η δημιουργία στρώματος δεν υποστηρίζεται για αυτό το σύνολο δεδομένων. |
| IOException | Παρουσιάστηκε σφάλμα I/O. |
| [GisException](../../gisexception/) | Σφάλμα κατά τη δημιουργία του στρώματος. |

### Δείτε επίσης

* class [VectorLayer](../../vectorlayer/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [Dataset](../)
* namespace [Aspose.Gis](../../dataset/)
* assembly [Aspose.GIS](../../../)

---

## CreateLayer(string, DriverOptions, SpatialReferenceSystem) {#createlayer_3}

Δημιουργεί ένα νέο διανυσματικό στρώμα με το καθορισμένο όνομα και το ανοίγει για προσθήκη.

```csharp
public virtual VectorLayer CreateLayer(string name, DriverOptions options, 
    SpatialReferenceSystem spatialReferenceSystem = null)
```

| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| όνομα | String | Όνομα του στρώματος. |
| επιλογές | DriverOptions | Επιλογές ανοίγματος. |
| spatialReferenceSystem | SpatialReferenceSystem | Σύστημα αναφοράς χώρου του νέου στρώματος. |

### Τιμή επιστροφής

Ένα [`VectorLayer`](../../vectorlayer/) ανοιχτό για εγγραφή.

### Εξαιρέσεις

| εξαίρεση | συνθήκη |
| --- | --- |
| NotSupportedException | Η δημιουργία στρώματος δεν υποστηρίζεται για αυτό το σύνολο δεδομένων. |
| IOException | Παρουσιάστηκε σφάλμα I/O. |
| [GisException](../../gisexception/) | Σφάλμα κατά τη δημιουργία του στρώματος. |

### Δείτε επίσης

* class [VectorLayer](../../vectorlayer/)
* class [DriverOptions](../../driveroptions/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [Dataset](../)
* namespace [Aspose.Gis](../../dataset/)
* assembly [Aspose.GIS](../../../)


