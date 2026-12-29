---
title: "Feature.CopyValues"
second_title: "Aspose.GIS für .NET API-Referenz"
description: "Feature-Methode. Kopiert Werte von Attributen aus einem anderen Feature"
type: docs
weight: 20
url: /de/net/aspose.gis/feature/copyvalues/
---
## Feature.CopyValues method

Kopiert Attributwerte von einem anderen Feature.

```csharp
public void CopyValues(Feature inputFeature)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| inputFeature | Feature | Das Feature, aus dem Werte kopiert werden sollen. |

### Ausnahmen

| Ausnahme | Bedingung |
| --- | --- |
| ArgumentNullException | Das Argument ist `null`. |
| ArgumentException | Das Attribut mit diesem Namen existiert in dieser Ebene nicht. |
| InvalidOperationException | Das Attribut ist nicht gesperrt. |
| InvalidOperationException | Eingabewert ist null und das Attribut in diesem Feature darf nicht null sein. |
| [GisException](../../gisexception/) | Ein Attribut hat denselben Namen, aber unterschiedliche Datentypen in den Features. |

## Bemerkungen

Diese Methode kopiert nur Attribute mit übereinstimmenden Namen.

### Siehe auch

* class [Feature](../)
* namespace [Aspose.Gis](../../feature/)
* assembly [Aspose.GIS](../../../)


