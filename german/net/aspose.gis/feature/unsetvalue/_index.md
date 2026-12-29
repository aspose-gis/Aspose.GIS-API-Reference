---
title: "Feature.UnsetValue"
second_title: "Aspose.GIS für .NET API-Referenz"
description: "Feature-Methode. Entfernt den Attributwert aus diesem Feature."
type: docs
weight: 130
url: /de/net/aspose.gis/feature/unsetvalue/
---
## Feature.UnsetValue method

Entfernt den Attributwert aus diesem Feature.

```csharp
public void UnsetValue(string attributeName)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| attributeName | String | Name des Attributs. |

### Ausnahmen

| Ausnahme | Bedingung |
| --- | --- |
| InvalidOperationException | Das Attribut ist nicht gesperrt. |
| InvalidOperationException | Der Wert dieses Attributs kann nicht zurückgesetzt werden. |
| ArgumentException | Das Attribut mit diesem Namen existiert in dieser Ebene nicht. |
| ArgumentNullException | Der Attributname ist `null`. |

### Siehe auch

* class [Feature](../)
* namespace [Aspose.Gis](../../feature/)
* assembly [Aspose.GIS](../../../)


