---
title: "VectorLayer.Add"
second_title: "Aspose.GIS για .NET Αναφορά API"
description: "Μέθοδος VectorLayer. Προσθέτει ένα νέο χαρακτηριστικό στο στρώμα εάν υποστηρίζεται από τον οδηγό VectorLayers."
type: docs
weight: 80
url: /el/net/aspose.gis/vectorlayer/add/
---
## Add(Feature) {#add}

Προσθέτει ένα νέο χαρακτηριστικό στο στρώμα, εάν υποστηρίζεται από το [`VectorLayer`](../) του [`Driver`](../driver/).

```csharp
public virtual void Add(Feature feature)
```

| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| feature | Feature | Το χαρακτηριστικό προς προσθήκη. |

### Εξαιρέσεις

| εξαίρεση | συνθήκη |
| --- | --- |
| InvalidOperationException | εμφανίζεται εάν το στρώμα είναι μόνο για ανάγνωση. |

### Δείτε επίσης

* class [Feature](../../feature/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)

---

## Add(Feature, IFeatureStyle) {#add_1}

Προσθέτει ένα νέο χαρακτηριστικό με το καθορισμένο στυλ στο στρώμα, εάν υποστηρίζεται από το [`VectorLayer`](../) του [`Driver`](../driver/).

```csharp
public virtual void Add(Feature feature, IFeatureStyle style)
```

| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| feature | Feature | Το χαρακτηριστικό προς προσθήκη. |
| style | IFeatureStyle | Το στυλ του χαρακτηριστικού. Χρησιμοποιήστε `null` για να υποδείξετε ότι λείπει το στυλ. |

### Εξαιρέσεις

| εξαίρεση | συνθήκη |
| --- | --- |
| InvalidOperationException | εμφανίζεται εάν το στρώμα δεν υποστηρίζει στυλ ή το στρώμα είναι μόνο για ανάγνωση. |
| InvalidOperationException | εμφανίζεται εάν τα επεξεργάσιμα στρώματα δεν υποστηρίζουν στυλ. |
| ArgumentException | εμφανίζεται εάν το στυλ δεν ταιριάζει με τον τύπο του οδηγού. |

### Δείτε επίσης

* class [Feature](../../feature/)
* interface [IFeatureStyle](../../ifeaturestyle/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)


