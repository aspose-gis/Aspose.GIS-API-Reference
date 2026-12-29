---
title: "FeatureAttributeCollection.Item"
second_title: "Aspose.GIS voor .NET API-referentie"
description: "FeatureAttributeCollection property. Haalt de FeatureAttribute op of stelt deze in op de opgegeven index"
type: docs
weight: 30
url: /nl/net/aspose.gis/featureattributecollection/item/
---
## FeatureAttributeCollection indexer (1 of 2)

Haalt op of stelt de [`FeatureAttribute`](../../featureattribute/) in op de opgegeven index.

```csharp
public FeatureAttribute this[int index] { get; set; }
```

| Parameter | Beschrijving |
| --- | --- |
| index | De nulgebaseerde index van het attribuut om op te halen of in te stellen. |

### Retourwaarde

Het attribuut op de opgegeven index.

### Uitzonderingen

| uitzondering | conditie |
| --- | --- |
| ArgumentOutOfRangeException | De index valt buiten het bereik. |
| InvalidOperationException | Poging om een vergrendelde collectie te wijzigen. |

### Zie ook

* class [FeatureAttribute](../../featureattribute/)
* class [FeatureAttributeCollection](../)
* namespace [Aspose.Gis](../../featureattributecollection/)
* assembly [Aspose.GIS](../../../)

---

## FeatureAttributeCollection indexer (2 of 2)

Haalt op of stelt de [`FeatureAttribute`](../../featureattribute/) met een opgegeven naam in.

```csharp
public FeatureAttribute this[string name] { get; }
```

| Parameter | Beschrijving |
| --- | --- |
| naam | Naam van de attributen. |

### Retourwaarde

Het attribuut met de opgegeven naam, of `null` als het niet wordt gevonden.

### Uitzonderingen

| uitzondering | conditie |
| --- | --- |
| ArgumentNullException | De attribuutnaam is `null`. |

### Zie ook

* class [FeatureAttribute](../../featureattribute/)
* class [FeatureAttributeCollection](../)
* namespace [Aspose.Gis](../../featureattributecollection/)
* assembly [Aspose.GIS](../../../)


