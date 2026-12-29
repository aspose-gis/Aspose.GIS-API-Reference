---
title: "Classe Unit"
second_title: "Aspose.GIS per .NET Riferimento API"
description: "Aspose.Gis.SpatialReferencing.Unit class. Rappresenta l'unità di misura"
type: docs
weight: 4740
url: /it/net/aspose.gis.spatialreferencing/unit/
---
## Unit class

Rappresenta l'unità di misura.

```csharp
public class Unit : IdentifiableObject
```

## Costruttori

| Nome | Descrizione |
| --- | --- |
| [Unit](unit/)(string, double, Identifier) | Crea una nuova istanza. |

## Proprietà

| Nome | Descrizione |
| --- | --- |
| static [Degree](../../aspose.gis.spatialreferencing/unit/degree/) { get; } | Ottieni l'Unità che rappresenta i gradi. |
| static [Meter](../../aspose.gis.spatialreferencing/unit/meter/) { get; } | Ottieni l'Unità che rappresenta i metri. |
| static [Radian](../../aspose.gis.spatialreferencing/unit/radian/) { get; } | Ottieni l'Unità che rappresenta i radianti. |
| [EpsgCode](../../aspose.gis.spatialreferencing/identifiableobject/epsgcode/) { get; } | Se l'identificatore di questo oggetto è un identificatore EPSG, restituisce il suo codice. Altrimenti, restituisce -1. |
| [Factor](../../aspose.gis.spatialreferencing/unit/factor/) { get; } | Fattore a metro, se questa è un'unità di lunghezza, fattore a radiante, se questa è un'unità di angolo. |
| [Identifier](../../aspose.gis.spatialreferencing/identifiableobject/identifier/) { get; } | Identificatore di questo oggetto identificabile. |
| [Name](../../aspose.gis.spatialreferencing/identifiableobject/name/) { get; } | Nome di questo oggetto. |

## Metodi

| Nome | Descrizione |
| --- | --- |
| [Apply](../../aspose.gis.spatialreferencing/unit/apply/)(double) | Converte l'argomento nell'unità descritta da questa istanza. |
| [Deapply](../../aspose.gis.spatialreferencing/unit/deapply/)(double) | Converte l'argomento dall'unità descritta da questa istanza a radianti o metri. |
| override [ToString](../../aspose.gis.spatialreferencing/identifiableobject/tostring/)() | Restituisce una stringa che rappresenta l'oggetto corrente. |

### Vedi anche

* class [IdentifiableObject](../identifiableobject/)
* namespace [Aspose.Gis.SpatialReferencing](../../aspose.gis.spatialreferencing/)
* assembly [Aspose.GIS](../../)


