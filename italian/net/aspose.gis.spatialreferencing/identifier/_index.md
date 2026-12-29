---
title: "Classe Identifier"
second_title: "Aspose.GIS per .NET Riferimento API"
description: "Classe Aspose.Gis.SpatialReferencing.Identifier. Rappresenta un identificatore, un riferimento a una descrizione esterna di un oggetto. Se crei un SRS da WKT, Identifier corrisponde alla parola chiave AUTHORITY."
type: docs
weight: 4610
url: /it/net/aspose.gis.spatialreferencing/identifier/
---
## Identifier class

Rappresenta un identificatore - un riferimento a una descrizione esterna di un oggetto. Se crei un SRS da WKT, `Identifier` corrisponde alla parola chiave "AUTHORITY".

```csharp
public class Identifier : IEquatable<Identifier>
```

## Costruttori

| Nome | Descrizione |
| --- | --- |
| [Identifier](identifier/)(string, string) | Crea una nuova istanza. |

## Proprietà

| Nome | Descrizione |
| --- | --- |
| [AuthorityName](../../aspose.gis.spatialreferencing/identifier/authorityname/) { get; } | Un nome dell'autorità, che ha fornito un [`AuthorityUniqueIdentifier`](./authorityuniqueidentifier/). |
| [AuthorityUniqueIdentifier](../../aspose.gis.spatialreferencing/identifier/authorityuniqueidentifier/) { get; } | Un modo unico per rappresentare un oggetto all'interno di un [`AuthorityName`](./authorityname/). |

## Metodi

| Nome | Descrizione |
| --- | --- |
| static [Epsg](../../aspose.gis.spatialreferencing/identifier/epsg/)(int) | Crea un nuovo Identifier che rappresenta un identificatore EPSG con codice *epsgCode*. |
| [Equals](../../aspose.gis.spatialreferencing/identifier/equals/#equals)(Identifier) | Indica se l'oggetto corrente è uguale a un altro oggetto dello stesso tipo. |
| override [Equals](../../aspose.gis.spatialreferencing/identifier/equals/#equals_1)(object) | Determina se l'oggetto specificato è uguale all'oggetto corrente. |
| [GetEpsgCode](../../aspose.gis.spatialreferencing/identifier/getepsgcode/)() | Se questo oggetto rappresenta un identificatore EPSG valido (ad es. - il nome dell'autorità è "EPSG" e l'identificatore unico dell'autorità è un intero) - restituiscilo. Altrimenti - restituisci -1. |
| override [GetHashCode](../../aspose.gis.spatialreferencing/identifier/gethashcode/)() | Funziona come funzione hash predefinita. |
| [operator ==](../../aspose.gis.spatialreferencing/identifier/op_equality/) | Implementa l'operatore ==. |
| [operator !=](../../aspose.gis.spatialreferencing/identifier/op_inequality/) | Implementa l'operatore !=. |

## Esempi

Il sistema di riferimento spaziale WGS 84 ha il codice EPSG 4326, quindi potrebbe contenere un identificatore:

```csharp
new  {  = "EPSG",  = 4326 };
```

L'ellissoide WGS 84 ha il codice EPSG 7030 e potrebbe contenere un identificatore:

```csharp
new  {  = "EPSG",  = 7030 };
```

### Vedi anche

* namespace [Aspose.Gis.SpatialReferencing](../../aspose.gis.spatialreferencing/)
* assembly [Aspose.GIS](../../)


