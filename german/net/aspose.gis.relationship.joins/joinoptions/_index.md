---
title: "Klasse JoinOptions"
second_title: "Aspose.GIS für .NET API-Referenz"
description: "Aspose.Gis.Relationship.Joins.JoinOptions Klasse. Optionen für das Zusammenführen von Layern"
type: docs
weight: 3930
url: /de/net/aspose.gis.relationship.joins/joinoptions/
---
## JoinOptions class

Optionen für das Verbinden von Layern.

```csharp
public class JoinOptions
```

## Konstruktoren

| Name | Beschreibung |
| --- | --- |
| [JoinOptions](joinoptions/)() | Erstelle eine neue Instanz. |

## Eigenschaften

| Name | Beschreibung |
| --- | --- |
| [ConditionComparer](../../aspose.gis.relationship.joins/joinoptions/conditioncomparer/) { get; set; } | Definiert, wie die Features zweier Layer in einer Abfrage miteinander verknüpft sind, indem eine Logik angegeben wird, die beim Vergleich von Werten der Features verwendet wird. |
| [JoinAttributeName](../../aspose.gis.relationship.joins/joinoptions/joinattributename/) { get; set; } | Gibt einen Attributnamen des zusammengeführten Layers an, dessen Wert in [`ConditionComparer`](./conditioncomparer/) verwendet wird. |
| [JoinAttributeNames](../../aspose.gis.relationship.joins/joinoptions/joinattributenames/) { get; set; } | Gibt eine Liste von Attributnamen an, die zusammengeführt werden sollen. Wenn sie `null` oder leer ist, werden alle Attribute des zusammengeführten Layers zusammengeführt. |
| [JoinedAttributesPrefix](../../aspose.gis.relationship.joins/joinoptions/joinedattributesprefix/) { get; set; } | Gibt einen Präfix-String für die Namen der zusammengeführten Attribute an. Standard ist "joined_". |
| [TargetAttributeName](../../aspose.gis.relationship.joins/joinoptions/targetattributename/) { get; set; } | Gibt einen Attributnamen des Hauptlayers an, dessen Wert in [`ConditionComparer`](./conditioncomparer/) verwendet wird. |

### Siehe auch

* namespace [Aspose.Gis.Relationship.Joins](../../aspose.gis.relationship.joins/)
* assembly [Aspose.GIS](../../)


