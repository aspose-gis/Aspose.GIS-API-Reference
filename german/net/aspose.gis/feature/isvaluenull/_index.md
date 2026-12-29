---
title: "Feature.IsValueNull"
second_title: "Aspose.GIS für .NET API-Referenz"
description: "Feature-Methode. Bestimmt, ob das angegebene Attribut explizit auf den Nullwert gesetzt wurde."
type: docs
weight: 80
url: /de/net/aspose.gis/feature/isvaluenull/
---
## Feature.IsValueNull method

Bestimmt, ob das angegebene Attribut explizit auf den Wert `null` gesetzt wurde.

```csharp
public bool IsValueNull(string attributeName)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| attributeName | String | Name des Attributs. |

### Rückgabewert

`true`, wenn der Attributwert `null` ist; andernfalls `false`.

### Ausnahmen

| Ausnahme | Bedingung |
| --- | --- |
| InvalidOperationException | Das Attribut ist nicht gesperrt. |
| ArgumentException | Das Attribut mit diesem Namen existiert in dieser Ebene nicht. |
| ArgumentNullException | Der Attributname ist `null`. |

### Siehe auch

* class [Feature](../)
* namespace [Aspose.Gis](../../feature/)
* assembly [Aspose.GIS](../../../)


