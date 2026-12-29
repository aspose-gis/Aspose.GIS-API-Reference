---
title: "Feature.SetValues"
second_title: "Aspose.GIS für .NET API-Referenz"
description: "Feature-Methode. Setzt neue Werte für alle Attribute. Erwägen Sie außerdem die Verwendung der CopyValues-Methode, um das Setzen von Werten in einem Aufruf zu vereinfachen"
type: docs
weight: 120
url: /de/net/aspose.gis/feature/setvalues/
---
## Feature.SetValues method

Setzt neue Werte für alle Attribute. Erwägen Sie außerdem die Verwendung der [`CopyValues`](../copyvalues/)‑Methode, um das Setzen von Werten in einem Aufruf zu vereinfachen.

```csharp
public int SetValues(object[] values)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Werte | Object[] | Das Array neuer Werte. |

### Rückgabewert

Die Anzahl der gesetzten Attributwerte.

### Ausnahmen

| Ausnahme | Bedingung |
| --- | --- |
| ArgumentNullException | Argument darf nicht `null` sein. |
| ArgumentException | Das Attribut mit diesem Namen existiert in dieser Ebene nicht. |
| InvalidOperationException | Das Attribut ist nicht gesperrt. |
| InvalidCastException | Der Typ des Wertes implementiert IConvertible nicht. |
| FormatException | Die Konvertierung ist fehlgeschlagen, weil der Wert ein falsches Format hat. |
| OverflowException | Die Konvertierung ist wegen Überlauf fehlgeschlagen. |

## Bemerkungen

Diese Methode konvertiert jeden Wert automatisch in den Typ des Attributs. Die Länge des Werte‑Arrays muss nicht mit der Anzahl der Attribute im Feature übereinstimmen. Ist die Array‑Länge größer als die Anzahl der Attribute, werden alle Array‑Werte in die Attribute kopiert; ist sie kleiner, werden nur so viele Werte wie die Array‑Länge in die Attribute kopiert, beginnend beim Attributwert mit dem Index 0.

### Siehe auch

* class [Feature](../)
* namespace [Aspose.Gis](../../feature/)
* assembly [Aspose.GIS](../../../)


