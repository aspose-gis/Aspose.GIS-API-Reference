---
title: "Feature.GetValue"
second_title: "Aspose.GIS für .NET API-Referenz"
description: "Feature-Methode. Gibt den Wert eines Attributs zurück"
type: docs
weight: 30
url: /de/net/aspose.gis/feature/getvalue/
---
## GetValue(string) {#getvalue}

Liest den Wert eines Attributs.

```csharp
public object GetValue(string attributeName)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| attributeName | String | Name des Attributs. |

### Rückgabewert

Wert des Attributs.

### Ausnahmen

| Ausnahme | Bedingung |
| --- | --- |
| ArgumentNullException | Der Attributname ist `null`. |
| ArgumentException | Das Attribut mit diesem Namen existiert in dieser Ebene nicht. |
| InvalidOperationException | Das Attribut ist nicht gesperrt. |
| InvalidOperationException | Der Wert dieses Attributs ist für dieses Feature nicht gesetzt. |

## Bemerkungen

Wenn die Ebene nicht verlangt, dass ihre Features Werte für alle für die Ebene definierten Attribute besitzen, kann diese Methode bei Anforderung eines fehlenden Wertes mit einer InvalidOperationException fehlschlagen. Bei der Arbeit mit solchen Ebenen sollten Sie die Verwendung von [`GetValueOrDefault`](../getvalueordefault/) in Betracht ziehen.

### Siehe auch

* class [Feature](../)
* namespace [Aspose.Gis](../../feature/)
* assembly [Aspose.GIS](../../../)

---

## GetValue&lt;T&gt;(string) {#getvalue_1}

Liest den Wert eines Attributs.

```csharp
public T GetValue<T>(string attributeName)
```

| Parameter | Beschreibung |
| --- | --- |
| T | Gewünschter Typ für den Wert. |
| attributeName | Name des Attributs. |

### Rückgabewert

Wert des Attributs.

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

Diese Methode konvertiert den Wert automatisch in den im generischen Typparameter angeforderten Typ. Wenn die Ebene nicht verlangt, dass ihre Features Werte für alle für die Ebene definierten Attribute besitzen, kann diese Methode bei Anforderung eines fehlenden Wertes mit einer InvalidOperationException fehlschlagen. Bei der Arbeit mit solchen Ebenen sollten Sie die Verwendung von [`GetValueOrDefault`](../getvalueordefault/) in Betracht ziehen.

### Siehe auch

* class [Feature](../)
* namespace [Aspose.Gis](../../feature/)
* assembly [Aspose.GIS](../../../)


