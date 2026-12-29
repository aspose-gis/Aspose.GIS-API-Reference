---
title: "JoinOptions.ConditionComparer"
second_title: "Aspose.GIS für .NET API-Referenz"
description: "JoinOptions Eigenschaft. Definiert, wie die Features zweier Ebenen in einer Abfrage zueinander stehen, indem eine Logik zum Vergleich von Werten aus den Features angegeben wird."
type: docs
weight: 20
url: /de/net/aspose.gis.relationship.joins/joinoptions/conditioncomparer/
---
## JoinOptions.ConditionComparer property

Definiert, wie die Features zweier Layer in einer Abfrage miteinander verknüpft sind, indem eine Logik angegeben wird, die beim Vergleich von Werten der Features verwendet wird.

```csharp
public IEqualityComparer<object> ConditionComparer { get; set; }
```

## Bemerkungen

Standardmäßig bestimmt es, ob zwei Objekte gleich sind:

```csharp
EqualityComparer<object>.Default;  
```

### Siehe auch

* class [JoinOptions](../)
* namespace [Aspose.Gis.Relationship.Joins](../../joinoptions/)
* assembly [Aspose.GIS](../../../)


