---
title: "FeatureAttributeCollection.Item"
second_title: "Aspose.GIS für .NET API-Referenz"
description: "FeatureAttributeCollection-Eigenschaft. Liest oder setzt das FeatureAttribute am angegebenen Index"
type: docs
weight: 30
url: /de/net/aspose.gis/featureattributecollection/item/
---
## FeatureAttributeCollection indexer (1 of 2)

Liest oder setzt das [`FeatureAttribute`](../../featureattribute/) am angegebenen Index.

```csharp
public FeatureAttribute this[int index] { get; set; }
```

| Parameter | Beschreibung |
| --- | --- |
| Index | Der nullbasierte Index des Attributs zum Lesen oder Setzen. |

### Rückgabewert

Das Attribut am angegebenen Index.

### Ausnahmen

| Ausnahme | Bedingung |
| --- | --- |
| ArgumentOutOfRangeException | Der Index liegt außerhalb des gültigen Bereichs. |
| InvalidOperationException | Versuch, eine gesperrte Sammlung zu ändern. |

### Siehe auch

* class [FeatureAttribute](../../featureattribute/)
* class [FeatureAttributeCollection](../)
* namespace [Aspose.Gis](../../featureattributecollection/)
* assembly [Aspose.GIS](../../../)

---

## FeatureAttributeCollection indexer (2 of 2)

Liest oder setzt das [`FeatureAttribute`](../../featureattribute/) mit einem angegebenen Namen.

```csharp
public FeatureAttribute this[string name] { get; }
```

| Parameter | Beschreibung |
| --- | --- |
| Name | Name der Attribute. |

### Rückgabewert

Das Attribut mit dem angegebenen Namen oder `null`, wenn es nicht gefunden wird.

### Ausnahmen

| Ausnahme | Bedingung |
| --- | --- |
| ArgumentNullException | Der Attributname ist `null`. |

### Siehe auch

* class [FeatureAttribute](../../featureattribute/)
* class [FeatureAttributeCollection](../)
* namespace [Aspose.Gis](../../featureattributecollection/)
* assembly [Aspose.GIS](../../../)


