---
title: "IGeometry.Intersection"
second_title: "Aspose.GIS per .NET Riferimento API"
description: "Metodo IGeometry. Crea un'intersezione tra questa geometria e una geometria specificata"
type: docs
weight: 260
url: /it/net/aspose.gis.geometries/igeometry/intersection/
---
## IGeometry.Intersection method

Crea un'intersezione tra questa geometria e una geometria specificata.

```csharp
public IGeometry Intersection(IGeometry other)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| altro | IGeometry | Una geometria con cui calcolare l'intersezione. |

### Valore di ritorno

Una geometria che rappresenta l'intersezione di questa geometria e di un argomento. La geometria risultante contiene l'insieme di punti presenti sia in questa geometria sia nell'argomento.

### Eccezioni

| eccezione | condizione |
| --- | --- |
| ArgumentNullException | *other* è `null`. |
| ArgumentException | Una delle geometrie è invalida in modo tale che l'operazione non può essere completata. |
| ArgumentException | [`SpatialReferenceSystem`](../spatialreferencesystem/) delle geometrie non è equivalente. È possibile utilizzare [`SpatialReferenceSystemTransformation`](../../../aspose.gis.spatialreferencing/spatialreferencesystemtransformation/) per convertire le geometrie nello stesso sistema di riferimento spaziale. |

### Vedi anche

* interface [IGeometry](../)
* namespace [Aspose.Gis.Geometries](../../igeometry/)
* assembly [Aspose.GIS](../../../)


