---
title: "Projection.TryGetParameterValue"
second_title: "Aspose.GIS für .NET API-Referenz"
description: "Projection-Methode. Gibt den Parameter mit dem angegebenen Namen dieser Projektion zurück. Wenn ein solcher Parameter nicht existiert, wird null zurückgegeben."
type: docs
weight: 60
url: /de/net/aspose.gis.spatialreferencing/projection/trygetparametervalue/
---
## Projection.TryGetParameterValue method

Liefert den Parameter mit dem angegebenen Namen dieser Projektion. Wenn ein solcher Parameter nicht existiert, wird `null` zurückgegeben.

```csharp
public double? TryGetParameterValue(string name, ParameterType type = ParameterType.Other)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Name | String | Name des Parameters. |
| type | ParameterType | Typ des Parameters. Definiert den Einheitfaktor, der entfernt wird: wenn der Typ Linear ist, wird [`LinearParametersUnit`](../linearparametersunit/) entfernt und das Ergebnis ist in Metern. wenn der Typ Angular ist, wird [`AngularParametersUnit`](../angularparametersunit/) entfernt und das Ergebnis ist in Radianten. wenn der Typ Other ist, wird der Parameterwert unverändert zurückgegeben. |

### Rückgabewert

Parameter mit angegebenem Namen oder `null`, wenn er nicht vorhanden ist.

### Ausnahmen

| Ausnahme | Bedingung |
| --- | --- |
| ArgumentNullException | Argument ist null. |

### Siehe auch

* enum [ParameterType](../../parametertype/)
* class [Projection](../)
* namespace [Aspose.Gis.SpatialReferencing](../../projection/)
* assembly [Aspose.GIS](../../../)


