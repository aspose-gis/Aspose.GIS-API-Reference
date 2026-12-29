---
title: "Feature.SetValue"
second_title: "Aspose.GIS für .NET API-Referenz"
description: "Feature-Methode. Setzt einen neuen Wert eines Attributs"
type: docs
weight: 100
url: /de/net/aspose.gis/feature/setvalue/
---
## Feature.SetValue&lt;T&gt; method

Setzt einen neuen Wert für ein Attribut.

```csharp
public void SetValue<T>(string attributeName, T value)
```

| Parameter | Beschreibung |
| --- | --- |
| T | Der Typ des Wertes. |
| attributeName | Der Name des Attributs. |
| Wert | Der Wert des Attributs. |

### Ausnahmen

| Ausnahme | Bedingung |
| --- | --- |
| ArgumentNullException | Der Attributname ist `null`. |
| ArgumentException | Das Attribut mit diesem Namen existiert in dieser Ebene nicht. |
| InvalidOperationException | Das Attribut ist nicht gesperrt. |
| InvalidCastException | Der Typ des Wertes implementiert IConvertible nicht. |
| FormatException | Die Konvertierung ist fehlgeschlagen, weil der Wert ein falsches Format hat. |
| OverflowException | Die Konvertierung ist wegen Überlauf fehlgeschlagen. |

## Bemerkungen

Diese Methode konvertiert den Wert automatisch in den Typ des Attributs.

### Siehe auch

* class [Feature](../)
* namespace [Aspose.Gis](../../feature/)
* assembly [Aspose.GIS](../../../)


