---
title: "Projection.GetParameterValue"
second_title: "Aspose.GIS für .NET API-Referenz"
description: "Projection-Methode. Gibt den Parameter mit dem angegebenen Namen dieser Projektion zurück."
type: docs
weight: 40
url: /de/net/aspose.gis.spatialreferencing/projection/getparametervalue/
---
## Projection.GetParameterValue method

Liefert den Parameter mit dem angegebenen Namen dieser Projektion.

```csharp
public double GetParameterValue(string name, ParameterType type = ParameterType.Other)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Name | String | Name des Parameters. |
| type | ParameterType | Typ des Parameters. Definiert den Einheitfaktor, der entfernt wird: wenn der Typ Linear ist, wird [`LinearParametersUnit`](../linearparametersunit/) entfernt und das Ergebnis ist in Metern. wenn der Typ Angular ist, wird [`AngularParametersUnit`](../angularparametersunit/) entfernt und das Ergebnis ist in Radianten. wenn der Typ Other ist, wird der Parameterwert unverändert zurückgegeben. |

### Rückgabewert

Parameter mit angegebenem Namen.

### Ausnahmen

| Ausnahme | Bedingung |
| --- | --- |
| ArgumentNullException | Argument ist null. |
| InvalidOperationException | Es gibt keinen Parameter mit diesem Namen. |

### Siehe auch

* enum [ParameterType](../../parametertype/)
* class [Projection](../)
* namespace [Aspose.Gis.SpatialReferencing](../../projection/)
* assembly [Aspose.GIS](../../../)


