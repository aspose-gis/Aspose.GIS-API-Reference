---
title: "Klass Identifier"
second_title: "Aspose.GIS för .NET API-referens"
description: "Aspose.Gis.SpatialReferencing.Identifier-klass. Representerar en identifierare, en referens till en extern beskrivning av ett objekt. Om du skapar ett SRS från WKT motsvarar Identifier nyckelordet AUTHORITY."
type: docs
weight: 4610
url: /sv/net/aspose.gis.spatialreferencing/identifier/
---
## Identifier class

Representerar en identifierare – en referens till en extern beskrivning av ett objekt. Om du skapar ett SRS från WKT motsvarar `Identifier` nyckelordet "AUTHORITY".

```csharp
public class Identifier : IEquatable<Identifier>
```

## Konstruktörer

| Namn | Beskrivning |
| --- | --- |
| [Identifier](identifier/)(string, string) | Skapa ny instans. |

## Egenskaper

| Namn | Beskrivning |
| --- | --- |
| [AuthorityName](../../aspose.gis.spatialreferencing/identifier/authorityname/) { get; } | Ett namn på myndigheten som gav en [`AuthorityUniqueIdentifier`](./authorityuniqueidentifier/). |
| [AuthorityUniqueIdentifier](../../aspose.gis.spatialreferencing/identifier/authorityuniqueidentifier/) { get; } | Ett unikt sätt att representera ett objekt inom en [`AuthorityName`](./authorityname/). |

## Metoder

| Namn | Beskrivning |
| --- | --- |
| static [Epsg](../../aspose.gis.spatialreferencing/identifier/epsg/)(int) | Skapar en ny Identifierare som representerar EPSG-identifierare med koden *epsgCode*. |
| [Equals](../../aspose.gis.spatialreferencing/identifier/equals/#equals)(Identifier) | Indikerar om det aktuella objektet är lika med ett annat objekt av samma typ. |
| override [Equals](../../aspose.gis.spatialreferencing/identifier/equals/#equals_1)(object) | Bestämmer om det angivna objektet är lika med det aktuella objektet. |
| [GetEpsgCode](../../aspose.gis.spatialreferencing/identifier/getepsgcode/)() | Om detta objekt representerar en giltig EPSG-identifierare (t.ex. – myndighetsnamnet är "EPSG" och myndighetens unika identifierare är ett heltal) – returnera den. Annars – returnera -1. |
| override [GetHashCode](../../aspose.gis.spatialreferencing/identifier/gethashcode/)() | Fungerar som standardhashfunktion. |
| [operator ==](../../aspose.gis.spatialreferencing/identifier/op_equality/) | Implementerar operatorn ==. |
| [operator !=](../../aspose.gis.spatialreferencing/identifier/op_inequality/) | Implementerar operatorn !=. |

## Exempel

WGS 84 Spatial reference system har EPSG-kod 4326, så det kan innehålla identifierare:

```csharp
new  {  = "EPSG",  = 4326 };
```

WGS 84 Ellipsoid har EPSG-kod 7030, och det kan innehålla identifierare:

```csharp
new  {  = "EPSG",  = 7030 };
```

### Se även

* namespace [Aspose.Gis.SpatialReferencing](../../aspose.gis.spatialreferencing/)
* assembly [Aspose.GIS](../../)


