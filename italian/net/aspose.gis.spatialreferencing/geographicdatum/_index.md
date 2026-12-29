---
title: "Classe GeographicDatum"
second_title: "Aspose.GIS per .NET Riferimento API"
description: "Classe Aspose.Gis.SpatialReferencing.GeographicDatum. Il datum geografico collega longitudine e latitudine a un luogo particolare sulla Terra"
type: docs
weight: 4570
url: /it/net/aspose.gis.spatialreferencing/geographicdatum/
---
## GeographicDatum class

Il datum geografico collega longitudine e latitudine a un luogo particolare sulla Terra.

```csharp
public class GeographicDatum : IdentifiableObject
```

## Costruttori

| Nome | Descrizione |
| --- | --- |
| [GeographicDatum](geographicdatum/)(string, Ellipsoid, BursaWolfParameters, Identifier) | Crea una nuova istanza. |

## Proprietà

| Nome | Descrizione |
| --- | --- |
| static [Etrs89](../../aspose.gis.spatialreferencing/geographicdatum/etrs89/) { get; } | Datum ETRS 89. |
| static [Nad83](../../aspose.gis.spatialreferencing/geographicdatum/nad83/) { get; } | Datum NAD 83. |
| static [Osgb36](../../aspose.gis.spatialreferencing/geographicdatum/osgb36/) { get; } | Datum OSGB 1936. |
| static [Wgs72](../../aspose.gis.spatialreferencing/geographicdatum/wgs72/) { get; } | Datum WGS 72. |
| static [Wgs84](../../aspose.gis.spatialreferencing/geographicdatum/wgs84/) { get; } | Datum WGS 84. |
| [Ellipsoid](../../aspose.gis.spatialreferencing/geographicdatum/ellipsoid/) { get; } | Ellissoide, usato in questo datum per approssimare la Terra. |
| [EpsgCode](../../aspose.gis.spatialreferencing/identifiableobject/epsgcode/) { get; } | Se l'identificatore di questo oggetto è un identificatore EPSG, restituisce il suo codice. Altrimenti, restituisce -1. |
| [Identifier](../../aspose.gis.spatialreferencing/identifiableobject/identifier/) { get; } | Identificatore di questo oggetto identificabile. |
| [Name](../../aspose.gis.spatialreferencing/identifiableobject/name/) { get; } | Nome di questo oggetto. |
| [ToWgs84Parameters](../../aspose.gis.spatialreferencing/geographicdatum/towgs84parameters/) { get; } | Parametri BursaWolf che possono essere usati per trasformare le coordinate in questo datum in coordinate nel datum WGS84. |

## Metodi

| Nome | Descrizione |
| --- | --- |
| [IsEquivalent](../../aspose.gis.spatialreferencing/geographicdatum/isequivalent/)(GeographicDatum) | Determina se due datum sono equivalenti. Le stesse coordinate di datum equivalenti corrispondono allo stesso luogo sulla Terra. Alcuni parametri di datum equivalenti possono differire, ad esempio [`Name`](../identifiableobject/name/). |
| override [ToString](../../aspose.gis.spatialreferencing/identifiableobject/tostring/)() | Restituisce una stringa che rappresenta l'oggetto corrente. |
| static [IsEquivalent](../../aspose.gis.spatialreferencing/geographicdatum/isequivalent/)(GeographicDatum, GeographicDatum) | Determina se due datum sono equivalenti. Le stesse coordinate di datum equivalenti corrispondono allo stesso luogo sulla Terra. Alcuni parametri di datum equivalenti possono differire, ad esempio [`Name`](../identifiableobject/name/). |

### Vedi anche

* class [IdentifiableObject](../identifiableobject/)
* namespace [Aspose.Gis.SpatialReferencing](../../aspose.gis.spatialreferencing/)
* assembly [Aspose.GIS](../../)


