---
title: "Κλάση Dataset"
second_title: "Aspose.GIS για .NET Αναφορά API"
description: "Κλάση Aspose.Gis.Dataset. Ένα σύνολο δεδομένων είναι η συλλογή των στιγμιοτύπων VectorLayer"
type: docs
weight: 1430
url: /el/net/aspose.gis/dataset/
---
## Dataset class

Ένα σύνολο δεδομένων είναι η συλλογή των στιγμιοτύπων [`VectorLayer`](../vectorlayer/).

```csharp
public abstract class Dataset : IDisposable
```

## Ιδιότητες

| Όνομα | Περιγραφή |
| --- | --- |
| virtual [CanCreateLayers](../../aspose.gis/dataset/cancreatelayers/) { get; } | Λαμβάνει μια τιμή που υποδεικνύει εάν αυτό το σύνολο δεδομένων μπορεί να δημιουργήσει διανυσματικά στρώματα. |
| virtual [CanRemoveLayers](../../aspose.gis/dataset/canremovelayers/) { get; } | Λαμβάνει μια τιμή που υποδεικνύει εάν αυτό το σύνολο δεδομένων μπορεί να αφαιρέσει διανυσματικά στρώματα. |
| abstract [Driver](../../aspose.gis/dataset/driver/) { get; } | Λαμβάνει το [`Driver`](./driver/) που δημιούργησε αυτό το σύνολο δεδομένων. |
| abstract [LayersCount](../../aspose.gis/dataset/layerscount/) { get; } | Λαμβάνει τον αριθμό των στρωμάτων σε αυτό το σύνολο δεδομένων. |

## Μέθοδοι

| Όνομα | Περιγραφή |
| --- | --- |
| static [Create](../../aspose.gis/dataset/create/#create)(AbstractPath, FileDriver) | Δημιουργεί ένα σύνολο δεδομένων. |
| static [Create](../../aspose.gis/dataset/create/#create_2)(string, FileDriver) | Δημιουργεί ένα σύνολο δεδομένων. |
| static [Create](../../aspose.gis/dataset/create/#create_1)(AbstractPath, FileDriver, DriverOptions) | Δημιουργεί ένα σύνολο δεδομένων. |
| static [Create](../../aspose.gis/dataset/create/#create_3)(string, FileDriver, DriverOptions) | Δημιουργεί ένα σύνολο δεδομένων. |
| static [Open](../../aspose.gis/dataset/open/#open)(AbstractPath, FileDriver) | Ανοίγει το σύνολο δεδομένων. |
| static [Open](../../aspose.gis/dataset/open/#open_2)(IDbConnection, DatabaseDriver) | Ανοίγει το σύνολο δεδομένων. |
| static [Open](../../aspose.gis/dataset/open/#open_3)(string, FileDriver) | Ανοίγει το σύνολο δεδομένων. |
| static [Open](../../aspose.gis/dataset/open/#open_1)(AbstractPath, FileDriver, DriverOptions) | Ανοίγει το σύνολο δεδομένων. |
| static [Open](../../aspose.gis/dataset/open/#open_4)(string, FileDriver, DriverOptions) | Ανοίγει το σύνολο δεδομένων. |
| virtual [CreateLayer](../../aspose.gis/dataset/createlayer/#createlayer)() | Δημιουργεί ένα νέο διανυσματικό στρώμα και το ανοίγει για προσθήκη. |
| virtual [CreateLayer](../../aspose.gis/dataset/createlayer/#createlayer_2)(SpatialReferenceSystem) | Δημιουργεί ένα νέο διανυσματικό στρώμα και το ανοίγει για προσθήκη. |
| virtual [CreateLayer](../../aspose.gis/dataset/createlayer/#createlayer_1)(DriverOptions, SpatialReferenceSystem) | Δημιουργεί ένα νέο διανυσματικό στρώμα και το ανοίγει για προσθήκη. |
| virtual [CreateLayer](../../aspose.gis/dataset/createlayer/#createlayer_4)(string, SpatialReferenceSystem) | Δημιουργεί ένα νέο διανυσματικό στρώμα με το καθορισμένο όνομα και το ανοίγει για προσθήκη. |
| virtual [CreateLayer](../../aspose.gis/dataset/createlayer/#createlayer_3)(string, DriverOptions, SpatialReferenceSystem) | Δημιουργεί ένα νέο διανυσματικό στρώμα με το καθορισμένο όνομα και το ανοίγει για προσθήκη. |
| [Dispose](../../aspose.gis/dataset/dispose/)() | Απελευθερώνει τους πόρους που χρησιμοποιεί το `Dataset`. |
| abstract [EditLayer](../../aspose.gis/dataset/editlayer/)(string, DriverOptions, SpatialReferenceSystem) | Ανοίγει το στρώμα με το καθορισμένο όνομα για επεξεργασία. |
| abstract [EditLayerAt](../../aspose.gis/dataset/editlayerat/)(int, DriverOptions, SpatialReferenceSystem) | Ανοίγει το στρώμα με το καθορισμένο όνομα για επεξεργασία. |
| abstract [GetLayerName](../../aspose.gis/dataset/getlayername/)(int) | Λαμβάνει το όνομα του στρώματος στον καθορισμένο δείκτη. |
| virtual [HasLayerWithName](../../aspose.gis/dataset/haslayerwithname/)(string) | Ελέγχει αν το τρέχον σύνολο δεδομένων έχει στρώμα με συγκεκριμένο όνομα. |
| abstract [OpenLayer](../../aspose.gis/dataset/openlayer/)(string, DriverOptions) | Ανοίγει το στρώμα με το καθορισμένο όνομα για ανάγνωση. |
| abstract [OpenLayerAt](../../aspose.gis/dataset/openlayerat/)(int, DriverOptions) | Ανοίγει το στρώμα στον καθορισμένο δείκτη για ανάγνωση. |
| virtual [RemoveLayer](../../aspose.gis/dataset/removelayer/)(string) | Αφαιρεί το διανυσματικό στρώμα με το καθορισμένο όνομα. |
| virtual [RemoveLayerAt](../../aspose.gis/dataset/removelayerat/)(int) | Αφαιρεί το διανυσματικό στρώμα στον καθορισμένο δείκτη. |
| virtual [RenameLayer](../../aspose.gis/dataset/renamelayer/)(string, string) | Μετονομασία στρώματος στο σύνολο δεδομένων |

### Δείτε επίσης

* namespace [Aspose.Gis](../../aspose.gis/)
* assembly [Aspose.GIS](../../)


