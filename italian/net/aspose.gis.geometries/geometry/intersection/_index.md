---
title: "Geometry.Intersection"
second_title: "Aspose.GIS per .NET Riferimento API"
description: "Metodo Geometry. Costruisce un'intersezione tra questa geometria e una geometria specificata"
type: docs
weight: 270
url: /it/net/aspose.gis.geometries/geometry/intersection/
---
## Geometry.Intersection method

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
| ArgumentException | [`SpatialReferenceSystem`](../../igeometry/spatialreferencesystem/) delle geometrie non sono equivalenti. È possibile utilizzare [`SpatialReferenceSystemTransformation`](../../../aspose.gis.spatialreferencing/spatialreferencesystemtransformation/) per convertire le geometrie nello stesso sistema di riferimento spaziale. |

### Vedi anche

* interface [IGeometry](../../igeometry/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)


