---
title: "Classe Ellipsoid"
second_title: "Aspose.GIS per .NET Riferimento API"
description: "Classe Aspose.Gis.SpatialReferencing.Ellipsoid. Ellipsoid rappresenta un ellissoide che approssima la Terra."
type: docs
weight: 4520
url: /it/net/aspose.gis.spatialreferencing/ellipsoid/
---
## Ellipsoid class

L'ellissoide rappresenta un ellissoide, che approssima la Terra.

```csharp
public class Ellipsoid : IdentifiableObject
```

## Costruttori

| Nome | Descrizione |
| --- | --- |
| [Ellipsoid](ellipsoid/)(string, double, double, Identifier) | Crea un nuovo Ellipsoid. |

## Proprietà

| Nome | Descrizione |
| --- | --- |
| static [Airy](../../aspose.gis.spatialreferencing/ellipsoid/airy/) { get; } | Ellissoide Airy. |
| static [Grs80](../../aspose.gis.spatialreferencing/ellipsoid/grs80/) { get; } | Ellissoide GRS 1980. |
| static [Wgs72](../../aspose.gis.spatialreferencing/ellipsoid/wgs72/) { get; } | Ellissoide WGS 72. |
| static [Wgs84](../../aspose.gis.spatialreferencing/ellipsoid/wgs84/) { get; } | Ellissoide WGS 84. |
| [EpsgCode](../../aspose.gis.spatialreferencing/identifiableobject/epsgcode/) { get; } | Se l'identificatore di questo oggetto è un identificatore EPSG, restituisce il suo codice. Altrimenti, restituisce -1. |
| [Identifier](../../aspose.gis.spatialreferencing/identifiableobject/identifier/) { get; } | Identificatore di questo oggetto identificabile. |
| [InverseFlattening](../../aspose.gis.spatialreferencing/ellipsoid/inverseflattening/) { get; } | Appiattimento inverso dell'ellissoide. 0 se questo è una sfera. |
| [IsSphere](../../aspose.gis.spatialreferencing/ellipsoid/issphere/) { get; } | Rileva se questo ellissoide è una sfera. |
| [IsValid](../../aspose.gis.spatialreferencing/ellipsoid/isvalid/) { get; } | Rileva se l'ellissoide è valido: il suo semiasse maggiore è maggiore di 0 e l'appiattimento inverso è positivo o uguale a 0. |
| [Name](../../aspose.gis.spatialreferencing/identifiableobject/name/) { get; } | Nome di questo oggetto. |
| [SemiMajorAxis](../../aspose.gis.spatialreferencing/ellipsoid/semimajoraxis/) { get; } | Semiasse maggiore dell'ellissoide. |
| [SemiMinorAxis](../../aspose.gis.spatialreferencing/ellipsoid/semiminoraxis/) { get; } | Semiasse minore dell'ellissoide. Uguale al semiasse maggiore se questo è una sfera. |

## Metodi

| Nome | Descrizione |
| --- | --- |
| [IsEquivalent](../../aspose.gis.spatialreferencing/ellipsoid/isequivalent/)(Ellipsoid) | Determina se due ellissoidi sono equivalenti. Se l'ellissoide A è equivalente all'ellissoide B, allora hanno lo stesso semiasse maggiore e lo stesso appiattimento inverso. |
| override [ToString](../../aspose.gis.spatialreferencing/identifiableobject/tostring/)() | Restituisce una stringa che rappresenta l'oggetto corrente. |
| static [IsEquivalent](../../aspose.gis.spatialreferencing/ellipsoid/isequivalent/)(Ellipsoid, Ellipsoid) | Determina se due ellissoidi sono equivalenti. Se l'ellissoide A è equivalente all'ellissoide B, allora hanno lo stesso semiasse maggiore e lo stesso appiattimento inverso. |

### Vedi anche

* class [IdentifiableObject](../identifiableobject/)
* namespace [Aspose.Gis.SpatialReferencing](../../aspose.gis.spatialreferencing/)
* assembly [Aspose.GIS](../../)


