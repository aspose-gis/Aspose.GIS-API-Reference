---
title: "SpatialReferenceSystem.CreateFromEpsg"
second_title: "Aspose.GIS per .NET Riferimento API"
description: "Metodo SpatialReferenceSystem. Crea un sistema di riferimento spaziale basato sul codice EPSG specificato"
type: docs
weight: 10
url: /it/net/aspose.gis.spatialreferencing/spatialreferencesystem/createfromepsg/
---
## SpatialReferenceSystem.CreateFromEpsg method

Crea un sistema di riferimento spaziale basato sul codice EPSG specificato.

```csharp
public static SpatialReferenceSystem CreateFromEpsg(int epsg)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| epsg | Int32 | Codice EPSG del sistema di riferimento spaziale. |

### Valore di ritorno

Un nuovo sistema di riferimento spaziale con il codice EPSG specificato.

### Eccezioni

| eccezione | condizione |
| --- | --- |
| ArgumentOutOfRangeException | L'argomento non è positivo. |
| NotSupportedException | Il codice EPSG specificato è sconosciuto. |

### Vedi anche

* method [TryCreateFromEpsg](../trycreatefromepsg/)
* class [SpatialReferenceSystem](../)
* namespace [Aspose.Gis.SpatialReferencing](../../spatialreferencesystem/)
* assembly [Aspose.GIS](../../../)


