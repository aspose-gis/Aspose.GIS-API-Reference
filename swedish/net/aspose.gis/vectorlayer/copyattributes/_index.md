---
title: "VectorLayer.CopyAttributes"
second_title: "Aspose.GIS för .NET API-referens"
description: "VectorLayer metod. Kopierar attribut från annan VectorLayer till denna."
type: docs
weight: 110
url: /sv/net/aspose.gis/vectorlayer/copyattributes/
---
## CopyAttributes(FeaturesSequence) {#copyattributes}

Kopierar attribut från annan [`VectorLayer`](../) till denna.

```csharp
public void CopyAttributes(FeaturesSequence featuresSequence)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| featuresSequence | FeaturesSequence | Sekvensen av funktioner att kopiera attribut från. |

### Undantag

| undantag | villkor |
| --- | --- |
| ArgumentNullException | Ingångslagret är `null`. |

### Se även

* class [FeaturesSequence](../../featuressequence/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)

---

## CopyAttributes(FeaturesSequence, IAttributesConverter) {#copyattributes_1}

Kopierar attribut från annan [`VectorLayer`](../) till denna.

```csharp
public void CopyAttributes(FeaturesSequence featuresSequence, IAttributesConverter converter)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| featuresSequence | FeaturesSequence | Sekvensen av funktioner att kopiera attribut från. |
| converter | IAttributesConverter | En instans av anpassad [`IAttributesConverter`](../../iattributesconverter/) som kommer att bearbeta attributen ett i taget. |

### Undantag

| undantag | villkor |
| --- | --- |
| ArgumentNullException | Ingångslagret är `null`. |

### Se även

* class [FeaturesSequence](../../featuressequence/)
* interface [IAttributesConverter](../../iattributesconverter/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)


