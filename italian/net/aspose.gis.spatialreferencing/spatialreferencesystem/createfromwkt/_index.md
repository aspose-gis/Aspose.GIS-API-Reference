---
title: "SpatialReferenceSystem.CreateFromWkt"
second_title: "Aspose.GIS per .NET Riferimento API"
description: "Metodo SpatialReferenceSystem. Crea un nuovo SpatialReferenceSystem basato su una stringa WKT WellKnown Text"
type: docs
weight: 20
url: /it/net/aspose.gis.spatialreferencing/spatialreferencesystem/createfromwkt/
---
## SpatialReferenceSystem.CreateFromWkt method

Crea un nuovo `SpatialReferenceSystem` basato su una stringa WKT (Well-Known Text).

```csharp
public static SpatialReferenceSystem CreateFromWkt(string wkt)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| wkt | String | Stringa WKT. |

### Valore di ritorno

Nuovo `SpatialReferenceSystem`.

### Eccezioni

| eccezione | condizione |
| --- | --- |
| ArgumentNullException | L'argomento è `null`. |
| FormatException | La gerarchia dei valori wkt, il loro ordine o i tipi, è errata. |
| NotSupportedException | L'elemento radice WKT non è supportato (per esempio è FITTED_CS). |

### Vedi anche

* method [TryCreateFromWkt](../trycreatefromwkt/)
* class [SpatialReferenceSystem](../)
* namespace [Aspose.Gis.SpatialReferencing](../../spatialreferencesystem/)
* assembly [Aspose.GIS](../../../)


