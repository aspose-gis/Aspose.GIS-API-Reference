---
title: "Klasse Identifier"
second_title: "Aspose.GIS voor .NET API-referentie"
description: "Aspose.Gis.SpatialReferencing.Identifier class. Vertegenwoordigt een identifier, een verwijzing naar een externe beschrijving van een object. Als u een SRS uit WKT maakt, komt Identifier overeen met het AUTHORITY‑trefwoord"
type: docs
weight: 4610
url: /nl/net/aspose.gis.spatialreferencing/identifier/
---
## Identifier class

Vertegenwoordigt een identifier - een verwijzing naar een externe beschrijving van een object. Als u een SRS uit WKT maakt, komt `Identifier` overeen met het "AUTHORITY"‑trefwoord.

```csharp
public class Identifier : IEquatable<Identifier>
```

## Constructors

| Naam | Beschrijving |
| --- | --- |
| [Identifier](identifier/)(string, string) | Maak een nieuw exemplaar. |

## Eigenschappen

| Naam | Beschrijving |
| --- | --- |
| [AuthorityName](../../aspose.gis.spatialreferencing/identifier/authorityname/) { get; } | Een naam van de autoriteit die een [`AuthorityUniqueIdentifier`](./authorityuniqueidentifier/) heeft gegeven. |
| [AuthorityUniqueIdentifier](../../aspose.gis.spatialreferencing/identifier/authorityuniqueidentifier/) { get; } | Een unieke manier om een object binnen een [`AuthorityName`](./authorityname/) weer te geven. |

## Methoden

| Naam | Beschrijving |
| --- | --- |
| static [Epsg](../../aspose.gis.spatialreferencing/identifier/epsg/)(int) | Maakt een nieuwe Identifier die een EPSG‑identifier met code *epsgCode* vertegenwoordigt. |
| [Equals](../../aspose.gis.spatialreferencing/identifier/equals/#equals)(Identifier) | Geeft aan of het huidige object gelijk is aan een ander object van hetzelfde type. |
| override [Equals](../../aspose.gis.spatialreferencing/identifier/equals/#equals_1)(object) | Bepaalt of het opgegeven object gelijk is aan het huidige object. |
| [GetEpsgCode](../../aspose.gis.spatialreferencing/identifier/getepsgcode/)() | Als dit object een geldige EPSG‑identifier vertegenwoordigt (bijv. - autoriteitsnaam is "EPSG" en autoriteit‑unieke identifier is een geheel getal) - retourneer deze. Anders - retourneer -1. |
| override [GetHashCode](../../aspose.gis.spatialreferencing/identifier/gethashcode/)() | Dient als de standaard hash-functie. |
| [operator ==](../../aspose.gis.spatialreferencing/identifier/op_equality/) | Implementeert de operator ==. |
| [operator !=](../../aspose.gis.spatialreferencing/identifier/op_inequality/) | Implementeert de operator !=. |

## Voorbeelden

WGS 84 ruimtelijk referentiesysteem heeft EPSG-code 4326, dus het kan een identifier bevatten:

```csharp
new  {  = "EPSG",  = 4326 };
```

WGS 84 ellipsoïde heeft EPSG-code 7030, en het kan een identifier bevatten:

```csharp
new  {  = "EPSG",  = 7030 };
```

### Zie ook

* namespace [Aspose.Gis.SpatialReferencing](../../aspose.gis.spatialreferencing/)
* assembly [Aspose.GIS](../../)


