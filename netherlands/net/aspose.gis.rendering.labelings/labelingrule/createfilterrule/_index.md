---
title: "LabelingRule.CreateFilterRule"
second_title: "Aspose.GIS voor .NET API-referentie"
description: "LabelingRule methode. Maakt een nieuwe regel die labeling toepast op een object wanneer het de filter doorstaat"
type: docs
weight: 20
url: /nl/net/aspose.gis.rendering.labelings/labelingrule/createfilterrule/
---
## LabelingRule.CreateFilterRule method

Maakt een nieuwe regel die een labeling op een object toepast wanneer het door het filter komt.

```csharp
public static LabelingRule CreateFilterRule(Func<Feature, bool> filter, Labeling labeling)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| filter | Func`2 | Bepaalt wanneer labeling moet worden gebruikt. |
| labeling | Labeling | Te gebruiken labeling. |

### Retourwaarde

Nieuw LabelingRule-object.

### Uitzonderingen

| uitzondering | conditie |
| --- | --- |
| ArgumentNullException | Filter is `null`. |

### Zie ook

* class [Feature](../../../aspose.gis/feature/)
* class [Labeling](../../labeling/)
* class [LabelingRule](../)
* namespace [Aspose.Gis.Rendering.Labelings](../../labelingrule/)
* assembly [Aspose.GIS](../../../)


