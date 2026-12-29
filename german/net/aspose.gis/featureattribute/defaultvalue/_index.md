---
title: "FeatureAttribute.DefaultValue"
second_title: "Aspose.GIS für .NET API-Referenz"
description: "FeatureAttribute-Eigenschaft. Ruft einen Wert für das Attribut ab oder legt ihn fest, der fehlende Daten anzeigt"
type: docs
weight: 50
url: /de/net/aspose.gis/featureattribute/defaultvalue/
---
## FeatureAttribute.DefaultValue property

Liest oder setzt einen Wert für das Attribut, der fehlende Daten anzeigt.

```csharp
public object DefaultValue { get; set; }
```

### Ausnahmen

| Ausnahme | Bedingung |
| --- | --- |
| InvalidOperationException | Das Attribut ist gesperrt. |
| InvalidOperationException | Das Attribut erlaubt keine `null`-Werte. |

## Bemerkungen

Dies ist der Wert, der ein fehlendes Informationselement darstellt, wenn ein Attribut den `null`-Wert nicht zulässt. Für Attribute, die `null`-Werte zulassen ([`CanBeNull`](../canbenull/) == `true`), ist `DefaultValue` `null`, sofern es nicht explizit geändert wird.

### Siehe auch

* class [FeatureAttribute](../)
* namespace [Aspose.Gis](../../featureattribute/)
* assembly [Aspose.GIS](../../../)


