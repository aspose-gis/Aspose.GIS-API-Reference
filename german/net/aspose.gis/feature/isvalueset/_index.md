---
title: "Feature.IsValueSet"
second_title: "Aspose.GIS für .NET API-Referenz"
description: "Feature-Methode. Prüft, ob der Attributwert in diesem Feature gesetzt ist."
type: docs
weight: 90
url: /de/net/aspose.gis/feature/isvalueset/
---
## Feature.IsValueSet method

Prüft, ob der Attributwert in diesem Feature gesetzt ist.

```csharp
public bool IsValueSet(string attributeName)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| attributeName | String | Name des Attributs. |

### Rückgabewert

`true`, wenn der Wert für das angegebene Attribut gesetzt ist; andernfalls `false`.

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


