---
title: "Klasse Projection"
second_title: "Aspose.GIS für .NET API-Referenz"
description: "Aspose.Gis.SpatialReferencing.Projection Klasse. Stellt eine Projektionsmethode mit Parametern dar, die Längen- und Breitengrad in x y umwandelt."
type: docs
weight: 4690
url: /de/net/aspose.gis.spatialreferencing/projection/
---
## Projection class

Stellt eine Projektionsmethode mit Parametern dar, die (Länge, Breite) nach (x, y) transformiert.

```csharp
public class Projection : IdentifiableObject
```

## Eigenschaften

| Name | Beschreibung |
| --- | --- |
| [AngularParametersUnit](../../aspose.gis.spatialreferencing/projection/angularparametersunit/) { get; } | Einheit, die für Winkelparameter verwendet wird. |
| [EpsgCode](../../aspose.gis.spatialreferencing/identifiableobject/epsgcode/) { get; } | Wenn der Bezeichner dieses Objekts ein EPSG‑Bezeichner ist, wird sein Code zurückgegeben. Andernfalls wird -1 zurückgegeben. |
| [Identifier](../../aspose.gis.spatialreferencing/identifiableobject/identifier/) { get; } | Bezeichner dieses identifizierbaren Objekts. |
| [LinearParametersUnit](../../aspose.gis.spatialreferencing/projection/linearparametersunit/) { get; } | Einheit, die für lineare Parameter verwendet wird. |
| [Name](../../aspose.gis.spatialreferencing/identifiableobject/name/) { get; } | Name dieses Objekts. |
| [ParametersNames](../../aspose.gis.spatialreferencing/projection/parametersnames/) { get; } | Liefert eine aufzählbare Sammlung von Parameternamen, die dieser Projektion zugeordnet sind. |

## Methoden

| Name | Beschreibung |
| --- | --- |
| [GetParameterValue](../../aspose.gis.spatialreferencing/projection/getparametervalue/)(string, ParameterType) | Liefert den Parameter mit dem angegebenen Namen dieser Projektion. |
| [IsEquivalent](../../aspose.gis.spatialreferencing/projection/isequivalent/)(Projection) | Bestimmt, ob zwei Projektionen äquivalent sind. Äquivalente Projektionen bilden (Längengrad, Breitengrad) auf (x, y) auf dieselbe Weise ab. |
| override [ToString](../../aspose.gis.spatialreferencing/identifiableobject/tostring/)() | Gibt eine Zeichenkette zurück, die das aktuelle Objekt darstellt. |
| [TryGetParameterValue](../../aspose.gis.spatialreferencing/projection/trygetparametervalue/)(string, ParameterType) | Liefert den Parameter mit dem angegebenen Namen dieser Projektion. Wenn ein solcher Parameter nicht existiert, wird `null` zurückgegeben. |

### Siehe auch

* class [IdentifiableObject](../identifiableobject/)
* namespace [Aspose.Gis.SpatialReferencing](../../aspose.gis.spatialreferencing/)
* assembly [Aspose.GIS](../../)


