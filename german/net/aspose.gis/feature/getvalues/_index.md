---
title: "Feature.GetValues"
second_title: "Aspose.GIS für .NET API-Referenz"
description: "Feature-Methode. Gibt die Werte aller Attribute in einem Array zurück"
type: docs
weight: 50
url: /de/net/aspose.gis/feature/getvalues/
---
## Feature.GetValues method

Gibt die Werte aller Attribute in einem Array zurück.

```csharp
public int GetValues(object[] values, object defaultValue = null)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Werte | Object[] | Das Array, in das die Attributwerte kopiert werden. |
| defaultValue | Objekt | Der zurückzugebende Wert, wenn der Attributwert fehlt (nicht gesetzt). Standardwert ist `null`. Erwägen Sie die Verwendung von 'DBNull.Value' zum Unterscheiden von 'unset' und '`null`'-Werten. |

### Rückgabewert

Eine Anzahl von Attributen kopiert.

### Ausnahmen

| Ausnahme | Bedingung |
| --- | --- |
| ArgumentNullException | Das Argument ist `null`. |
| InvalidOperationException | Das Attribut ist nicht gesperrt. |

## Bemerkungen

Die Werteattribute des Features werden in das Werte‑Array kopiert, das als Parameter übergeben wird. Für Attribute mit nicht gesetztem Wert wird der angegebene Parameter 'unsetValue' zurückgegeben. Die Länge des Werte‑Arrays muss nicht der Anzahl der Attribute im Feature entsprechen. Ist die Array‑Länge größer als die Anzahl der Attribute, werden alle Attributwerte in das Array kopiert; ist sie kleiner, werden nur so viele Attributwerte wie die Array‑Länge kopiert, beginnend beim Attributwert mit dem Index 0.

### Siehe auch

* class [Feature](../)
* namespace [Aspose.Gis](../../feature/)
* assembly [Aspose.GIS](../../../)


