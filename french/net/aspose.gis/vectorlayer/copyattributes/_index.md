---
title: "VectorLayer.CopyAttributes"
second_title: "Référence de l'API Aspose.GIS pour .NET"
description: "Méthode VectorLayer. Copie les attributs d'un autre VectorLayer vers celui-ci"
type: docs
weight: 110
url: /fr/net/aspose.gis/vectorlayer/copyattributes/
---
## CopyAttributes(FeaturesSequence) {#copyattributes}

Copie les attributs d'un autre [`VectorLayer`](../) vers celui-ci.

```csharp
public void CopyAttributes(FeaturesSequence featuresSequence)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| featuresSequence | FeaturesSequence | La séquence de fonctionnalités dont copier les attributs. |

### Exceptions

| exception | condition |
| --- | --- |
| ArgumentNullException | La couche d'entrée est `null`. |

### Voir aussi

* class [FeaturesSequence](../../featuressequence/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)

---

## CopyAttributes(FeaturesSequence, IAttributesConverter) {#copyattributes_1}

Copie les attributs d'un autre [`VectorLayer`](../) vers celui-ci.

```csharp
public void CopyAttributes(FeaturesSequence featuresSequence, IAttributesConverter converter)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| featuresSequence | FeaturesSequence | La séquence de fonctionnalités dont copier les attributs. |
| converter | IAttributesConverter | Une instance du [`IAttributesConverter`](../../iattributesconverter/) personnalisé qui traitera les attributs un par un. |

### Exceptions

| exception | condition |
| --- | --- |
| ArgumentNullException | La couche d'entrée est `null`. |

### Voir aussi

* class [FeaturesSequence](../../featuressequence/)
* interface [IAttributesConverter](../../iattributesconverter/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)


