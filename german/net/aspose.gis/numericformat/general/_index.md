---
title: "NumericFormat.General"
second_title: "Aspose.GIS für .NET API-Referenz"
description: "NumericFormat-Methode. Konvertiert eine Zahl in die kompaktere Darstellung, entweder Festkomma- oder wissenschaftliche Notation, abhängig vom Typ der Zahl und davon, ob ein Präzisionsangabe vorhanden ist. Empfohlen zu verwenden."
type: docs
weight: 30
url: /de/net/aspose.gis/numericformat/general/
---
## NumericFormat.General method

Konvertiert eine Zahl in die kompaktere Darstellung, entweder Festkomma- oder wissenschaftliche Notation, abhängig vom Zahlentyp und davon, ob ein Präzisionsangabe vorhanden ist. Empfohlen zu verwenden.

```csharp
public static NumericFormat General(int precision = 0)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Präzision | Int32 | Die Präzision definiert die maximale Anzahl signifikanter Stellen, die im Ergebnis-String erscheinen können. Ist die Präzision null, wird der Wert "15" verwendet. Die maximal verfügbare Präzision beträgt "17". |

### Rückgabewert

Der allgemeine Format-Specifier.

### Ausnahmen

| Ausnahme | Bedingung |
| --- | --- |
| ArgumentOutOfRangeException | Die Anzahl signifikanter Stellen ist kleiner als 0 oder größer als 17. |

## Bemerkungen

Interner Code erzeugt Zahlstrings für WKT über: coordinate.ToString("G", CultureInfo.InvariantCulture).

### Siehe auch

* class [NumericFormat](../)
* namespace [Aspose.Gis](../../numericformat/)
* assembly [Aspose.GIS](../../../)


