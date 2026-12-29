---
title: "PrecisionModel.Rounding"
second_title: "Aspose.GIS für .NET API-Referenz"
description: "PrecisionModel Methode. Gibt ein Rundungs‑Präzisionsmodell zurück. Laut Rundungs‑Präzisionsmodell sind nur eine begrenzte Anzahl von Ziffern signifikant"
type: docs
weight: 20
url: /de/net/aspose.gis/precisionmodel/rounding/
---
## PrecisionModel.Rounding method

Gibt ein rundendes Präzisionsmodell zurück. Laut rundendem Präzisionsmodell sind nur eine begrenzte Anzahl von Stellen signifikant.

```csharp
public static PrecisionModel Rounding(int significantDigits)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| significantDigits | Int32 | Anzahl signifikanter Ziffern. |

### Rückgabewert

Rundungs‑Präzisionsmodell.

### Ausnahmen

| Ausnahme | Bedingung |
| --- | --- |
| ArgumentOutOfRangeException | Die Anzahl signifikanter Ziffern ist kleiner als 0 oder größer als 15. |

## Bemerkungen

Wenn sie auf eine Koordinate angewendet wird, wird der folgende Code verwendet, um die Präzision zu reduzieren:

```csharp
double rounded = Math.Round(value, significantDigits);
```

### Siehe auch

* class [PrecisionModel](../)
* namespace [Aspose.Gis](../../precisionmodel/)
* assembly [Aspose.GIS](../../../)


