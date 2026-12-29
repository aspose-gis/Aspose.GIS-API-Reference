---
title: "LabelingRule.CreateFilterRule"
second_title: "Aspose.GIS für .NET API-Referenz"
description: "LabelingRule-Methode. Erstellt eine neue Regel, die ein Labeling auf ein Feature anwendet, wenn es den Filter besteht."
type: docs
weight: 20
url: /de/net/aspose.gis.rendering.labelings/labelingrule/createfilterrule/
---
## LabelingRule.CreateFilterRule method

Erstellt eine neue Regel, die ein Beschriften auf das Feature anwendet, wenn es den Filter besteht.

```csharp
public static LabelingRule CreateFilterRule(Func<Feature, bool> filter, Labeling labeling)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Filter | Func`2 | Bestimmt, wann das Labeling verwendet werden soll. |
| Kennzeichnung | Kennzeichnung | Zu anzuwendende Kennzeichnung. |

### Rückgabewert

Neues LabelingRule-Objekt.

### Ausnahmen

| Ausnahme | Bedingung |
| --- | --- |
| ArgumentNullException | Filter ist `null`. |

### Siehe auch

* class [Feature](../../../aspose.gis/feature/)
* class [Labeling](../../labeling/)
* class [LabelingRule](../)
* namespace [Aspose.Gis.Rendering.Labelings](../../labelingrule/)
* assembly [Aspose.GIS](../../../)


