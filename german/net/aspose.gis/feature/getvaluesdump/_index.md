---
title: "Feature.GetValuesDump"
second_title: "Aspose.GIS für .NET API-Referenz"
description: "Feature-Methode. Gibt die Werte aller Attribute in einem Array zurück. Erwägen Sie die Verwendung der GetValues‑Methode, um zusätzliche Speicherzuweisungen zu vermeiden"
type: docs
weight: 60
url: /de/net/aspose.gis/feature/getvaluesdump/
---
## Feature.GetValuesDump method

Gibt die Werte aller Attribute in einem Array zurück. Erwägen Sie die Verwendung der [`GetValues`](../getvalues/)‑Methode, um zusätzliche Speicherzuweisungen zu vermeiden.

```csharp
public object[] GetValuesDump(object defaultValue = null)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| defaultValue | Objekt | Der zurückzugebende Wert, wenn der Attributwert fehlt (nicht gesetzt). Standardwert ist `null`. Erwägen Sie die Verwendung von 'DBNull.Value' zum Unterscheiden von 'unset' und '`null`'-Werten. |

### Rückgabewert

Ein neues Array, in das die Attributwerte kopiert werden.

### Ausnahmen

| Ausnahme | Bedingung |
| --- | --- |
| ArgumentNullException | Das Argument ist `null`. |
| InvalidOperationException | Das Attribut ist nicht gesperrt. |

## Bemerkungen

Die Werteattribute des Features werden in das Werte‑Array kopiert, das als Parameter übergeben wird. Für Attribute mit nicht gesetztem Wert wird der angegebene Parameter 'unsetValue' zurückgegeben.

### Siehe auch

* class [Feature](../)
* namespace [Aspose.Gis](../../feature/)
* assembly [Aspose.GIS](../../../)


