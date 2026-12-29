---
title: "Geometry.Difference"
second_title: "Aspose.GIS per .NET Riferimento API"
description: "Metodo Geometry. Sottrae una geometria specificata da questa geometria"
type: docs
weight: 180
url: /it/net/aspose.gis.geometries/geometry/difference/
---
## Geometry.Difference method

Sottrae una geometria specificata da questa geometria.

```csharp
public IGeometry Difference(IGeometry other)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| altro | IGeometry | Una geometria da sottrarre. |

### Valore di ritorno

Una geometria che rappresenta la differenza tra questa geometria e un argomento. La geometria risultante contiene l'insieme di punti presenti in questa geometria ma non presenti nell'argomento.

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


