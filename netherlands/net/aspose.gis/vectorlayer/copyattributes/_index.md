---
title: "VectorLayer.CopyAttributes"
second_title: "Aspose.GIS voor .NET API-referentie"
description: "VectorLayer methode. Kopieert attributen van een andere VectorLayer naar deze"
type: docs
weight: 110
url: /nl/net/aspose.gis/vectorlayer/copyattributes/
---
## CopyAttributes(FeaturesSequence) {#copyattributes}

Kopieert attributen van een andere [`VectorLayer`](../) naar deze.

```csharp
public void CopyAttributes(FeaturesSequence featuresSequence)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| featuresSequence | FeaturesSequence | De features-reeks om attributen van te kopiëren. |

### Uitzonderingen

| uitzondering | conditie |
| --- | --- |
| ArgumentNullException | De invoerlaag is `null`. |

### Zie ook

* class [FeaturesSequence](../../featuressequence/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)

---

## CopyAttributes(FeaturesSequence, IAttributesConverter) {#copyattributes_1}

Kopieert attributen van een andere [`VectorLayer`](../) naar deze.

```csharp
public void CopyAttributes(FeaturesSequence featuresSequence, IAttributesConverter converter)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| featuresSequence | FeaturesSequence | De features-reeks om attributen van te kopiëren. |
| converter | IAttributesConverter | Een instantie van een aangepaste [`IAttributesConverter`](../../iattributesconverter/) die de attributen één voor één zal verwerken. |

### Uitzonderingen

| uitzondering | conditie |
| --- | --- |
| ArgumentNullException | De invoerlaag is `null`. |

### Zie ook

* class [FeaturesSequence](../../featuressequence/)
* interface [IAttributesConverter](../../iattributesconverter/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)


