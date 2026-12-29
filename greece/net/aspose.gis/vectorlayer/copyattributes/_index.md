---
title: "VectorLayer.CopyAttributes"
second_title: "Aspose.GIS για .NET Αναφορά API"
description: "Μέθοδος VectorLayer. Αντιγράφει τα χαρακτηριστικά άλλου VectorLayer σε αυτόν"
type: docs
weight: 110
url: /el/net/aspose.gis/vectorlayer/copyattributes/
---
## CopyAttributes(FeaturesSequence) {#copyattributes}

Αντιγράφει τα χαρακτηριστικά άλλου [`VectorLayer`](../) σε αυτόν.

```csharp
public void CopyAttributes(FeaturesSequence featuresSequence)
```

| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| featuresSequence | FeaturesSequence | Η ακολουθία χαρακτηριστικών από την οποία θα αντιγραφούν τα χαρακτηριστικά. |

### Εξαιρέσεις

| εξαίρεση | συνθήκη |
| --- | --- |
| ArgumentNullException | Το στρώμα εισόδου είναι `null`. |

### Δείτε επίσης

* class [FeaturesSequence](../../featuressequence/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)

---

## CopyAttributes(FeaturesSequence, IAttributesConverter) {#copyattributes_1}

Αντιγράφει τα χαρακτηριστικά άλλου [`VectorLayer`](../) σε αυτόν.

```csharp
public void CopyAttributes(FeaturesSequence featuresSequence, IAttributesConverter converter)
```

| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| featuresSequence | FeaturesSequence | Η ακολουθία χαρακτηριστικών από την οποία θα αντιγραφούν τα χαρακτηριστικά. |
| converter | IAttributesConverter | Μία παρουσία προσαρμοσμένου [`IAttributesConverter`](../../iattributesconverter/) που θα επεξεργάζεται τα χαρακτηριστικά ένα-ένα. |

### Εξαιρέσεις

| εξαίρεση | συνθήκη |
| --- | --- |
| ArgumentNullException | Το στρώμα εισόδου είναι `null`. |

### Δείτε επίσης

* class [FeaturesSequence](../../featuressequence/)
* interface [IAttributesConverter](../../iattributesconverter/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)


