---
title: "LineString.Item"
second_title: "Aspose.GIS per .NET Riferimento API"
description: "LineString proprietà. Ottiene o imposta l'IPoint all'indice specificato"
type: docs
weight: 80
url: /it/net/aspose.gis.geometries/linestring/item/
---
## LineString indexer

Ottiene o imposta il [`IPoint`](../../ipoint/) all'indice specificato.

```csharp
public IPoint this[int index] { get; set; }
```

| Parametro | Descrizione |
| --- | --- |
| indice | L'indice. |

### Property Value

Il [`IPoint`](../../ipoint/).

### Eccezioni

| eccezione | condizione |
| --- | --- |
| ArgumentOutOfRangeException | L'indice è fuori dall'intervallo. |
| ArgumentNullException | Il valore è `null`. |
| ArgumentException | Il punto è vuoto. |
| ArgumentException | Il [`SpatialReferenceSystem`](../../igeometry/spatialreferencesystem/) di questa geometria e il [`SpatialReferenceSystem`](../spatialreferencesystem/) dell'argomento non sono entrambi `null` e non sono uguali tra loro. |

### Vedi anche

* interface [IPoint](../../ipoint/)
* class [LineString](../)
* namespace [Aspose.Gis.Geometries](../../linestring/)
* assembly [Aspose.GIS](../../../)


