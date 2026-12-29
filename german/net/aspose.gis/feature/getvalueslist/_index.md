---
title: "Feature.GetValuesList"
second_title: "Aspose.GIS für .NET API-Referenz"
description: "Feature-Methode. Gibt die Werte einer Attributsequenz als Liste zurück"
type: docs
weight: 70
url: /de/net/aspose.gis/feature/getvalueslist/
---
## Feature.GetValuesList&lt;T&gt; method

Liest die Werte einer Attributsequenz als Liste.

```csharp
public List<T> GetValuesList<T>(string attributeName, string separator, int count = 0)
```

| Parameter | Beschreibung |
| --- | --- |
| T | Gewünschter Typ für die Werte. |
| attributeName | Name des Attributs. |
| separator | Eine Zeichenkette, die verwendet wird, um den Attributnamen und den Indexwert der Sequenz zu trennen. |
| Anzahl | Anzahl der zurückzugebenden Werte (fehlende Werte mit null füllen) |

### Rückgabewert

Liste der Werte der Attribute, deren Namen sich nach dem Sequenzindexwert unterscheiden.

### Ausnahmen

| Ausnahme | Bedingung |
| --- | --- |
| ArgumentNullException | Der Attributname ist `null`. |
| ArgumentException | Das Attribut mit diesem Namen existiert in dieser Ebene nicht. |
| InvalidOperationException | Das Attribut ist nicht gesperrt. |
| InvalidOperationException | Der Wert dieses Attributs ist für dieses Feature nicht gesetzt. |
| InvalidCastException | Der angeforderte Typ implementiert IConvertible nicht. |
| InvalidCastException | Der Wert des Attributs ist `null`, aber der angeforderte Typ ist ein Werttyp. |
| FormatException | Die Konvertierung ist fehlgeschlagen, weil der Wert ein falsches Format hat. |
| OverflowException | Die Konvertierung ist wegen Überlauf fehlgeschlagen. |

## Bemerkungen

Dies verwendet [`GetValue`](../getvalue/), um einen einzelnen Wert zu erhalten. Daher konvertiert diese Methode den Wert automatisch in den im generischen Typparameter angeforderten Typ. Wird das Attribut mit Index 0 nicht gefunden, wird eine ArgumentException ausgelöst.

### Siehe auch

* class [Feature](../)
* namespace [Aspose.Gis](../../feature/)
* assembly [Aspose.GIS](../../../)


