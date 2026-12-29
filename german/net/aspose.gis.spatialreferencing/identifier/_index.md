---
title: "Klasse Identifier"
second_title: "Aspose.GIS für .NET API-Referenz"
description: "Aspose.Gis.SpatialReferencing.Identifier Klasse. Stellt einen Bezeichner dar, eine Referenz zur externen Beschreibung eines Objekts. Wenn Sie ein SRS aus WKT erstellen, entspricht Identifier dem Schlüsselwort AUTHORITY."
type: docs
weight: 4610
url: /de/net/aspose.gis.spatialreferencing/identifier/
---
## Identifier class

Stellt einen Bezeichner dar – eine Referenz zur externen Beschreibung eines Objekts. Wenn Sie ein SRS aus WKT erstellen, entspricht `Identifier` dem Schlüsselwort "AUTHORITY".

```csharp
public class Identifier : IEquatable<Identifier>
```

## Konstruktoren

| Name | Beschreibung |
| --- | --- |
| [Identifier](identifier/)(string, string) | Neue Instanz erstellen. |

## Eigenschaften

| Name | Beschreibung |
| --- | --- |
| [AuthorityName](../../aspose.gis.spatialreferencing/identifier/authorityname/) { get; } | Ein Name der Behörde, die einen [`AuthorityUniqueIdentifier`](./authorityuniqueidentifier/) bereitgestellt hat. |
| [AuthorityUniqueIdentifier](../../aspose.gis.spatialreferencing/identifier/authorityuniqueidentifier/) { get; } | Eine eindeutige Möglichkeit, ein Objekt innerhalb eines [`AuthorityName`](./authorityname/) darzustellen. |

## Methoden

| Name | Beschreibung |
| --- | --- |
| static [Epsg](../../aspose.gis.spatialreferencing/identifier/epsg/)(int) | Erstellt einen neuen Identifier, der den EPSG‑Identifier mit dem Code *epsgCode* darstellt. |
| [Equals](../../aspose.gis.spatialreferencing/identifier/equals/#equals)(Identifier) | Gibt an, ob das aktuelle Objekt einem anderen Objekt desselben Typs gleich ist. |
| override [Equals](../../aspose.gis.spatialreferencing/identifier/equals/#equals_1)(object) | Bestimmt, ob das angegebene Objekt dem aktuellen Objekt gleich ist. |
| [GetEpsgCode](../../aspose.gis.spatialreferencing/identifier/getepsgcode/)() | Wenn dieses Objekt einen gültigen EPSG‑Identifier darstellt (z. B. - Autoritätsname ist "EPSG" und die eindeutige Autoritäts‑Kennung ist eine ganze Zahl) – gib ihn zurück. Andernfalls – gib -1 zurück. |
| override [GetHashCode](../../aspose.gis.spatialreferencing/identifier/gethashcode/)() | Dient als Standard-Hashfunktion. |
| [operator ==](../../aspose.gis.spatialreferencing/identifier/op_equality/) | Implementiert den Operator ==. |
| [operator !=](../../aspose.gis.spatialreferencing/identifier/op_inequality/) | Implementiert den Operator !=. |

## Beispiele

Das räumliche Referenzsystem WGS 84 hat den EPSG‑Code 4326, daher kann es einen Identifier enthalten:

```csharp
new  {  = "EPSG",  = 4326 };
```

Der Ellipsoid WGS 84 hat den EPSG‑Code 7030 und kann einen Identifier enthalten:

```csharp
new  {  = "EPSG",  = 7030 };
```

### Siehe auch

* namespace [Aspose.Gis.SpatialReferencing](../../aspose.gis.spatialreferencing/)
* assembly [Aspose.GIS](../../)


